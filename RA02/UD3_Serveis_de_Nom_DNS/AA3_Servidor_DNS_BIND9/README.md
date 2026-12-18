# AA3 · Desplegament d'un servidor Linux DNS amb BIND9

## 1. Dades del laboratori

Dues màquines virtuals de VirtualBox, connectades en **mode Pont** al segment `192.168.2.0/24`.

| Element | Nom | Adreça |
|---|---|---|
| Servidor DNS (Ubuntu Server 24.04.5, BIND 9.18.39) | `nsl.serveis06.test` | 192.168.2.6/24 |
| Passarel·la | `gw.serveis06.test` | 192.168.2.254 |
| Client (Zorin OS) | `client.serveis06.test` | 192.168.2.215/24 |
| Àlies del servidor | `server.serveis06.test` | CNAME → nsl |
| Secundari del company | — | 192.168.2.9 |
| Primari de `waytoit.test` | — | 192.168.2.54 |

- `Y = 215`: últim octet de la IPv4 del Windows físic.
- `G = 254`: passarel·la que dona sortida a Internet.
- `X = 6`: adreça lliure i coincident amb el número de l'equip.

La interfície 1 estava en NAT i s'ha canviat a **Adaptador pont**. La interfície 2 (`enp0s8`) no s'ha modificat.

---

## 2. Bloc 1 · Preparació d'Ubuntu Server

Nom del servidor i `/etc/hosts`:

```bash
sudo hostnamectl set-hostname nsl
# /etc/hosts
127.0.1.1 nsl.serveis06.test nsl
```

La interfície `enp0s3` tenia DHCP, però no rebia adreça. S'ha configurat una IP estàtica a `/etc/netplan/50-cloud-init.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.6/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 192.168.2.6
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.10/24
```

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
sudo netplan generate
sudo netplan try
ip -br -4 addr
ip -4 route
ip -4 route get 8.8.8.8
resolvectl status
```

![Captura 1a](IMG/Captura1a_identitat_xarxa.png)


**Conclusió:** `hostname -f` retorna `nsl.serveis06.test`, `enp0s3` té `192.168.2.6/24`, la ruta per defecte surt per `192.168.2.254` i el resolutor apunta a `192.168.2.6`.

---

## 3. Bloc 2 · BIND9, ACL i reenviador absolut

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

Configuració de `/etc/bind/named.conf.options`:

```
acl "xarxa_local" {
    127.0.0.1;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.6; };
    listen-on-v6 { none; };

    forwarders {
        8.8.8.8;
    };
    forward only;

    dnssec-validation auto;
    validate-except { "escolapia.cat"; };   // afegit al bloc 7 (vegeu la diagnosi)
};
```

Només accepta consultes del servidor i de la xarxa local. Les transferències estan tancades.

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
dig @127.0.0.1 google.com A
```

![Captura 1b](IMG/Captura1b_dig_google.png)


**Conclusió:** la consulta retorna `NOERROR` i dues respostes. `google.com` retorna un CNAME a `forcesafesearch.google.com`, perquè la xarxa del centre aplica cerca segura.

---

## 4. Bloc 3 · Zones directa i inversa

Configuració final de `/etc/bind/named.conf.local`:

```
zone "serveis06.test" {
    type primary;
    file "/etc/bind/zones/db.serveis06.test";
    allow-transfer { 192.168.2.9; };
    also-notify { 192.168.2.9; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.9; };
    also-notify { 192.168.2.9; };
    notify yes;
};
```

![Captura 2a](IMG/Captura2a_fitxers_zona.png)


![Captura 2b](IMG/Captura2b_validacio.png)


```bash
sudo named-checkconf
sudo named-checkzone serveis06.test /etc/bind/zones/db.serveis06.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/zones/db.192.168.2
sudo named-checkconf -z
dig @192.168.2.6 nsl.serveis06.test A
dig @192.168.2.6 -x 192.168.2.6
dig @192.168.2.6 serveis06.test SOA +norecurse
```

![Captura 2c](IMG/Captura2c_consultes_dig.png)


**Conclusió:** les zones carreguen amb el serial `2026121701`. Els noms, l'àlies `server`, les consultes inverses i el SOA autoritatiu funcionen.

---

## 5. Bloc 4 · Zona secundària i transferències

### 5.1 Servidor com a secundari de `waytoit.test`

```
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.54; };
};
```

```bash
sudo named-checkconf -z && sudo rndc reload
ip -4 route get 192.168.2.54
dig @192.168.2.54 waytoit.test SOA +norecurse
sudo rndc refresh waytoit.test
sudo journalctl -u named -n 50 --no-pager
```

![Captura 3a](IMG/Captura3a_secundaria_waytoit_diagnosi.png)


**Conclusió:** la configuració és correcta i la ruta funciona. La transferència falla perquè `192.168.2.54` no respon. Quan el primari estigui actiu, cal executar `sudo rndc refresh waytoit.test` i comparar els serials.

### 5.2 Autorització del secundari del company

S'ha autoritzat `192.168.2.9` amb `allow-transfer` i `also-notify`.

![Captura 3b](IMG/Captura3b_transferencia_zona_propia.png)


**Conclusió:** una petició AXFR des de `127.0.0.1` queda denegada. El primari respon amb `aa` i serial `2026121701`. El company encara no havia declarat la zona secundària:

```
zone "serveis06.test" {
    type secondary;
    file "/var/cache/bind/db.serveis06.test";
    primaries { 192.168.2.6; };
};
```

---

## 6. Bloc 5 · Reenviador condicional

Primer es va provar la IP indicada al PDF:

```
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

