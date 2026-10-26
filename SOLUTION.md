# Compte-rendu – TD Bitcoind 101

TD : [Elli610/Blockchain-101 – workshops/infrastructure/bitcoind-101](https://github.com/Elli610/Blockchain-101/tree/main/workshops/infrastructure/bitcoind-101)
Réalisé du 1er au 26 octobre 2026, sur le **mainnet**.

## Environnement

| | |
|---|---|
| VM | TP-MESIFI590426-01 – `vps-2aa1bf77.vps.ovh.net` (OVH) |
| OS | Debian GNU/Linux 13 (trixie), x86_64 |
| CPU / RAM | 8 vCPU, 22 Go de RAM, pas de swap |
| Disque `sda` | 200 Go, système (`/`) – disque **rapide** (latence de lecture ~0,5 ms) |
| Disque `sdb` | 1000 Gio, livré vierge, monté sur `/data/bitcoin` – disque réseau **lent** (latence ~13,6 ms) |
| Utilisateur | `adm-mesifi` (sudo), connexion SSH par clé (`ssh-copy-id`) |
| Logiciels | Bitcoin Core 31.1, electrs 0.12.0, nginx 1.26.3, Tor 0.4.9.14 |

## Historique

| Date | Étape |
|---|---|
| 1er oct. | Installation et TD complet sur **testnet4** (bitcoind + Tor + Fulcrum). L'espace disque avait été mesuré avec `df -h`, qui ne montre que les systèmes de fichiers montés : on ne voyait que les 197 Go de `sda`, trop peu pour le mainnet. |
| 14 oct. | `lsblk` révèle un second disque de 1 To (`sdb`), vierge et non monté, présent depuis la création de la VM. Formatage, montage et passage au **mainnet**. |
| 16 oct. | Synchronisation de bitcoind terminée. Démarrage de Fulcrum. |
| 18 oct. | Fulcrum s'arrête au bloc 884 000 : `No space left on device`. Son index (168 Go à 91 %) ne tient pas sur `sda`. |
| 20 oct. | Fulcrum est remplacé par **electrs**, l'autre serveur Electrum cité par le TD : il est installé, avec nginx devant lui pour le SSL. |
| 21 oct. | Index electrs terminé (58 Go). Tous les tests passent. |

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

`SHA256SUMS` prouve que l'archive correspond à la liste officielle. `SHA256SUMS.asc` prouve que cette liste a été signée par 11 développeurs indépendants qui ont recompilé Bitcoin Core et obtenu les mêmes binaires (builds reproductibles Guix).

```bash
tar xzf bitcoin-31.1-x86_64-linux-gnu.tar.gz
sudo install -m 0755 -o root -g root -t /usr/local/bin bitcoin-31.1/bin/*
bitcoind --version
# Bitcoin Core daemon version v31.1.0
```

### 2. Stockage

Le mainnet occupe près de 900 Go : blocs 827 Go, `txindex` 71 Go, `chainstate` 14 Go. Les données vont donc sur le disque de 1 To :

```bash
sudo mkfs.ext4 -m 0 -L bitcoin /dev/sdb      # -m 0 : pas de 5 % réservés à root (≈ 50 Go de plus)
sudo mkdir -p /data/bitcoin
echo "UUID=<uuid> /data/bitcoin ext4 defaults,nofail,discard 0 2" | sudo tee -a /etc/fstab
sudo mount /data/bitcoin
sudo chown adm-mesifi:adm-mesifi /data/bitcoin
ln -s /data/bitcoin ~/.bitcoin
```

Avec le lien symbolique `~/.bitcoin → /data/bitcoin`, l'unit systemd du TD (`-datadir=/home/<user>/.bitcoin`) fonctionne sans modification. `nofail` permet à la VM de démarrer même si le disque est absent.

### 3. Configuration (`~/.bitcoin/bitcoin.conf`)

Identifiants RPC générés avec le script officiel :

```bash
cd ~/downloads
wget https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py
chmod +x rpcauth.py
./rpcauth.py tduser <mot-de-passe>
```

Le mot de passe a été généré aléatoirement (`openssl rand -hex 24`) et rangé dans `~/.bitcoin/rpc.pass` (chmod 600). `rpcauth` ne stocke que `sel$HMAC-SHA256(sel, mot de passe)` : bitcoind ne connaît jamais le mot de passe en clair.

Fichier final :

```ini
# Enable server mode
server=1
# Enable REST API (required by electrs to fetch blocks)
rest=1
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

C'est la configuration du TD, avec une seule ligne en plus : `rest=1`, exigée par electrs (voir partie 2). Remarque : `192.0.0.0/16` désigne les adresses `192.0.x.x`, qui sont publiques ; le TD voulait sans doute le réseau privé `192.168.0.0/16`.

### 4. Démarrage automatique (systemd)

`/etc/systemd/system/bitcoind.service` est l'unit du TD (`<YOURUSERNAME>` = `adm-mesifi`), avec **une ligne** ajoutée à `ExecStart` :

```ini
ExecStart=/usr/local/bin/bitcoind -daemon \
                            -pid=/run/bitcoind/bitcoind.pid \
                            -conf=/home/adm-mesifi/.bitcoin/bitcoin.conf \
                            -datadir=/home/adm-mesifi/.bitcoin \
                            -startupnotify="systemd-notify --ready"
```

Sans cette ligne, le service reste bloqué en `activating`. Avec `Type=notify`, systemd attend un message `READY=1`, que bitcoind lancé en `-daemon` n'envoie pas. Comme `TimeoutStartSec=infinity`, `sudo systemctl start bitcoind` ne rend jamais la main, et le boot n'atteint jamais `multi-user.target`. `-startupnotify` fait exécuter `systemd-notify --ready` à bitcoind une fois son initialisation terminée. C'est aussi ce que fait l'unit officielle `contrib/init/bitcoind.service` de Bitcoin Core.

```bash
sudo systemctl enable bitcoind
sudo systemctl start bitcoind     # rend la main en ~1 s
```

### 5. Intégration Tor

```bash
sudo apt install tor
sudo nano /etc/tor/torrc          # ajout ci-dessous
sudo systemctl restart tor
sudo usermod -a -G debian-tor adm-mesifi
sudo reboot
```

```
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1
```

bitcoind utilise le `ControlPort` pour demander à Tor de créer son service onion. Il doit pour cela lire le cookie de Tor, d'où l'ajout au groupe `debian-tor`. Ce groupe n'est pris en compte qu'après le reboot : avant, le log affichait `Authentication cookie ... could not be opened`.

Résultat sur le mainnet (`bitcoin-cli getnetworkinfo`) :

| Réseau | reachable | proxy |
|---|---|---|
| ipv4 | true | 127.0.0.1:9050 |
| ipv6 | true | 127.0.0.1:9050 |
| onion | true | 127.0.0.1:9050 |

- Adresse onion : `nm4tp7jcfiyu2bzydi243gsfjcklneu5mrl6tawd24uphil7jk2kvqad.onion:8333`
- 15 pairs : 7 onion, 5 « not publicly routable », 2 IPv4, 1 IPv6. Les 5 « not publicly routable » sont des connexions entrantes via Tor : avec `bind=127.0.0.1`, Tor les fait arriver depuis 127.0.0.1.
- Le nœud n'est joignable qu'en onion. Le conseil final du TD (ouvrir le port 8333 et vérifier sur bitnodes.io) est incompatible avec `bind=127.0.0.1`.

### 6. Synchronisation initiale (IBD)

Elle a duré du 14 octobre 8 h 21 au 16 octobre 18 h 41, soit **~58 h**.

Trois accélérations ont été appliquées pendant la synchro, puis annulées automatiquement à la fin. La configuration finale est celle montrée plus haut.

| Mesure temporaire | Effet |
|---|---|
| `proxy=` commenté | Téléchargement direct au lieu de passer par Tor (2,3 Mio/s via Tor contre 9 à 16 Mio/s en direct). |
| `dbcache=12000` | 12 Go de RAM pour le cache de l'UTXO set, au lieu de 450 Mo par défaut. |
| `chainstate` sur `sda` | Voir le diagnostic ci-dessous. |

Un service transitoire `systemd-run --unit=restore-after-ibd` vérifiait toutes les 5 minutes `initialblockdownload`. Dès qu'il est passé à `false`, il a remis `proxy=`, retiré `dbcache`, redémarré bitcoind et lancé le serveur Electrum.

**Diagnostic de lenteur.** Vers le bloc 866 000, la synchro est tombée à 20 blocs par minute, avec 0 Kio/s téléchargés. `iostat -dx` montrait :

| Disque | Lectures/s | Latence par lecture | Occupation |
|---|---|---|---|
| `sda` | 1 | 0,5 ms | 0 % |
| `sdb` | 115 | **13,6 ms** | **84 %** |

Pour valider chaque entrée de transaction, bitcoind cherche la pièce dépensée dans le `chainstate` (l'UTXO set, une base LevelDB). Chaque lecture absente du cache coûtait 13,6 ms sur `sdb`. Le `chainstate` (14 Go) a été déplacé sur `sda`, avec un lien symbolique à sa place : on est passé de **20 à 410 blocs par minute**. Les blocs, eux, sont écrits à la suite et rarement relus, donc ils restent sur le disque lent. Après la synchro, le `chainstate` a été remis sur `sdb` pour libérer `sda`.

### 7. Masse monétaire (`gettxoutsetinfo`)

```bash
bitcoin-cli -rpcclienttimeout=0 gettxoutsetinfo   # 146 s
```

```json
{
  "height": 973228,
  "bestblock": "000000000000000000009369dd1a33869d3f427c5d02e828e706cb96e3589eee",
  "txouts": 164511134,
  "transactions": 113608574,
  "hash_serialized_3": "891fbf62ebc651433dd9cbe04e52424bbd7197f7a1c90a727493645562d9809e",
  "disk_size": 11296634076,
  "total_amount": 20103610.49295720
}
```

Vérification de la masse monétaire. La récompense de bloc est divisée par deux tous les 210 000 blocs. On compte à partir du bloc 1, parce que les 50 BTC du bloc genesis ne sont pas dépensables.

| Blocs | Récompense | Total |
|---|---|---|
| 1 – 209 999 | 50 | 10 499 950 |
| 210 000 – 419 999 | 25 | 5 250 000 |
| 420 000 – 629 999 | 12,5 | 2 625 000 |
| 630 000 – 839 999 | 6,25 | 1 312 500 |
| 840 000 – 973 228 | 3,125 | 416 340,625 |
| **Maximum théorique** | | **20 103 790,625 BTC** |

Le set UTXO contient **20 103 610,49 BTC**. Les **180,13 BTC** d'écart sont des pièces qui ne sont plus dans le set UTXO :
- 100 BTC perdus par les deux coinbases dupliquées des blocs 91 842 et 91 880 (la cause de BIP30) ;
- des sorties `OP_RETURN`, brûlées par construction ;
- des récompenses que certains mineurs n'ont pas réclamées en entier.

On vérifie ainsi soi-même que la masse monétaire respecte le calendrier d'émission, sans faire confiance à personne.

Les autres champs :
- `txouts` : 164,5 millions de pièces non dépensées ;
- `transactions` : 113,6 millions de transactions qui ont encore au moins une sortie non dépensée ;
- `hash_serialized_3` : empreinte de tout le set UTXO, qui permet de comparer deux nœuds.

---

## Partie 2 – Serveur Electrum

### 1. Fulcrum (implémentation du TD) : impossible sur ce stockage

Fulcrum 2.1.2 a été installé selon le TD : hash vérifié et signature de Calin Culianu, certificat SSL, `fulcrum.conf`, service systemd, bannière. Deux points ne collaient pas :
- `fast-sync` a été supprimé en Fulcrum 2.x, et le service refuse de démarrer avec cette ligne. Je l'ai remplacé par `db_mem = 5000`.
- Le TD utilise le chemin `/data/fulcrum/fulcrum.conf`, qui n'existe pas.

Sur testnet4, tout a fonctionné, y compris une connexion SSL depuis une machine externe.

Sur le mainnet, Fulcrum s'est arrêté au bloc 884 000 :

```
Flush of all column families returned: IO error: No space left on device
The database is now likely in an inconsistent state. To recover, you will need to delete the datadir and do a full resynch.
```

Estimation de la taille finale de l'index : il grossit à peu près comme le nombre de transactions.

| Bloc | Transactions cumulées (`getchaintxstats`) |
|---|---|
| 884 000 (index à 168 Go) | 1 155 437 509 |
| 972 341 (pointe) | 1 464 364 244 |

On obtient 168 × 1,27 ≈ **213 Go**. Or `sda`, seul disque rapide, fait 197 Go au total, et `sdb` n'a plus qu'environ 60 Go libres une fois la chaîne en place. Fulcrum ne peut donc tenir nulle part.

### 2. electrs

Le TD cite trois implémentations : ElectrumX, electrs et Fulcrum. **electrs** ne stocke que des pointeurs compacts (« ce script apparaît dans tel bloc ») et relit les transactions dans bitcoind à la demande. Son index final fait **58 Go**, contre ~213 Go pour Fulcrum. En contrepartie, chaque requête sollicite davantage bitcoind.

electrs ne publie pas de binaires. Je l'ai compilé depuis le tag v0.12.0, en suivant `doc/install.md` (méthode Debian 13 avec la RocksDB du système) :

```bash
sudo apt install build-essential libclang-dev git cargo librocksdb-dev   # rustc 1.85.1, librocksdb 9.10
git clone --depth 1 --branch v0.12.0 https://github.com/romanz/electrs ~/electrs
cd ~/electrs
# Le tag est signé en SSH : clés de signature publiées sur le compte GitHub de l'auteur
curl -s https://api.github.com/users/romanz/ssh_signing_keys   # → ~/electrs-allowed-signers
git -c gpg.ssh.allowedSignersFile=$HOME/electrs-allowed-signers verify-tag v0.12.0
# Good "git" signature for me@romanzey.de with ED25519 key SHA256:GifMn7F2swVKyn6MewbQHrYCs4i/bPK7gnwxhuPz/YA
ROCKSDB_INCLUDE_DIR=/usr/include ROCKSDB_LIB_DIR=/usr/lib cargo build --locked --release   # 1 min 13
```

electrs v0.12 lit les blocs via l'**API REST** de bitcoind, d'où `rest=1` dans `bitcoin.conf`. Il n'a pas besoin de `txindex`, mais la ligne du TD est conservée.

`~/.electrs/config.toml` (chmod 600) :

```toml
network = "bitcoin"
db_dir = "/home/adm-mesifi/electrs_db"
daemon_rpc_addr = "127.0.0.1:8332"
auth = "tduser:<mot-de-passe>"
# Plain TCP on localhost only: nginx terminates SSL on 0.0.0.0:50002
electrum_rpc_addr = "127.0.0.1:50001"
log_filters = "INFO"
server_banner = '''
    ____      __
   / __/_  __/ /___________  ______ ___
  / /_/ / / / / ___/ ___/ / / / __ `__ \
 / __/ /_/ / / /__/ /  / /_/ / / / / / /
/_/  \__,_/_/\___/_/   \__,_/_/ /_/ /_/

server version: electrs 0.12.0
bitcoind version: 31.1.0'''
```

La bannière est celle du TD. electrs ne remplace pas `$SERVER_VERSION` ni `$DAEMON_VERSION`, donc les versions sont écrites en dur.

`/etc/systemd/system/electrs.service`, sur le modèle de l'unit Fulcrum du TD :

```ini
[Unit]
Description=Electrs
After=bitcoind.service

[Service]
ExecStart=/home/adm-mesifi/electrs/target/release/electrs --skip-default-conf-files --conf /home/adm-mesifi/.electrs/config.toml
User=adm-mesifi
LimitNOFILE=8192
TimeoutStopSec=30min
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 3. SSL avec nginx

electrs ne parle qu'en TCP clair. La doc d'electrs (`doc/config.md`, « SSL connection ») recommande de terminer le TLS avec nginx. J'utilise le certificat auto-signé généré selon le TD (`openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 ...`) :

```bash
sudo apt install nginx libnginx-mod-stream
sudo rm /etc/nginx/sites-enabled/default      # ferme le port 80, inutile ici
```

Ajouté à la fin de `/etc/nginx/nginx.conf` :

```nginx
stream {
        upstream electrs {
                server 127.0.0.1:50001;
        }

        server {
                listen 50002 ssl;
                proxy_pass electrs;

                ssl_certificate /home/adm-mesifi/fulcrum/cert.pem;
                ssl_certificate_key /home/adm-mesifi/fulcrum/key.pem;
                ssl_session_cache shared:SSL:1m;
                ssl_session_timeout 4h;
                ssl_protocols TLSv1.2 TLSv1.3;
                ssl_prefer_server_ciphers on;
        }
}
```

```
Wallet ──SSL:50002──▶ nginx ──TCP 127.0.0.1:50001──▶ electrs ──RPC + REST 127.0.0.1:8332──▶ bitcoind
```

### 4. Indexation

Elle a duré du 20 octobre 16 h 42 au 21 octobre 6 h 39, soit **~14 h**. Le débit était de 10 à 23 Mo/s, limité par la lecture des blocs sur `sdb`. L'index final fait 58 Go sur `sda`. electrs répond dès son démarrage, mais ses réponses ne sont complètes qu'une fois l'indexation terminée.

### 5. Tests depuis une machine externe (protocole Electrum en JSON-RPC sur SSL)

```bash
( printf '%s\n' \
  '{"jsonrpc":"2.0","id":0,"method":"server.version","params":["test","1.4"]}' \
  '{"jsonrpc":"2.0","id":1,"method":"server.banner","params":[]}' \
  '{"jsonrpc":"2.0","id":2,"method":"blockchain.headers.subscribe","params":[]}' \
  '{"jsonrpc":"2.0","id":3,"method":"blockchain.scripthash.get_history","params":["<scripthash>"]}' \
  '{"jsonrpc":"2.0","id":4,"method":"blockchain.scripthash.get_balance","params":["<scripthash>"]}' \
  '{"jsonrpc":"2.0","id":5,"method":"blockchain.transaction.get","params":["<txid>"]}'; sleep 15 ) \
| openssl s_client -quiet -no_ign_eof -connect vps-2aa1bf77.vps.ovh.net:50002
```

Le `scripthash` est le SHA-256 du script de sortie, octets inversés. Pour le test, j'ai pris la première sortie de la 11e transaction du dernier bloc : txid `9316ec71…2689`, scripthash `7aa23825…85f1`.

| Requête | Réponse |
|---|---|
| Handshake TLS | TLSv1.3, certificat `O=Internet Widgits Pty Ltd` |
| `server.version` | `["electrs/0.12.0", "1.4"]` |
| `server.banner` | la bannière du TD |
| `blockchain.headers.subscribe` | `height: 973167`, identique à bitcoind |
| `blockchain.scripthash.get_history` | liste des transactions de l'adresse, avec leur hauteur |
| `blockchain.scripthash.get_balance` | `{"confirmed": 1076002, "unconfirmed": 0}` |
| `blockchain.transaction.get` | transaction brute en hexadécimal |

Piège rencontré : un premier test de `get_balance` sur l'adresse du bloc genesis (`1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`) a bloqué electrs. Cette adresse a reçu des dizaines de milliers de transactions, electrs traite les requêtes une par une, et chacune de ces transactions devait être relue sur le disque lent. Il a fallu redémarrer electrs.

### 6. Connexion d'un wallet

- **Electrum** : `electrum --oneserver --server vps-2aa1bf77.vps.ovh.net:50002:s`
- **Sparrow** : Preferences → Server → Private Electrum, hôte `vps-2aa1bf77.vps.ovh.net`, port 50002, SSL activé.

Le certificat étant auto-signé, il faut l'accepter à la première connexion.

---

## Écarts par rapport au TD

| Point | TD | Réalisé | Raison |
|---|---|---|---|
| Stockage | un disque d'au moins 1 To | `sdb` (1 To) pour la chaîne via `~/.bitcoin → /data/bitcoin`, `sda` pour l'index Electrum | La VM a deux disques |
| Unit bitcoind | `-daemon` + `Type=notify` | + `-startupnotify="systemd-notify --ready"` | Sinon le service reste bloqué en `activating` |
| `bitcoin.conf` | — | + `rest=1` | Exigé par electrs |
| Serveur Electrum | Fulcrum | electrs 0.12.0 | Index Fulcrum ~213 Go, plus grand que le disque rapide (197 Go) |
| SSL | natif dans Fulcrum (`ssl = 0.0.0.0:50002`) | nginx `stream` sur 50002 → electrs 50001 | electrs n'a pas de TLS intégré |
| Bannière | fichier `/data/fulcrum/banner.txt`, variables remplacées | option `server_banner`, versions écrites en dur | Fonctionnement d'electrs |

## État final (26 octobre 2026)

| Vérification | Résultat |
|---|---|
| `bitcoin-cli getblockchaininfo` | `chain: main`, `blocks` = `headers` = 973 166, `verificationprogress: 1`, `initialblockdownload: false` |
| `bitcoin-cli getindexinfo` | `txindex` synchronisé |
| Services | `bitcoind`, `electrs`, `nginx`, `tor@default` actifs et activés au boot ; `fulcrum` désactivé |
| Ports publics | 22 (SSH), 8332 (RPC), 28332-28334 (ZMQ), 50002 (SSL Electrum) |
| Ports locaux | 8333 (P2P), 50001 (electrs), 9050/9051 (Tor) |
| `sda` (197 Go) | 66 Go utilisés : index electrs 58 Go, système, restes testnet4 3,1 Go |
| `sdb` (984 Go) | 926 Go utilisés : blocs 827 Go, `txindex` 71 Go, `chainstate` 14 Go, restes testnet4 15 Go |

Les restes testnet4 (`/data/bitcoin/testnet4`, `~/fulcrum_db_testnet4`) peuvent être supprimés pour récupérer 18 Go. `sdb` est plein à 95 % : la chaîne grossit d'environ 0,3 Go par jour, ce qui laisse quelques mois de marge.

## Commandes utiles

```bash
bitcoin-cli getblockchaininfo                      # état de la synchronisation
bitcoin-cli getconnectioncount                     # nombre de pairs
bitcoin-cli getnetworkinfo                         # réseaux joignables, adresse onion
bitcoin-cli -rpcclienttimeout=0 gettxoutsetinfo    # masse monétaire (plusieurs minutes)
journalctl -fu electrs                             # progression d'electrs
iostat -dx sda sdb 10 2                            # latence et occupation des disques
lsblk                                              # tous les disques, montés ou non (≠ df)
```
