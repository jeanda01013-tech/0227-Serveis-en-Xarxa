# Activitat inicial: instal·lació i documentació d’un servidor Ubuntu

**Alumne:** Jean David Colombo  
**Cicle formatiu:** CFGM SMX  
**Mòdul:** Servei de xarxes  
**Data:** 21/09/2026

![Portada de l’activitat](IMG/pagina_01_imatge_01.png)

---

## 1. Objectiu

L’objectiu d’aquesta activitat és instal·lar i documentar un servidor Ubuntu en una màquina virtual.

El servidor es planteja com a base per allotjar una pàgina web i permetre l’intercanvi d’informació amb altres usuaris.

Per dur a terme la pràctica, he recuperat coneixements del curs anterior, especialment l’ús d’Oracle VirtualBox i la configuració bàsica de màquines virtuals.

## 2. Creació de la màquina virtual

### 2.1. Programa de virtualització utilitzat

He utilitzat **Oracle VirtualBox** per crear la màquina virtual que allotja el servidor. L’assistent de creació permet definir les característiques del sistema abans d’iniciar-ne la instal·lació.

![Assistent de creació de la màquina virtual](IMG/pagina_03_imatge_01.png)

### 2.2. Memòria RAM i processador

A l’apartat de maquinari virtual he assignat **4.852 MB de memòria RAM** i **1 CPU**. Aquesta configuració proporciona recursos per executar Ubuntu Server sense necessitat d’un entorn gràfic.

![Assignació de memòria RAM i CPU](IMG/pagina_04_imatge_01.png)

### 2.3. Capacitat del disc virtual

He creat un disc virtual de **10 GB** en format **VDI**. L’opció de preassignar tota la mida del disc (*Pre-allocate Full Size*) està desactivada. Per tant, el fitxer del disc ocupa espai al sistema amfitrió a mesura que la màquina virtual el necessita.

![Configuració del disc virtual](IMG/pagina_04_imatge_02.png)

### 2.4. Imatge ISO utilitzada

Per instal·lar el sistema he seleccionat la imatge `ubuntu-24.04.5-live-server-amd64.iso`. VirtualBox identifica el sistema com a **Ubuntu 24.04 LTS (Noble Numbat), de 64 bits**.

![Selecció de la imatge ISO](IMG/pagina_05_imatge_01.png)

### 2.5. Configuració inicial de xarxa

A la configuració de xarxa de VirtualBox, l’adaptador 1 està habilitat i configurat en mode **NAT**, amb una targeta **Intel PRO/1000 MT Desktop**.

Aquest mode permet que la màquina virtual accedeixi a Internet a través de la màquina amfitriona, per exemple, per descarregar actualitzacions. En aquesta configuració, la màquina virtual no queda exposada directament a la xarxa externa.

![Configuració de l’adaptador de xarxa en mode NAT](IMG/pagina_06_imatge_01.png)

## 3. Instal·lació i configuració d’Ubuntu Server

### 3.1. Idioma i distribució del teclat

Durant l’inici de l’instal·lador he seleccionat **Español** com a idioma. També he triat la distribució de teclat corresponent perquè els caràcters especials, els accents i altres tecles funcionin correctament a la consola.

![Selecció de l’idioma de la instal·lació](IMG/pagina_07_imatge_01.png)

### 3.2. Configuració de xarxa

L’instal·lador ha detectat la interfície de xarxa `enp0s3` i li ha assignat automàticament, mitjançant DHCP, l’adreça **10.0.2.15/24**, pròpia de la xarxa NAT de VirtualBox.

A la configuració del servidor intermediari (*proxy*) he deixat el camp buit, ja que no necessito utilitzar cap proxy per accedir a Internet.

![Configuració de xarxa durant la instal·lació](IMG/pagina_08_imatge_01.png)

![Configuració del proxy](IMG/pagina_08_imatge_02.png)

### 3.3. Particionament del disc

