# Rapport de TP : Installation et configuration d'un serveur DHCP avec Kea

**École Supérieure Polytechnique de Dakar (DGI-ESP / UCAD)**

**Matière : Services Réseaux Avancés**

| Réalisé par   |                         |
| ------------- | ----------------------- |
| Nom et prénom | Fatoumata Bintou TRAORE |
| Nom et prénom | Moussa SIDIME           |

**Enseignant :** Dr. GUEYE

---

## Objectif

Ce TP a pour but d'installer et de configurer un serveur DHCP IPv4 avec **Kea** (`kea-dhcp4-server`) : déclarer un sous-réseau avec un pool d'adresses et une réservation par adresse MAC, valider la syntaxe de la configuration puis démarrer le service, observer le cycle DORA depuis un poste client avec Wireshark, vérifier que le poste dont le MAC est réservé reçoit toujours l'adresse fixée, et enfin basculer le stockage des baux vers une base MySQL et interroger les baux actifs par l'API REST. Le rapport couvre cinq parties : installation et préparation, validation et démarrage, cycle DORA, réservation par MAC, backend MySQL et API REST.

## Environnement de travail

Le TP a été réalisé sur une machine Ubuntu jouant le rôle de serveur DHCP :

| Machine            | Système                       | Adresse IP                 | Rôle                     |
| ------------------ | ----------------------------- | -------------------------- | ------------------------ |
| Machine 1 (Ubuntu) | Ubuntu 24.04 (dépôts `noble`) | 192.168.1.28/24 (`wlp1s0`) | Serveur DHCP (Kea 2.4.1) |

<!-- À compléter : ligne du poste client (système, adresse MAC, rôle) utilisé pour la partie 3 et 4. -->

Le serveur étant de la famille Debian/Ubuntu, les commandes utilisent `apt`. Le serveur est rattaché au réseau par l'interface Wi-Fi `wlp1s0`, la passerelle par défaut est `192.168.1.1`.

---

# Partie 1 : Installation et préparation du serveur Kea

### 1. Installation du serveur DHCP

Le paquet `kea-dhcp4-server` est installé depuis les dépôts Ubuntu. La capture montre la résolution des dépendances : un seul nouveau paquet est installé (`kea-dhcp4-server`), le paquet `kea-doc` est seulement suggéré. Le résumé indique 0 mis à jour, 1 nouvellement installé, 0 à enlever et 112 non mis à jour, pour 370 ko à télécharger.

```bash
sudo apt install kea-dhcp4-server
```

![Figure 1 : Installation du paquet kea-dhcp4-server (1 nouveau paquet, 370 ko)](./captures/images-dhcp/images1.png)

### 2. Vérification de la version

La commande `kea-dhcp4 -V` confirme l'installation. Kea est en version **2.4.1** (« tarball »), liée à `log4cplus 2.0.8` et à `OpenSSL 3.0.13`. Trois backends de base de données sont compilés : MySQL (backend 19.0, bibliothèque 8.0.46), PostgreSQL (backend 18.0, bibliothèque 190000) et Memfile (backend 3.0). Les backends MySQL et Memfile serviront dans la partie 5.

```bash
kea-dhcp4 -V
```

![Figure 2 : Version de Kea (2.4.1) et backends disponibles (MySQL, PostgreSQL, Memfile)](./captures/images-dhcp/images2.png)

### 3. Vérification du service

Le service est contrôlé avec systemctl. La capture indique que `kea-dhcp4-server.service` (« Kea IPv4 DHCP daemon ») est **chargé et activé** (`enabled`, il démarre donc avec la machine) et **actif (running)** depuis le mercredi 9 décembre 2026 à 21:14:30 GMT, depuis 27 minutes. Le processus principal est `kea-dhcp4` (PID 469208), lancé avec `/usr/sbin/kea-dhcp4 -c /etc/kea/kea-dhcp4.conf`. Le fichier de configuration utilisé est donc `/etc/kea/kea-dhcp4.conf`.

