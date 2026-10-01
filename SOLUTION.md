# Compte-rendu – TD Bitcoind 101

TD : [Elli610/Blockchain-101 – workshops/infrastructure/bitcoind-101](https://github.com/Elli610/Blockchain-101/tree/main/workshops/infrastructure/bitcoind-101)
Date : 1er octobre 2026

## Environnement

| | |
|---|---|
| VM | TP-MESIFI590426-01 – `vps-2aa1bf77.vps.ovh.net` (OVH) |
| OS | Debian GNU/Linux 13 (trixie), x86_64 |
| Ressources | 8 vCPU, 22 Go de RAM, 197 Go de disque, pas de swap |
| Utilisateur | `adm-mesifi` (sudo), connexion SSH par clé (`ssh-copy-id`) |
| Logiciels | Bitcoin Core 31.1, Fulcrum 2.1.2, Tor 0.4.9.13 |

### Choix du réseau : testnet4

Le TD demande au moins 1 To de disque. La VM n'a que 197 Go, alors que la blockchain mainnet complète dépasse 700 Go. Deux options :

- mainnet en mode `prune` : le nœud supprime les vieux blocs, mais c'est incompatible avec `txindex=1` et Fulcrum ne fonctionne pas sur un nœud élagué, donc la partie 2 devient impossible ;
- un réseau de test.

J'ai choisi **testnet4** : la chaîne tient en quelques Go, se synchronise en quelques heures, et toutes les étapes du TD restent faisables.

---

## Partie 1 – Nœud Bitcoin (bitcoind)

### 1. Installation de Bitcoin Core

```bash
mkdir downloads
cd downloads
wget https://bitcoincore.org/bin/bitcoin-core-31.1/bitcoin-31.1-x86_64-linux-gnu.tar.gz
wget https://bitcoincore.org/bin/bitcoin-core-31.1/SHA256SUMS
wget https://bitcoincore.org/bin/bitcoin-core-31.1/SHA256SUMS.asc
```

La 32.0 n'existait qu'en release candidate, j'ai donc pris la 31.1, dernière version stable.

Vérification selon la procédure de bitcoincore.org :

```bash
sha256sum --ignore-missing --check SHA256SUMS
# bitcoin-31.1-x86_64-linux-gnu.tar.gz: OK

git clone https://github.com/bitcoin-core/guix.sigs
gpg --import guix.sigs/builder-keys/*
gpg --verify SHA256SUMS.asc SHA256SUMS
# 11 signatures "Good signature" de builders
```

Extraction et installation :

```bash
tar xzf bitcoin-31.1-x86_64-linux-gnu.tar.gz
sudo install -m 0755 -o root -g root -t /usr/local/bin bitcoin-31.1/bin/*
bitcoind --version
# Bitcoin Core daemon version v31.1.0
```

### 2. Premier démarrage

```bash
bitcoind -daemon
# Bitcoin Core starting
ls ~/.bitcoin
tail -f ~/.bitcoin/testnet4/debug.log
bitcoin-cli getblockchaininfo
bitcoin-cli getconnectioncount
```

En testnet4, les données sont dans le sous-dossier `~/.bitcoin/testnet4/` (`blocks`, `chainstate`, `indexes`, `debug.log`…). Le `debug.log` montre la résolution des DNS seeds testnet4 puis les premières connexions aux pairs. `getblockchaininfo` renvoie `"chain": "testnet4"`, et l'en-tête de chaîne annonce environ 154 670 blocs.

### 3. Configuration (`~/.bitcoin/bitcoin.conf`)

Génération des identifiants RPC avec le script officiel :

```bash
cd ~/downloads
wget https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py
chmod +x rpcauth.py
./rpcauth.py tduser <mot-de-passe>
```

Le mot de passe a été généré aléatoirement (`openssl rand -hex 24`) et rangé dans `~/.bitcoin/rpc.pass` (chmod 600). La ligne `rpcauth=` produite a été copiée dans `bitcoin.conf`.

Fichier final :

```ini
# testnet4 (mainnet trop gros pour le disque) : config du TD dans la section [testnet4]
testnet4=1
[testnet4]
# Enable server mode
server=1
# Enable transaction indexing (useful for Electrum server)
txindex=1
# Run in the background
daemon=1
# Default RPC port
rpcport=8332
# Binds to all network interfaces
rpcbind=0.0.0.0
# Allows only the local machine to connect (localhost)
rpcallowip=127.0.0.1
# Allows all local IPs to connect
rpcallowip=192.0.0.0/16
# Publish ZMQ events
zmqpubrawblock=tcp://0.0.0.0:28332
zmqpubrawtx=tcp://0.0.0.0:28333
zmqpubhashblock=tcp://0.0.0.0:28334
# Grant special permissions to localhost
whitelist=127.0.0.1
rpcauth=tduser:<sel>$<hash>
proxy=127.0.0.1:9050
listen=1
bind=127.0.0.1
# allow connection through ipv4, ipv6 and Tor
onlynet=ipv4
onlynet=ipv6
onlynet=onion
```

Le contenu est celui du TD. La section `[testnet4]` est obligatoire : quand le nœud tourne sur un autre réseau que le mainnet, Bitcoin Core ignore `rpcport`, `rpcbind` et `bind` s'ils sont placés hors de la section de ce réseau.

Redémarrage, puis vérification de l'authentification RPC avec `tduser` :

```bash
bitcoin-cli stop
bitcoind
curl --user tduser:<mot-de-passe> --data-binary '{"jsonrpc":"1.0","id":"t","method":"getblockcount","params":[]}' \
     -H 'content-type: text/plain;' http://127.0.0.1:8332/
# {"result":51865,"error":null,"id":"t"}
```

Ports en écoute : RPC `0.0.0.0:8332`, ZMQ `0.0.0.0:28332-28334`, P2P `127.0.0.1:48333`.

### 4. Démarrage automatique (systemd)

J'ai repris le fichier `/etc/systemd/system/bitcoind.service` du TD en remplaçant `<YOURUSERNAME>` par `adm-mesifi`, et j'ai ajouté **une ligne** à `ExecStart` :

```ini
ExecStart=/usr/local/bin/bitcoind -daemon \
                            -pid=/run/bitcoind/bitcoind.pid \
                            -conf=/home/adm-mesifi/.bitcoin/bitcoin.conf \
                            -datadir=/home/adm-mesifi/.bitcoin \
                            -startupnotify="systemd-notify --ready"
```

Le reste du fichier est identique au TD : `Type=notify`, `NotifyAccess=all`, `PIDFile`, `Restart=on-failure`, les répertoires et le durcissement (`ProtectSystem`, `PrivateDevices`, `MemoryDenyWriteExecute`…).

Pourquoi cette ligne : avec l'unit du TD telle quelle, bitcoind démarre, mais le service reste en `activating` pour toujours. Avec `Type=notify`, systemd attend un message « READY » que bitcoind lancé en `-daemon` n'envoie pas, et `TimeoutStartSec=infinity` fait attendre systemd indéfiniment. Résultat : `sudo systemctl start bitcoind` ne rend jamais la main, et au boot `multi-user.target` n'est jamais atteint. L'option `-startupnotify` fait exécuter `systemd-notify --ready` à bitcoind une fois son initialisation terminée. C'est ce que fait l'unit officielle fournie avec Bitcoin Core (`contrib/init/bitcoind.service`).

```bash
sudo systemctl enable bitcoind
sudo systemctl start bitcoind     # rend la main en ~2 s
systemctl is-active bitcoind      # active
```

### 5. Intégration Tor

```bash
sudo apt install tor
sudo nano /etc/tor/torrc
```

Ajouté à `/etc/tor/torrc` :

```
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1
```

```bash
sudo systemctl restart tor
sudo usermod -a -G debian-tor adm-mesifi
```

Le bloc Tor de `bitcoin.conf` (`proxy`, `listen`, `bind`, `onlynet`) est montré plus haut.

Avant le reboot, `debug.log` affichait `tor: Authentication cookie /run/tor/control.authcookie could not be opened`. L'ajout au groupe `debian-tor` n'était pas encore pris en compte, c'est pour ça que le TD demande un reboot.

```bash
sudo reboot
bitcoin-cli getconnectioncount   # 5
bitcoin-cli getnetworkinfo
```

Résultat de `getnetworkinfo` :

| Réseau | reachable | proxy |
|---|---|---|
| ipv4 | true | 127.0.0.1:9050 |
| ipv6 | true | 127.0.0.1:9050 |
| onion | true | 127.0.0.1:9050 |

Adresse onion du nœud : `fjiuq56iftp7rp7yappabiavcsmuux5kpv4uh3glbyug5kqgri5v56qd.onion:48333`

Le nœud avait déjà des pairs, donc l'étape `addnode` (ajout manuel d'un nœud depuis bitnodes.io) n'a pas été nécessaire.