![Captura 5a](IMG/Captura5a_diagnosi_reenviador_PDF.png)


**Conclusió:** `81.88.57.102` respon al ping, però no al port 53. Els NS actuals són `dns1.nominalia.com` (`81.88.61.3`) i `dns2.nominalia.com` (`81.88.63.48`). S'han configurat aquests dos servidors. Cal comentar el canvi amb el docent.

```
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.61.3; 81.88.63.48; };
    forward only;
};
```

```bash
sudo named-checkconf
sudo systemctl restart bind9
dig @192.168.2.6 escolapia.cat NS
nslookup -type=NS escolapia.cat 192.168.2.6
```

![Captura 5b](IMG/Captura5b_reenviador_condicional.png)


**Conclusió:** les consultes retornent `NOERROR` amb els NS `dns1` i `dns2.nominalia.com`.

---

## 7. Bloc 6 · Client Zorin

```bash
nmcli connection modify 'Wired connection 1' connection.interface-name enp0s3 \
  ipv4.method manual ipv4.addresses 192.168.2.215/24 ipv4.gateway 192.168.2.254 \
  ipv4.dns 192.168.2.6 ipv4.ignore-auto-dns yes
nmcli connection modify 'Wired connection 2' ipv4.ignore-auto-dns yes
nmcli connection up 'Wired connection 1'
```

![Captura 4a](IMG/Captura4a_client_configuracio.png)

![Captura 4b](IMG/Captura4b_client_proves_dig.png)


**Conclusió:** el client utilitza `192.168.2.6` com a DNS i resol la zona pròpia, la inversa, `google.com` i `escolapia.cat`. També funcionen les consultes sense `@` i `resolvectl query`.

---

## 8. Bloc 7 · Diagnosi i resolució d'incidències

| Incidència | Diagnosi | Solució |
|---|---|---|
| `enp0s3` sense IPv4 | Netplan tenia DHCP, però no hi havia servidor DHCP | IP estàtica i cloud-init desactivat |
| Passarel·la desconeguda | Escaneig i proves de ruta | `192.168.2.254` |
| `named-checkconf`: *expected quoted string near '/'* | Error a la línia 7 | Afegir les cometes al `directory` |
| `escolapia.cat` → SERVFAIL (1) | Port 53 tancat a `81.88.57.102` | Utilitzar els NS actuals |
| `escolapia.cat` → SERVFAIL (2) | DNSSEC no trobava el registre DS | `validate-except { "escolapia.cat"; };` |
| `waytoit.test` no es descarrega | `host unreachable` | El primari `192.168.2.54` no estava actiu |
| El secundari `192.168.2.9` no té la zona | Resposta sense `aa` | Falta la declaració secundària |
| Ubuntu bloquejat per error del nucli | Sense resposta al teclat | Reiniciar la VM; la configuració es conserva |

![Captura 5c](IMG/Captura5c_diagnosi_dnssec_escolapia.png)