```bash
systemctl status kea-dhcp4-server.service
```

![Figure 3 : Service kea-dhcp4-server actif (running) et activé](./captures/images-dhcp/images3.png)

### 4. Identification de l'interface réseau

Avant de configurer Kea, il faut savoir sur quelle interface il doit écouter. La commande `ip -br address` liste les interfaces :

```bash
ip -br address
```

- `lo` : UNKNOWN, 127.0.0.1/8 et ::1/128 ;
- `enp0s31f6` : **DOWN**, sans adresse (interface filaire) ;
- `wlp1s0` : **UP**, avec l'adresse **192.168.1.28/24** et des adresses IPv6 ;
- `br-44e0146bf5fe` : DOWN, 172.18.0.1/16 ;
- `docker0` : DOWN, 172.17.0.1/16.

![Figure 4 : Interfaces réseau de la machine (wlp1s0 est la seule interface UP)](./captures/images-dhcp/images4.png)

La table de routage est ensuite affichée avec `ip route` :

```bash
ip route
```

Elle contient la route par défaut `via 192.168.1.1 dev wlp1s0 proto dhcp src 192.168.1.28 metric 600`, le réseau `192.168.1.0/24` sur `wlp1s0` (`scope link`), ainsi que les réseaux Docker `172.17.0.0/16` (`docker0`) et `172.18.0.0/16` (`br-44e0146bf5fe`), tous deux en `linkdown`. Le serveur a donc lui-même obtenu son adresse par DHCP (`proto dhcp`) sur l'interface `wlp1s0`, qui est la seule interface active.

![Figure 5 : Table de routage (route par défaut via 192.168.1.1 sur wlp1s0)](./captures/images-dhcp/images5.png)

### 5. Sauvegarde de la configuration initiale