He seleccionat l’opció guiada **Use an entire disk**, amb **LVM** activat i sense xifratge LUKS.

El resum del particionament mostra:

- Una partició `/boot` d’aproximadament **1,75 GB**, en format ext4.
- Una partició d’**1 MB** destinada a GRUB.
- La resta de l’espai, aproximadament **8,746 GB**, assignada a un volum lògic LVM muntat a `/`.

LVM facilita la gestió de l’emmagatzematge i permet modificar la mida dels volums lògics quan sigui necessari.

![Resum del particionament](IMG/pagina_09_imatge_01.png)

![Confirmació de la configuració d’emmagatzematge](IMG/pagina_09_imatge_02.png)

### 3.4. Creació de l’usuari administrador

A la pantalla *Profile configuration* he introduït les dades del perfil i he creat l’usuari **`usuari1`**. Aquest compte disposa de permisos d’administració mitjançant el grup `sudo`, que permet executar ordres amb privilegis elevats.

![Configuració del perfil i de l’usuari](IMG/pagina_10_imatge_01.png)

### 3.5. Nom del servidor

Durant la configuració inicial es va indicar el nom **`Struchserver`**. Més endavant, però, el nom es va modificar mitjançant `hostnamectl` a **`serverstruch`**, que és el que apareix a les comprovacions finals.

### 3.6. Instal·lació d’OpenSSH

He activat l’opció d’instal·lar el servidor **OpenSSH** per poder administrar la màquina virtual de manera remota mitjançant el protocol SSH.

La configuració seleccionada permet l’autenticació amb contrasenya i no incorpora cap clau SSH durant la instal·lació. A la pantalla de paquets addicionals (*Featured server snaps*) no he seleccionat cap paquet, per mantenir una instal·lació inicial mínima.

![Selecció de la instal·lació d’OpenSSH](IMG/pagina_11_imatge_01.png)

![Pantalla de paquets addicionals](IMG/pagina_11_imatge_02.png)

![Resum de la configuració d’OpenSSH](IMG/pagina_11_imatge_03.png)

### 3.7. Actualització del sistema

El registre final de la instal·lació mostra les diferents tasques executades per l’instal·lador, com ara la còpia dels fitxers del sistema, la instal·lació del nucli (*kernel*) i la configuració de GRUB.

També s’hi indica la descàrrega i instal·lació d’actualitzacions de seguretat abans del reinici.

![Procés final de la instal·lació](IMG/pagina_12_imatge_01.png)

![Registre de la instal·lació i de les actualitzacions](IMG/pagina_12_imatge_02.png)

### 3.8. Configuració de la data i l’hora

He desactivat la sincronització automàtica de l’hora amb l’ordre següent:

```bash
sudo timedatectl set-ntp false
```

Després he establert manualment la data i l’hora:

```bash
sudo timedatectl set-time '2026-09-21 15:52:00'
```

La consulta amb `timedatectl` mostra la zona horària `Etc/UTC`, la sincronització del rellotge desactivada i el servei NTP inactiu.

![Configuració de la data i l’hora](IMG/pagina_13_imatge_01.png)

### 3.9. Altres configuracions realitzades

He canviat el nom del servidor amb aquesta ordre:

```bash
sudo hostnamectl set-hostname serverstruch
```

He comprovat el canvi executant:

```bash
hostname -f
```

El resultat obtingut és `serverstruch`.

![Canvi i comprovació del nom del servidor](IMG/pagina_13_imatge_02.png)

## 4. Comprovacions finals

Després de completar la instal·lació, he executat diverses ordres per comprovar l’usuari actiu, els permisos, el nom del servidor, la configuració de xarxa, el DNS, l’hora del sistema i els ports en escolta.

### 4.1. Usuari actual: `whoami`

Aquesta ordre mostra l’usuari amb què s’ha iniciat la sessió. El resultat és `usuari1`.