---

## Partie 2 – Serveur Electrum (Fulcrum)

### 1. Téléchargement et installation

```bash
cd ~/downloads
wget https://github.com/cculianu/Fulcrum/releases/download/v2.1.2/Fulcrum-2.1.2-x86_64-linux.tar.gz
wget https://github.com/cculianu/Fulcrum/releases/download/v2.1.2/Fulcrum-2.1.2-shasums.txt
wget https://github.com/cculianu/Fulcrum/releases/download/v2.1.2/Fulcrum-2.1.2-shasums.txt.asc
gpg --verify Fulcrum-2.1.2-shasums.txt.asc Fulcrum-2.1.2-shasums.txt
# Good signature from "Calin Culianu (NilacTheGrim) <calin.culianu@gmail.com>"
sha256sum --ignore-missing --check Fulcrum-2.1.2-shasums.txt
# Fulcrum-2.1.2-x86_64-linux.tar.gz: OK

cd ~
mkdir fulcrum
mkdir fulcrum_db
cd ~/downloads
tar xvf Fulcrum-*.tar.gz
mv Fulcrum-*-x86_64-linux/* /home/adm-mesifi/fulcrum
```

### 2. Certificat SSL

```bash
cd ~/fulcrum
openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out cert.pem
```

J'ai laissé toutes les questions vides. Le certificat auto-signé obtenu a pour sujet `C=AU, ST=Some-State, O=Internet Widgits Pty Ltd` et expire en septembre 2036.