Avant toute modification, le fichier de configuration d'origine est copié en `.bak` pour pouvoir revenir en arrière. Le mot de passe de l'utilisateur `fatima` est demandé par `sudo`.

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
```

![Figure 6 : Sauvegarde de kea-dhcp4.conf en kea-dhcp4.conf.bak](./captures/images-dhcp/images6.png)

### 6. Configuration du sous-réseau, du pool et de la réservation

Le fichier `/etc/kea/kea-dhcp4.conf` est modifié. Dans le fichier de configuration, l'interface d'écoute `enp0s3` a été remplacée par `wlp1s0`, puisque c'est l'interface réellement active sur la machine (étape 4). Les messages du journal de la partie suivante confirment le résultat : un sous-réseau `192.168.10.0/24` avec `t1=900`, `t2=1800` et `valid-lifetime=3600`, et une écoute sur `wlp1s0`.

<!-- À compléter : insérer ici le contenu de /etc/kea/kea-dhcp4.conf (pool d'adresses et réservation hw-address du poste client) et, si disponible, la capture correspondante :
![Figure : Contenu du fichier /etc/kea/kea-dhcp4.conf](./captures/images-dhcp/images18.png)
-->

---

# Partie 2 : Validation de la syntaxe et démarrage du service

### 1. Test de la configuration

La syntaxe du fichier est validée avant de redémarrer le service, avec l'option `-t` de `kea-dhcp4` :

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

La capture montre la sortie du test (processus de test PID 472447, distinct du service PID 469208). Aucune erreur n'apparaît dans la partie visible ; on y lit :

- `HOSTS_BACKENDS_REGISTERED` : les types de backends d'hôtes disponibles sont `mysql` et `postgresql` ;
- un avertissement `DHCPSRV_MT_DISABLED_QUEUE_CONTROL` : le contrôle de file d'attente DHCP est désactivé lorsque le multi-threading est activé ;
- un avertissement `DHCP4_RESERVATIONS_LOOKUP_FIRST_ENABLED` : avec le multi-threading, la recherche des réservations d'hôtes est toujours effectuée en premier ;
- `DHCPSRV_CFGMGR_NEW_SUBNET4` : un nouveau sous-réseau est ajouté à la configuration, `192.168.10.0/24`, avec `t1=900`, `t2=1800` et `valid-lifetime=3600` ;
- `DHCPSRV_CFGMGR_SOCKET_TYPE_SELECT` : le type de socket utilisé est `raw` ;
- `DHCPSRV_CFGMGR_ADD_IFACE` : Kea écoute sur l'interface `wlp1s0` ;
- `DHCPSRV_CFGMGR_SOCKET_TYPE_DEFAULT` : le paramètre `dhcp-socket-type` n'est pas précisé, la valeur par défaut `raw` est donc utilisée.

![Figure 7 : Sortie du test de configuration (sous-réseau 192.168.10.0/24, écoute sur wlp1s0)](./captures/images-dhcp/images7.png)

### 2. Démarrage du service

Le service est contrôlé avec `systemctl status`. Il est **actif (running)** et **activé**, avec le processus `kea-dhcp4` (PID 469208) lancé avec `/etc/kea/kea-dhcp4.conf`. Le statut indique un démarrage depuis 21:14:30 GMT, il y a 47 minutes, pour 7,9 Mo de mémoire (pic à 15,2 Mo) et 316 ms de CPU.

```bash
systemctl status kea-dhcp4-server.service
```

![Figure 8 : Service kea-dhcp4-server actif (running) depuis 47 minutes](./captures/images-dhcp/images8.png)

### 3. Validation et journalisation

Le journal du service est suivi en direct avec `journalctl` (le mot de passe `sudo` est demandé) :

```bash
sudo journalctl -fu kea-dhcp4-server
```

Les premières lignes, datées du 9 décembre à 22:14:31 (heure locale), montrent le nettoyage du fichier de baux (_Lease File Cleanup_) : `DHCPSRV_MEMFILE_LFC_START` puis `DHCPSRV_MEMFILE_LFC_EXECUTE`, qui exécute `/usr/sbin/kea-lfc -4` sur les fichiers `/var/lib/kea/kea-leases4.csv.2`, `.csv.1`, `.csv.output`, `.csv.completed` et `.csv.pid`. Un second processus, `DhcpLFC` (PID 473714), journalise `LFC_START` (début du nettoyage) puis `LFC_PROCESSING` (copie du fichier précédent). Ces lignes montrent qu'à ce stade les baux sont stockés dans un **fichier CSV** (backend Memfile), `/var/lib/kea/kea-leases4.csv`, ce que la partie 5 remplace par MySQL.

![Figure 9 : Journal du service : nettoyage du fichier de baux (backend Memfile)](./captures/images-dhcp/images9.png)

---

# Partie 3 : Observation du cycle DORA avec Wireshark

**Principe.** Un poste client qui demande une adresse échange quatre messages avec le serveur : **D**iscover (le client cherche un serveur, en diffusion), **O**ffer (le serveur propose une adresse), **R**equest (le client demande l'adresse proposée) et **A**cknowledge (le serveur confirme le bail). Dans Wireshark, ces messages sont filtrés avec :

```
bootp
```

<!-- À compléter : captures Wireshark du client (Discover, Offer, Request, ACK) avec le filtre bootp et ce qu'on y lit (adresse offerte, adresse MAC du client, identifiant du serveur, durée du bail).
![Figure : Cycle DORA observé dans Wireshark avec le filtre bootp](./captures/images-dhcp/images19.png)
-->

---

# Partie 4 : Vérification de la réservation par adresse MAC

Le poste client dont l'adresse MAC est déclarée dans la réservation doit recevoir à chaque demande l'adresse fixée dans la configuration, et non une adresse prise au hasard dans le pool.

<!-- À compléter : captures de la demande d'adresse répétée sur le poste réservé (par exemple plusieurs renouvellements) montrant que l'adresse reçue est toujours la même.
![Figure : Le poste réservé reçoit systématiquement l'adresse fixée](./captures/images-dhcp/images20.png)
-->

---

# Partie 5 : Backend MySQL et API REST

### 1. Vérification des paquets

On vérifie d'abord les versions disponibles des paquets nécessaires avec `apt-cache policy` :

```bash
apt-cache policy kea-admin kea-dhcp4-server mysql-server
```

La capture indique :

- `kea-admin` : version installée et candidate `2.4.1-3ubuntu0.2` ;
- `kea-dhcp4-server` : version installée et candidate `2.4.1-3ubuntu0.2` ;
- `mysql-server` : version installée `8.0.46-0ubuntu0.24.04.5`, candidate `8.0.46-0ubuntu0.24.04.6`, une mise à jour est donc disponible. Les paquets viennent des dépôts `noble`, `noble-updates` et `noble-security`.

![Figure 10 : Versions de kea-admin, kea-dhcp4-server et mysql-server (apt-cache policy)](./captures/images-dhcp/images10.png)

### 2. Installation de MySQL et de kea-admin

```bash
sudo apt install kea-admin mysql-server
```

`kea-admin` est déjà à la version la plus récente (2.4.1-3ubuntu0.2). Les paquets `libmysqlclient21`, `mysql-client-8.0`, `mysql-client-core-8.0`, `mysql-server-8.0` et `mysql-server-core-8.0` sont installés comme dépendances, `mailx` et `tinyca` sont seulement suggérés. Les paquets `mysql-server` et ses composants sont également mis à jour (le résumé final est coupé en bas de la capture, il commence par « 6 mis à jour »).

![Figure 11 : Installation de mysql-server et kea-admin](./captures/images-dhcp/images11.png)

### 3. Création de la base de données

Une session d'administration MySQL est ouverte avec `sudo mysql`. Le moniteur MySQL s'ouvre (identifiant de connexion 8, serveur `8.0.46-0ubuntu0.24.04.6`) et l'invite `mysql>` s'affiche.

```bash
sudo mysql
```

![Figure 12 : Ouverture d'une session MySQL en administrateur](./captures/images-dhcp/images12.png)

<!-- À compléter si besoin : capture de la commande CREATE DATABASE kea; (non visible sur les captures fournies). -->

On crée ensuite l'utilisateur `kea` (accessible depuis `localhost`) et on lui donne tous les privilèges sur la base `kea`. Les deux requêtes répondent `Query OK, 0 rows affected`, puis on quitte avec `exit` (« Bye »).

```sql
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'Passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
exit
```

![Figure 13 : Création de l'utilisateur kea et attribution des privilèges sur la base kea](./captures/images-dhcp/images13.png)

### 4. Initialisation de la base pour Kea

Avant l'initialisation, on active dans MySQL la variable globale `log_bin_trust_function_creators`. Elle permet à un utilisateur sans privilège SUPER de créer les fonctions et déclencheurs du schéma Kea lorsque le journal binaire est actif. La requête `set global` répond `Query OK` avec 1 avertissement, puis `show variables like 'log_bin_trust_function_creators'` affiche la valeur **ON**.

```sql
set global log_bin_trust_function_creators = 1;
show variables like 'log_bin_trust_function_creators';
exit;
```

![Figure 14 : Activation de log_bin_trust_function_creators (valeur ON)](./captures/images-dhcp/images14.png)

Le schéma est ensuite créé avec `kea-admin db-init`, en indiquant le type de base (`mysql`), l'utilisateur (`-u kea`), son mot de passe (`-p`) et le nom de la base (`-n kea`) :

```bash
sudo kea-admin db-init mysql -u kea -p 'Passer123' -n kea
```

La sortie montre les étapes : « Checking if there is a database initialized already... », « Verifying create permissions for kea », la version `MySQL Version is: 8.0.46-0ubuntu0.24.04.6`, puis « Initializing database using script /usr/share/kea/scripts/mysql/dhcpdb_create.mysql ». Chaque appel à `mysql` affiche l'avertissement « Using a password on the command line interface can be insecure », parce que le mot de passe est passé en clair dans la commande. La capture s'arrête pendant l'exécution du script d'initialisation.

![Figure 15 : Initialisation de la base kea avec kea-admin db-init mysql](./captures/images-dhcp/images15.png)

<!-- À compléter : configuration de lease-database (type mysql) dans /etc/kea/kea-dhcp4.conf et redémarrage du service pour que Kea stocke les baux dans MySQL. -->

### 5. Le Control Agent et l'API REST

Kea expose une API REST par son **Control Agent**. Les commandes sont envoyées en JSON avec `curl`, en POST, à l'adresse `http://127.0.0.1:8000`.

