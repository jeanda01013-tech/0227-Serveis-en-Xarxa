# AA3 · Desplegament d'un servidor Linux DNS amb BIND9

**MP 0227 · Serveis de xarxa · 2n SMX A · RA2**

- **Alumne/a:** [NOM I COGNOMS]
- **Data:** 17-18/12/2026
- **Zona assignada:** `serveis06.test` (XX = 06)

## Índex

1. [Dades del laboratori](#1-dades-del-laboratori)
2. [Bloc 1 · Preparació d'Ubuntu Server](#2-bloc-1--preparació-dubuntu-server)
3. [Bloc 2 · BIND9, ACL i reenviador absolut](#3-bloc-2--bind9-acl-i-reenviador-absolut)
4. [Bloc 3 · Zones directa i inversa](#4-bloc-3--zones-directa-i-inversa)
5. [Bloc 4 · Zona secundària i transferències](#5-bloc-4--zona-secundària-i-transferències)
6. [Bloc 5 · Reenviador condicional](#6-bloc-5--reenviador-condicional)
7. [Bloc 6 · Client Zorin](#7-bloc-6--client-zorin)
8. [Bloc 7 · Diagnosi i resolució d'incidències](#8-bloc-7--diagnosi-i-resolució-dincidències)
9. [Estat final i tasques pendents](#9-estat-final-i-tasques-pendents)

---

## 1. Dades del laboratori

Topologia: dues màquines virtuals a VirtualBox connectades en **mode Pont** a l'adaptador físic actiu de l'amfitrió (Intel I219-LM), al segment `192.168.2.0/24` de 2n A (C = 2).

| Element | Nom | Adreça | Marcador |
|---|---|---|---|
| Servidor DNS (Ubuntu Server 24.04.5, BIND 9.18.39) | `nsl.serveis06.test` | 192.168.2.6/24 | X = 6 |
| Passarel·la | `gw.serveis06.test` | 192.168.2.254 | G = 254 |
| Client (Zorin OS) | `client.serveis06.test` | 192.168.2.215/24 | Y = 215 |
| Àlies del servidor | `server.serveis06.test` | CNAME → nsl | — |
| Secundari del company | — | 192.168.2.9 | IP_SECUNDARI |
| Primari de `waytoit.test` (docent) | — | 192.168.2.54 | IP_DEL_SERVIDOR_PRIMARI |

Com s'han obtingut les dades:

- **Y = 215**: últim octet de la IPv4 del Windows físic (`172.0.2.215`, amb `ipconfig`).
- **G = 254**: escaneig de `192.168.2.0/24` i comprovació que `192.168.2.254` dona sortida a Internet (ping a 8.8.8.8 amb una ruta temporal per aquesta IP).
- **X = 6**: adreça lliure al segment (sense resposta ARP) i coincident amb el número de l'equip.

Les dues VM tenien l'adaptador 1 en NAT i s'ha canviat a **Adaptador pont**. L'adaptador 2 (`enp0s8`, xarxa interna d'altres pràctiques) no s'ha modificat.

---

## 2. Bloc 1 · Preparació d'Ubuntu Server

Nom del servidor i `/etc/hosts`:

```bash
sudo hostnamectl set-hostname nsl
# /etc/hosts
127.0.1.1 nsl.serveis06.test nsl
```

La interfície `enp0s3` tenia DHCP activat però no rebia adreça (no hi ha servidor DHCP al segment). S'ha configurat la IP estàtica a `/etc/netplan/50-cloud-init.yaml` i s'ha desactivat la gestió de xarxa de cloud-init perquè no sobreescrigui el fitxer en reiniciar:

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
          - 192.168.2.6     # abans de BIND: 8.8.8.8 i 8.8.4.4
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
*Captura 1a · hostname, hostname -f, interfícies, ruta per defecte i DNS del servidor*

**Conclusió:** `hostname -f` retorna `nsl.serveis06.test`, `enp0s3` té `192.168.2.6/24`, la ruta per defecte surt per `192.168.2.254` i, un cop BIND funciona, el resolutor del servidor apunta a la seva pròpia IP (`192.168.2.6`).

---

## 3. Bloc 2 · BIND9, ACL i reenviador absolut

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

`/etc/bind/named.conf.options` (s'ha guardat una còpia de l'original a `named.conf.options.orig`):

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

Les consultes i la recursió queden limitades al propi servidor i a la xarxa del laboratori, i les transferències estan tancades globalment (només s'obren zona per zona).

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
dig @127.0.0.1 google.com A
```

![Captura 1b](IMG/Captura1b_dig_google.png)
*Captura 1b · Consulta externa resolta pel BIND local a través del reenviador*

**Conclusió:** `status: NOERROR` i dues respostes a `ANSWER SECTION`, servides per `127.0.0.1`. `google.com` retorna un CNAME a `forcesafesearch.google.com`: és el filtre de cerca segura de la xarxa del centre, no un error de BIND.

---

## 4. Bloc 3 · Zones directa i inversa

Declaració a `/etc/bind/named.conf.local` (estat final, amb el secundari ja autoritzat al bloc 4):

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
*Captura 2a · Fitxers de zona directa (`db.serveis06.test`) i inversa (`db.192.168.2`)*

![Captura 2b](IMG/Captura2b_validacio.png)
*Captura 2b · Declaració de zones i validació amb `named-checkconf` i `named-checkzone`*

```bash
sudo named-checkconf
sudo named-checkzone serveis06.test /etc/bind/zones/db.serveis06.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/zones/db.192.168.2
sudo named-checkconf -z
dig @192.168.2.6 nsl.serveis06.test A        # també server, gw i client
dig @192.168.2.6 -x 192.168.2.6              # també .215 i .254
dig @192.168.2.6 serveis06.test SOA +norecurse
```

![Captura 2c](IMG/Captura2c_consultes_dig.png)
*Captura 2c · Consultes A, CNAME, PTR i SOA*

**Conclusió:** les dues zones es carreguen amb el serial `2026121701`. Tots els noms resolen a les IP assignades, l'àlies `server` apunta a `nsl`, les tres consultes inverses retornen el FQDN correcte i el SOA respon amb la marca `aa` (resposta autoritativa).

---

## 5. Bloc 4 · Zona secundària i transferències

### 4.1 El meu servidor com a secundari de `waytoit.test`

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
*Captura 3a · `waytoit.test` declarada com a secundària i intent de transferència*

**Conclusió:** la declaració és vàlida (`named-checkconf` OK i `rndc reload` correcte) i la ruta cap a `192.168.2.54` surt per `enp0s3`. La transferència no s'ha pogut fer: el registre de BIND diu `Transfer status: host unreachable` i l'entrada ARP de `192.168.2.54` queda `INCOMPLETE`/`FAILED`, és a dir, cap equip responia a aquesta IP. El problema no és d'autorització sinó de disponibilitat del primari. Quan el servidor del docent estigui actiu, n'hi ha prou amb `sudo rndc refresh waytoit.test` i comparar els serials del primari i del secundari.

### 4.2 Autorització del secundari del company (`192.168.2.9`)

A les dues zones primàries s'ha substituït `allow-transfer { none; }` per `allow-transfer { 192.168.2.9; }` i s'ha afegit `also-notify { 192.168.2.9; }`, perquè `notify yes` per si sol no avisa el company (no és un NS de la zona).

![Captura 3b](IMG/Captura3b_transferencia_zona_propia.png)
*Captura 3b · Autorització del secundari i comprovació dels SOA*

**Conclusió:** la restricció funciona: el registre mostra una petició AXFR des de `127.0.0.1` **denegada** (no és la IP autoritzada). El primari respon amb `aa` i serial `2026121701`. En el moment de la prova, el servidor `192.168.2.9` encara no tenia la zona `serveis06.test` (resposta sense `aa`, amb referència a l'arrel), perquè el company no havia declarat la zona secundària al seu servidor. Configuració que ha d'afegir el company:

```
zone "serveis06.test" { type secondary; file "/var/cache/bind/db.serveis06.test"; primaries { 192.168.2.6; }; };
```

---

## 6. Bloc 5 · Reenviador condicional

Primer es va configurar el servidor indicat al PDF (`81.88.57.102`):

```
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

![Captura 5a](IMG/Captura5a_diagnosi_reenviador_PDF.png)
*Captura 5a · El DNS del PDF no respon: SERVFAIL*

**Conclusió:** `81.88.57.102` respon al ping però no al port 53 (`timed out`), i per això BIND retorna `SERVFAIL`. Consultant els NS actuals del domini a través de 8.8.8.8 es veu que `escolapia.cat` ara està allotjat a `dns1.nominalia.com` (`81.88.61.3`) i `dns2.nominalia.com` (`81.88.63.48`). La guia permet utilitzar una altra IP si cal; s'han posat aquests dos servidors com a reenviadors. **Cal comentar-ho amb el docent.**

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
*Captura 5b · Reenviador condicional amb `dig` i `nslookup`*

**Conclusió:** amb els servidors actuals, la consulta retorna `NOERROR` amb els NS `dns1` i `dns2.nominalia.com`, tant amb `dig` com amb `nslookup` contra `192.168.2.6`.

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
*Captura 4a · IP, passarel·la i DNS del client*

![Captura 4b](IMG/Captura4b_client_proves_dig.png)
*Captura 4b · Proves de resolució des del client*

**Conclusió:** el client utilitza `192.168.2.6` com a únic DNS i hi arriba (ping amb 0 % de pèrdua). Des del client es resolen la zona pròpia (`nsl` i l'àlies `server`), la inversa (`.6` i `.215`), un domini extern (`google.com`, via reenviador absolut) i `escolapia.cat` (via reenviador condicional). La consulta sense `@` i `resolvectl query` també funcionen, cosa que demostra que el resolutor habitual del client fa servir el servidor del laboratori.

---

## 8. Bloc 7 · Diagnosi i resolució d'incidències

| Incidència | Diagnosi (eines) | Solució |
|---|---|---|
| `enp0s3` sense IPv4 en arrencar | `ip -br addr`; Netplan amb `dhcp4: true` i cap servidor DHCP al segment | IP estàtica amb Netplan i cloud-init desactivat per a la xarxa |
| Passarel·la desconeguda | Escaneig amb ping de `192.168.2.0/24`, `ip neigh`, ruta temporal i ping a 8.8.8.8 | G = `192.168.2.254` (l'únic equip que donava sortida a Internet) |
| `named-checkconf`: *expected quoted string near '/'* | `named-checkconf` assenyala la línia 7 | Faltaven les cometes del `directory`; fitxer corregit i revalidat |
| `escolapia.cat` → SERVFAIL (1) | `dig` directe a `81.88.57.102`: timed out; ping OK; NS reals via 8.8.8.8 | Reenviadors canviats als NS actuals (`81.88.61.3` i `81.88.63.48`) |
| `escolapia.cat` → SERVFAIL (2), després de reiniciar | `journalctl -u named`: *shut down hung fetch … escolapia.cat/DS*; `dig` directe als NS de nominalia: NOERROR `aa` | La validació DNSSEC demanava el registre DS als reenviadors, que no el tenen → `validate-except { "escolapia.cat"; };` |
| `waytoit.test` no es descarrega | `rndc refresh`, `journalctl`: *host unreachable*; `ip neigh`: FAILED | Configuració correcta; el primari `192.168.2.54` no estava a la xarxa. Pendent de repetir |
| El secundari `192.168.2.9` no té la zona | `dig @192.168.2.9 serveis06.test SOA +norecurse`: sense `aa` | Autoritzat al primari; falta la declaració secundària al servidor del company |
| Ubuntu bloquejat per un error del nucli | Traça del nucli a la consola, sense resposta al teclat | Reinici de la VM; configuració intacta (BIND actiu i zones carregades) |

![Captura 5c](IMG/Captura5c_diagnosi_dnssec_escolapia.png)
*Captura 5c · Diagnosi del SERVFAIL per DNSSEC i solució*

---

## 9. Estat final i tasques pendents

| Criteri | Estat |
|---|---|
| 1. Servidor i xarxa | Fet i comprovat |
| 2. BIND9, reenviador i seguretat | Fet i comprovat |
| 3. Zona directa | Fet i comprovat |
| 4. Zona inversa | Fet i comprovat |
| 5. Secundària i transferències | Configurat. Transferències pendents (primari del docent apagat; el company ha de declarar la zona) |
| 6. Reenviador condicional | Fet i comprovat (amb canvi d'IP justificat) |
| 7. Client | Fet i comprovat |
| 8. Diagnosi | Documentada (apartat 8) |