### 3. Configuration (`~/fulcrum/fulcrum.conf`)

```bash
mv fulcrum-example-config.conf fulcrum.conf
nano fulcrum.conf
```

J'ai modifié les valeurs directement à leur emplacement dans le fichier d'exemple. Lignes actives :

```ini
datadir = /home/adm-mesifi/fulcrum_db
bitcoind = 127.0.0.1:8332
rpcuser = tduser
rpcpassword = <mot-de-passe>
ssl = 0.0.0.0:50002
cert = /home/adm-mesifi/fulcrum/cert.pem
key = /home/adm-mesifi/fulcrum/key.pem
peering = false
db_mem = 5000
banner = /data/fulcrum/banner.txt
```

`bitcoind = 127.0.0.1:8332` est la valeur par défaut du fichier d'exemple. Elle correspond au `rpcport=8332` du TD.

**`fast-sync = 5000` est impossible avec Fulcrum 2.x.** Avec cette ligne, le service refuse de démarrer :

> The conf file option `fast-sync` has been removed from Fulcrum since it is incompatible with the improved database consistency guarantees of Fulcrum. If you wish to leverage system memory to maximize initial sync speed, then please set the `db_mem` conf file option […]

Je l'ai donc remplacée par `db_mem = 5000`, qui donne 5000 MiB de mémoire à la base de données, soit l'équivalent des 5 Go du TD. Le log confirme `DB memory: 5000.00 MiB`.

### 4. Service systemd

`/etc/systemd/system/fulcrum.service`, identique au TD :

```ini
[Unit]
Description=Fulcrum
After=network.target

[Service]
ExecStart=/home/adm-mesifi/fulcrum/Fulcrum /home/adm-mesifi/fulcrum/fulcrum.conf
User=adm-mesifi
LimitNOFILE=8192
TimeoutStopSec=30min

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable fulcrum.service
sudo systemctl start fulcrum.service
sudo systemctl status fulcrum.service
journalctl -fu fulcrum.service
```

Extrait du log au démarrage :

```
Fulcrum 2.1.2 (Release 6c9f074f) - starting up ...
Max open files: 8192
DB memory: 5000.00 MiB
Coin: BTC
Chain: test4
BitcoinDMgr: starting 3 bitcoin RPC clients ...
BitcoinDMgr: started ok
```

### 5. Bannière

`/data/fulcrum/banner.txt`, créé avec `sudo` comme dans le TD :

```text
    ____      __
   / __/_  __/ /___________  ______ ___
  / /_/ / / / / ___/ ___/ / / / __ `__ \
 / __/ /_/ / / /__/ /  / /_/ / / / / / /
/_/  \__,_/_/\___/_/   \__,_/_/ /_/ /_/