**Lister les baux actifs.** La commande `lease4-get-all` est envoyée au service `dhcp4` :

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' \
http://127.0.0.1:8000
```

Le Control Agent répond, mais refuse la requête : `{ "result": 401, "text": "Unauthorized" }`. Le code 401 signifie qu'une authentification HTTP est exigée et que la requête a été envoyée sans identifiants.

![Figure 16 : Requête lease4-get-all : réponse 401 Unauthorized](./captures/images-dhcp/images16.png)

**Récupérer la configuration active.** La commande `config-get` est envoyée de la même manière au service `dhcp4`. Lors du test, la commande a été tapée `url` au lieu de `curl` (la lettre « c » manque) : le terminal répond « La commande « url » n'a pas été trouvée » et propose des commandes proches (`curl` du snap curl 8.23.0, `curl` du deb curl 8.5.0-2ubuntu10.14, `urh`, `erl`, `yurl`, etc.). La requête n'a donc pas été envoyée et la configuration n'apparaît pas sur cette capture. Il suffit de retaper la commande avec `curl`.

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{ "command": "config-get", "service": ["dhcp4"] }' \
http://127.0.0.1:8000
```

![Figure 17 : Commande « url » introuvable (faute de frappe sur curl) lors de config-get](./captures/images-dhcp/images17.png)