![Resultat de whoami](IMG/pagina_14_imatge_01.png)

### 4.2. Comprovació dels privilegis: `sudo whoami`

En executar l’ordre amb `sudo`, el resultat és `root`. Això confirma que l’usuari pot executar ordres amb privilegis d’administrador.

![Resultat de sudo whoami](IMG/pagina_14_imatge_02.png)

### 4.3. Nom del servidor: `hostname`

L’ordre `hostname` retorna `serverstruch`, el nom configurat per al servidor.

![Resultat de hostname](IMG/pagina_14_imatge_03.png)

### 4.4. Nom complet del servidor: `hostname -f`

La consulta amb `hostname -f` també retorna `serverstruch`.

![Resultat de hostname -f](IMG/pagina_14_imatge_04.png)

### 4.5. Adreces de xarxa: `ip -br a`

Aquesta ordre mostra un resum de les interfícies de xarxa i les seves adreces. La interfície `enp0s3` apareix activa amb l’adreça **10.0.2.15/24**.

![Resultat de ip -br a](IMG/pagina_14_imatge_05.png)

### 4.6. Taula d’encaminament: `ip route`

La sortida mostra la ruta per defecte a través de **10.0.2.2**, associada a la interfície `enp0s3`. També s’hi observen les rutes de la xarxa local.

![Resultat de ip route](IMG/pagina_14_imatge_06.png)

### 4.7. Estat del DNS: `resolvectl status`

Aquesta ordre permet consultar la configuració del resolvedor DNS. La sortida mostra la interfície `enp0s3` i els servidors DNS configurats, entre altres dades del servei.

![Resultat de resolvectl status](IMG/pagina_14_imatge_07.png)

### 4.8. Data, hora i sincronització: `timedatectl`

La sortida confirma la zona horària `Etc/UTC` i indica que la sincronització del rellotge del sistema i el servei NTP estan desactivats.

![Resultat de timedatectl](IMG/pagina_14_imatge_08.png)

### 4.9. Ports en escolta: `sudo ss -ltnp`

Aquesta ordre mostra els sockets TCP que estan en estat d’escolta, juntament amb les adreces, els ports i els processos associats.

![Resultat de sudo ss -ltnp](IMG/pagina_14_imatge_09.png)

## 5. Incidències

En el document original no s’hi descriu cap incidència concreta durant la pràctica. Per tant, no s’hi afegeix cap error ni cap solució que no estiguin documentats.

## 6. Conclusions

### Quina part m’ha resultat més fàcil?

La creació de la màquina virtual amb VirtualBox. La configuració de la memòria RAM, del disc virtual i de la imatge ISO és un procés guiat que ja coneixia del curs anterior.

### Quina part m’ha costat més?

La configuració de xarxa i la interpretació dels noms i les adreces. Sobretot, he hagut de distingir entre l’adreça IP de la màquina virtual (**10.0.2.15**), la porta d’enllaç (**10.0.2.2**) i els servidors DNS. També m’ha costat interpretar la informació de les ordres `ip route`, `resolvectl status` i `ss -ltnp`.

### Què he necessitat recuperar del curs anterior?

He recuperat el funcionament bàsic de VirtualBox: crear màquines virtuals, configurar els adaptadors de xarxa i muntar una imatge ISO. També he repassat ordres bàsiques del terminal Linux, especialment l’ús de `sudo`.

### Què considero que hauria de repassar?

Hauria de practicar el particionament amb LVM, la configuració manual de xarxa i DNS i les ordres de diagnòstic, com ara `ip`, `ss` i `resolvectl`. Això em permetria treballar amb més autonomia i consultar menys sovint els apunts.

### Podria repetir el procés amb més autonomia?

Sí. Podria repetir la instal·lació sense gaire dificultat. En canvi, per a la configuració de xarxa i dels serveis encara consultaria la documentació quan fos necessari, tot i que ara ja sé quina informació he de buscar i com interpretar-la.