server version: $SERVER_VERSION
bitcoind version: $DAEMON_VERSION
```

Le TD dit d'ajouter la ligne `banner = …` dans `/data/fulcrum/fulcrum.conf`, mais ce fichier n'existe pas : le service lit `~/fulcrum/fulcrum.conf`. J'ai donc ajouté la ligne à la fin de ce fichier, puis lancé `sudo systemctl restart fulcrum.service`.

---

## Écarts par rapport au TD

| Point | TD | Réalisé | Raison |
|---|---|---|---|
| Réseau | mainnet | testnet4, config du TD sous `[testnet4]` | 197 Go de disque pour plus de 700 Go de chaîne mainnet |
| Unit bitcoind | `-daemon` + `Type=notify` | + `-startupnotify="systemd-notify --ready"` | Sans cette ligne, le service reste bloqué en `activating` |
| Mémoire Fulcrum | `fast-sync = 5000` | `db_mem = 5000` | Option supprimée en Fulcrum 2.x, refusée au démarrage |
| Chemin de la bannière | `/data/fulcrum/fulcrum.conf` | `~/fulcrum/fulcrum.conf` | Le fichier `/data/fulcrum/fulcrum.conf` n'existe pas |

## Résultats (1er octobre 2026, 14 h 55)

La synchronisation complète de testnet4 a pris environ 1 h, de 13 h 53 à 14 h 54.

### Nœud bitcoind

```bash
bitcoin-cli getblockchaininfo
```

| Champ | Valeur |
|---|---|
| `chain` | `testnet4` |
| `blocks` / `headers` | 154 678 / 154 678 |
| `verificationprogress` | 1 |
| `initialblockdownload` | `false` |
| `size_on_disk` | 13,6 Go |

| Vérification | Résultat |
|---|---|
| `systemctl is-system-running` | `running` |
| `systemctl is-active bitcoind fulcrum tor@default` | `active` × 3 |
| `bitcoin-cli getconnectioncount` | 10 |
| `getnetworkinfo` : ipv4 / ipv6 / onion joignables | true / true / true, via `127.0.0.1:9050` |
| Adresse onion | `fjiuq56iftp7rp7yappabiavcsmuux5kpv4uh3glbyug5kqgri5v56qd.onion:48333` |
| `bitcoin-cli getindexinfo` | `txindex` synchronisé, `best_block_height` 154 678 |
| Espace disque | `~/.bitcoin` 15 Go, `~/fulcrum_db` 3,2 Go, 169 Go libres sur 197 Go |

### Masse monétaire (`gettxoutsetinfo`)

```bash
bitcoin-cli gettxoutsetinfo
```

```json
{
  "height": 154678,
  "bestblock": "00000000cf1dd01843ad5ee8c9f4e069f9def1053f926696cabcf4811e54693c",
  "txouts": 14259154,
  "transactions": 9372658,
  "disk_size": 1059792578,
  "total_amount": 7733449.94974240
}
```

Vérification : testnet4 n'a pas encore atteint le premier halving (bloc 210 000), donc chaque bloc a créé 50 tBTC. Le maximum théorique vaut 154 678 × 50 = 7 733 900 tBTC. Le set UTXO en contient 7 733 449,95. Les 450,05 tBTC d'écart ne sont pas dans le set UTXO : ce sont des sorties prouvablement non dépensables (`OP_RETURN`) et des récompenses que les mineurs n'ont pas réclamées en entier. Le calcul a pris 13 s.

### Serveur Fulcrum

Log de fin de synchronisation :

```
<Controller> Block height 154678, up-to-date
Starting listener service for SslSrv 0.0.0.0:50002 ...
Service started, listening for connections on 0.0.0.0:50002
```

Test depuis une machine externe (mon Mac), avec le protocole Electrum en JSON-RPC sur SSL :

```bash
( printf '%s\n' \
  '{"jsonrpc":"2.0","id":0,"method":"server.version","params":["test","1.4"]}' \
  '{"jsonrpc":"2.0","id":1,"method":"server.banner","params":[]}' \
  '{"jsonrpc":"2.0","id":2,"method":"blockchain.headers.subscribe","params":[]}'; sleep 3 ) \
| openssl s_client -quiet -no_ign_eof -connect vps-2aa1bf77.vps.ovh.net:50002
```

| Requête | Réponse |
|---|---|
| Handshake TLS | TLSv1.3, certificat auto-signé `O=Internet Widgits Pty Ltd` |
| `server.version` | `["Fulcrum 2.1.2", "1.4"]` |
| `blockchain.headers.subscribe` | `height: 154678`, identique à bitcoind |
| `server.banner` | la bannière du TD, avec les variables remplacées (voir ci-dessous) |

```text
    ____      __
   / __/_  __/ /___________  ______ ___
  / /_/ / / / / ___/ ___/ / / / __ `__ \
 / __/ /_/ / / /__/ /  / /_/ / / / / / /
/_/  \__,_/_/\___/_/   \__,_/_/ /_/ /_/

server version: 2.1.2
bitcoind version: 0.31.1
```

### Connexion d'un wallet

- **Electrum** : lancer `electrum --testnet4`, puis Tools → Network → Server, `vps-2aa1bf77.vps.ovh.net:50002`, SSL.
- **Sparrow** (en testnet4) : Preferences → Server → Private Electrum, hôte `vps-2aa1bf77.vps.ovh.net`, port 50002, SSL activé.

Le certificat étant auto-signé, il faut l'accepter à la première connexion.

## Commandes utiles

```bash
bitcoin-cli getblockchaininfo   # état de la synchronisation
bitcoin-cli getconnectioncount  # nombre de pairs
bitcoin-cli getnetworkinfo      # réseaux joignables, adresse onion
bitcoin-cli gettxoutsetinfo     # total des pièces en circulation
journalctl -fu fulcrum.service  # progression de Fulcrum
```