<!-- À compléter : requête lease4-get-all authentifiée (avec -u utilisateur:mot_de_passe) listant les baux, ou capture de la table lease4 dans MySQL. -->

---

## Conclusion

Ce TP a permis d'installer Kea DHCPv4 (version 2.4.1) sur une machine Ubuntu 24.04, de repérer l'interface active (`wlp1s0`, 192.168.1.28/24), de sauvegarder puis modifier le fichier `/etc/kea/kea-dhcp4.conf` en remplaçant l'interface `enp0s3` par `wlp1s0`, et de valider la configuration avec `kea-dhcp4 -t` : la sortie montre le sous-réseau `192.168.10.0/24` (`t1=900`, `t2=1800`, durée de bail 3600 s) et une écoute sur `wlp1s0`. Le service `kea-dhcp4-server` est actif et activé au démarrage, et son journal montre que les baux sont d'abord conservés dans un fichier CSV (backend Memfile).

<!-- À compléter : phrases sur le cycle DORA observé avec Wireshark (filtre bootp) et sur la réservation par adresse MAC (le poste réservé reçoit toujours l'adresse fixée). -->

La dernière partie a préparé le passage au backend MySQL : installation de `mysql-server` et `kea-admin`, création de l'utilisateur `kea` avec ses privilèges sur la base `kea`, activation de `log_bin_trust_function_creators` puis lancement de `kea-admin db-init mysql`. Enfin, l'API REST du Control Agent répond sur `127.0.0.1:8000` mais renvoie une erreur 401 (Unauthorized) à la commande `lease4-get-all` : l'accès à l'API demande une authentification, et les identifiants doivent être fournis pour lister les baux actifs. Passer le mot de passe MySQL en clair dans la commande `db-init` est pratique pour un TP, mais déconseillé en production.
