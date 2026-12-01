# Pràctica de DNS i mDNS

## Objectiu

Fer consultes DNS amb `nslookup` i `dig`, veure la diferència entre respostes autoritatives i no autoritatives, consultar registres NS, MX i SOA i provar la resolució de noms amb mDNS.


## 1. Consultar la IP de `www.xtec.cat`

**Comanda:**

```bash
nslookup www.xtec.cat
```

**Resultat observat:**

- Servidor DNS configurat: `127.0.0.53`.
- Resposta no autoritativa (*Non-authoritative answer*).
- Adreça IPv4 retornada: `83.247.151.214`.

La resposta no és autoritativa perquè el servidor local només l'ha obtinguda de consulta a un altre servidor DNS. No és el servidor principal que guarda la informació del domini.

![Captura 1: consulta de www.xtec.cat](IMG/1.png)

## 2. Consultar els servidors NS de `upf.edu` mitjançant Google DNS

**Comanda:**

```bash
nslookup -type=NS upf.edu 8.8.8.8
```

**Resultat observat:**

Hem preguntat a Google DNS (`8.8.8.8`) i la resposta no és autoritativa. S'han obtingut aquests servidors de noms:

- `ns1.upf.edu`
- `ns6.upf.edu`
- `ns3.upf.edu`
- `ns2.upf.edu`

Aquests són els servidors NS que publica el domini `upf.edu`.

![Captura 2: servidors NS de upf.edu](IMG/2.png)

## 3. Consultar `upf.edu` directament a un dels seus servidors DNS

**Comanda:**

```bash
dig @ns1.upf.edu upf.edu NS
```

**Resultat observat:**

La consulta retorna els registres NS de `upf.edu` i mostra l'estat `NOERROR`. A la capçalera apareixen les banderes `qr rd ra`, però **no apareix `aa`** (*Authoritative Answer*).

Per això, aquesta captura no prova que la resposta sigui autoritativa, encara que la consulta s'hagi enviat a `ns1.upf.edu`.

![Captura 3: consulta a ns1.upf.edu](IMG/3.png)

## 4. Consultar els servidors de correu de `upf.edu`

**Comanda:**

```bash
dig upf.edu MX
```

**Resultat observat:**

La consulta retorna cinc registres MX. Els valors observats són `10`, `1`, `5`, `5` i `10`. Corresponen a servidors de correu de Google (`aspmx.l.google.com` i els alternatius `alt*.aspmx.l.google.com`).

Un número més baix indica que el servidor té més prioritat per rebre correu.

![Captura 4: registres MX de upf.edu](IMG/4.png)

## 5. Consultar `escolapia.cat` des del servidor DNS de la UPF

**Comanda:**

```bash
dig @ns1.upf.edu escolapia.cat A +norecurse
```

**Resultat observat:**

El servidor `ns1.upf.edu` retorna `REFUSED` i no mostra respostes a la secció ANSWER. Això vol dir que rebutja la consulta i no dona informació autoritativa sobre `escolapia.cat`.

La captura mostra que no hem aconseguit cap registre A del domini des del servidor DNS de la UPF.

![Captura 5: consulta d'escolapia.cat a ns1.upf.edu](IMG/5.png)

## 6. Mostrar el registre SOA de `escolapia.cat`

**Comanda:**

```bash
dig escolapia.cat SOA
```

**Resultat observat:**

La resposta inclou un registre SOA (*Start of Authority*) amb les dades següents:

- **Servidor principal (MNAME):** `dns1.nominalia.com`.
- **Correu de l'administrador (RNAME):** `root.dns1.nominalia.com`.
- **Número de sèrie:** `1793796590`.
- **Refresh:** `86400` segons.
- **Retry:** `7200` segons.
- **Expire:** `2592000` segons.
- **Minimum:** `800` segons.

El registre SOA conté dades administratives i els temps que fan servir els servidors per sincronitzar la zona DNS.

![Captura 6: registre SOA d'escolapia.cat](IMG/6.png)

## 7. Consulta mDNS entre màquines

**Comanda que es veu a la captura:**

```powershell
ping jean-VirtualBox.local
```

**Resultat observat:**

La màquina resol el nom `jean-VirtualBox.local` a l'adreça IPv6 local d'enllaç:

`fe80::5915:6c44:ee1a:7699%14`

Les quatre peticions tenen resposta i no es perd cap paquet. El sufix `.local` s'utilitza per a la resolució de noms amb mDNS.

**Nota sobre la captura:** el terminal és Windows PowerShell (`PS C:\...`), no Linux. Aquesta prova resol el nom `jean-VirtualBox.local` des de Windows, però no mostra una consulta entre dues màquines virtuals Linux. Si cal demostrar-ho amb dues VMs Linux, s'hauria de repetir la prova des de la primera VM amb `avahi-resolve-host-name nom-de-la-segona.local` i adjuntar, la nova captura.

![Captura 7: resolució mDNS del nom jean-VirtualBox.local](IMG/7.png)
