# TP3 — Application multi-services avec Docker Compose

**Auteur :** Kossonou Aristide
**Cours :** Introduction au Cloud Computing — Séance 4 (Licence 3)
**Sujet :** Applications multi-services et stockage objet (API + PostgreSQL + MinIO)

## 1. Objectif

Faire fonctionner ensemble trois services dans une machine virtuelle grâce à Docker Compose :

- **api** : une API web en Python (Flask), exposée sur le port 5000 ;
- **db** : une base de données PostgreSQL 17 ;
- **minio** : un stockage de fichiers compatible Amazon S3, avec sa console web sur le port 9001.

Le TP suit quatre étapes : préparer la VM, lancer l'application, vérifier la persistance des données, puis **connecter** l'API à la base et au stockage et **sécuriser** les mots de passe (secrets hors du fichier Compose).

## 2. Environnement

| Élément | Valeur |
|---|---|
| Machine hôte | Windows (PowerShell) |
| Virtualisation | VirtualBox, VM `Ubuntu-Serveur-L3` (mode headless) |
| Mémoire de la VM | 3 Go (3072 Mo) |
| Connexion à la VM | `ssh -p 2222 poutine@127.0.0.1` |
| Docker Compose | version 2.40.3 |
| Images utilisées | `postgres:17`, `cgr.dev/chainguard/minio:latest`, `python:3.12-slim` (API) |

Redirections de port VirtualBox (NAT) :

| Nom | Port de l'hôte | Port de la VM | Usage |
|---|---|---|---|
| api | 5000 | 5000 | API |
| minio | 9001 | 9001 | Console MinIO |
| ssh | 2222 | 22 | Connexion à distance |

## 3. Partie 0 — Préparer la VM

La VM reçoit 3 Go de mémoire parce que trois services tournent en même temps, puis elle est démarrée sans fenêtre et on s'y connecte en SSH :

```powershell
VBoxManage modifyvm Ubuntu-Serveur-L3 --memory 3072
VBoxManage startvm Ubuntu-Serveur-L3 --type headless
ssh -p 2222 poutine@127.0.0.1
```

Le dossier du projet `~/tp3` provient de l'archive `TP3_fichiers.zip` fournie par le professeur. Il contient le dossier `api` (`Dockerfile`, `app.py`, `requirements.txt`, `.dockerignore`) et le fichier `docker-compose.yml` :

```bash
python3 -m zipfile -e TP3_fichiers.zip .
cd ~/tp3
```

Les deux images sont téléchargées à l'avance :

```bash
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

## 4. Partie 1 — Décrire et lancer l'application

Le fichier `docker-compose.yml` décrit les trois services. La variable `BINOME` de l'API contient mon nom. Le fichier est validé, puis les services sont construits et démarrés :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

Résultats :

- les trois services sont **Up**, et la base est **healthy** ;
- MinIO annonce son API (port 9000) et sa console web (port 9001) ;
- l'API répond :

```json
{"binome":"Kossonou-Aristide","message":"API fil rouge","version":"2.0"}
```

### Réseau et résolution de noms

Compose crée un réseau privé `tp3_default` où chaque service a sa propre adresse :

```bash
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
```

```
tp3-db-1 172.18.0.2/16
tp3-minio-1 172.18.0.3/16
tp3-api-1 172.18.0.4/16
```

L'API retrouve la base et MinIO **par leur nom** :

```bash
docker compose exec -T api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
```

```
172.18.0.2 172.18.0.3
```

Le port 5432 de la base n'est pas publié hors du réseau Docker : la base reste protégée.

```bash
nc -zv localhost 5432
```

```
nc: connect to localhost (127.0.0.1) port 5432 (tcp) failed: Connection refused
```

La base répond bien à l'intérieur du réseau :

```bash
docker compose exec -T db psql -U app -d app -c "SELECT version();"
```

```
PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu ...
```

La console MinIO s'ouvre dans le navigateur de Windows à l'adresse `http://127.0.0.1:9001`, grâce à la redirection du port 9001.

## 5. Partie 2 — Vérifier la persistance

### Créer une donnée

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

```
     msg
-------------
 bonjour TP3
(1 row)
```

### `docker compose down` : les volumes sont conservés

```bash
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

- `down` supprime les trois conteneurs et le réseau ;
- `ps -a` ne liste plus aucun conteneur ;
- les volumes `tp3_db-data` et `tp3_minio-data` existent toujours ;
- après `up -d`, la table contient toujours `bonjour TP3` : **la donnée a survécu**.

### Où Docker range le volume

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
docker system df -v | grep tp3
```

- emplacement : `/var/lib/docker/volumes/tp3_db-data/_data` ;
- taille : `tp3_db-data` ≈ 48,16 Mo, `tp3_minio-data` ≈ 23,25 ko.

Les données sont stockées sur le disque de la VM, indépendamment du cycle de vie des conteneurs.

### `docker compose down -v` : les volumes sont supprimés

```bash
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

Avec l'option `-v`, les volumes sont supprimés aussi : la base repart vide et la table `test` n'existe plus (`relation "test" does not exist`). Cela prouve que la persistance des données vient bien des volumes.

## 6. Partie 3 — Brancher l'API sur la base et le stockage

### Nouvelle version de l'API

Les dépendances (`api/requirements.txt`) et le code (`api/app.py`) sont remplacés. L'API utilise désormais Flask, `psycopg` pour PostgreSQL et `boto3` pour parler à MinIO comme à un service S3 :

```
flask>=3,<4
psycopg[binary]>=3.2,<4
boto3>=1.34,<2
```

La configuration vient des variables d'environnement définies dans `docker-compose.yml` (`DATABASE_URL`, `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET`). Au démarrage, la fonction `initialiser()` attend que la base et le stockage répondent, puis crée la table `fichiers` et le bucket `fichiers` s'ils n'existent pas.

| Route | Rôle |
|---|---|
| `GET /` | Message d'accueil, version et nom (variable `BINOME`) |
| `GET /sante` | Vérifie la base (`SELECT 1`) et le bucket : `{"base":"ok","stockage":"ok"}` |
| `POST /fichiers` | Dépose un fichier : il est stocké dans MinIO et son nom, sa clé et sa taille sont enregistrés dans PostgreSQL |
| `GET /fichiers` | Liste les fichiers enregistrés en base |
| `GET /fichiers/<id>` | Télécharge le fichier depuis le bucket |

Le Dockerfile du TP 2 reste valable : seule l'API est reconstruite.

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

La route `/sante` répond `{"base":"ok","stockage":"ok"}` : l'API voit bien les deux services.

### Déposer, lister et télécharger des fichiers

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

- chaque dépôt renvoie un JSON avec l'`id`, le `nom`, la `cle` (identifiant unique dans le bucket) et la `taille` ;
- `GET /fichiers` liste les deux fichiers enregistrés ;
- `GET /fichiers/1` renvoie le contenu de `releve.txt` ;
- la dernière commande est une **erreur volontaire** (le champ s'appelle `autre` au lieu de `fichier`) : l'API répond par un message d'erreur, code 400.

### Vérifier les deux côtés

- **MinIO** : les objets apparaissent dans le bucket `fichiers` de la console web (`http://127.0.0.1:9001`) ;
- **PostgreSQL** : les lignes correspondantes sont dans la table `fichiers` :

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

### Déposer une image depuis Windows

Depuis PowerShell sur l'hôte :

```powershell
curl.exe -F "fichier=@C:\Users\$env:USERNAME\Pictures\photo.jpg" http://127.0.0.1:5000/fichiers
```

En ouvrant `http://127.0.0.1:5000/fichiers/3` dans le navigateur, l'image s'affiche : elle est servie par l'API à partir du bucket MinIO.

## 7. Partie 4 — Sortir les secrets et nettoyer

Les mots de passe écrits dans `docker-compose.yml` finiraient sur GitHub avec le reste du dépôt. On les déplace dans un fichier `.env`, lu automatiquement par Compose et **jamais versionné** :

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=<mot de passe de la base>
MINIO_ROOT_PASSWORD=<mot de passe de MinIO>
EOF
chmod 600 .env
echo ".env" >> .gitignore
```

- `chmod 600` limite la lecture du fichier à son propriétaire ;
- `.gitignore` empêche Git d'envoyer `.env` sur GitHub.

Dans `docker-compose.yml`, chaque mot de passe est remplacé par une référence : `${POSTGRES_PASSWORD}` (deux endroits) et `${MINIO_ROOT_PASSWORD}` (deux endroits). Les valeurs gardées dans `.env` sont les **mêmes qu'avant** : PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la première création du volume, donc changer la valeur ensuite ne modifierait pas le mot de passe réel de la base.

Vérification et relance :

```bash
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
```

- le `grep` sur le fichier ne montre plus que des références `${...}`, aucun mot de passe en clair ;
- `docker compose config` montre les valeurs une fois substituées par Compose ;
- l'API répond toujours `{"base":"ok","stockage":"ok"}` : l'application fonctionne avec les secrets externalisés.

Enfin, l'application est arrêtée en **gardant les volumes**, pour la séance suivante :

```bash
docker compose down
docker volume ls | grep tp3
```

## 8. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| `permission denied` sur le socket Docker | L'utilisateur n'était pas dans le groupe `docker` | `sudo usermod -aG docker poutine`, puis déconnexion et reconnexion |
| `The machine is not mutable (state is Saved)` | La VM était en état « sauvegardé » | `VBoxManage discardstate Ubuntu-Serveur-L3` |
| `docker: unknown command: docker compose` | Le module Compose n'était pas installé | `sudo apt install -y docker-compose-v2` |
| `failed to resolve reference ... timeout` | La résolution de noms (DNS) de la VM ne répondait pas | `sudo resolvectl dns enp0s3 8.8.8.8 1.1.1.1` |
| `connection reset by peer` pendant un `docker pull` | Connexion internet instable | Relancer la même commande : Docker reprend les couches déjà reçues |
| Le dossier `~/api` du TP 2 n'existait plus | Fichiers absents de la VM | Utilisation de l'archive `TP3_fichiers.zip` fournie par le professeur |
| Session SSH figée après une longue pause | Connexion coupée pendant la veille du PC | Fermer la fenêtre, rouvrir PowerShell et se reconnecter en SSH |

## 9. Conclusion

Docker Compose permet de décrire et de lancer une application de plusieurs services avec une seule commande. Les services communiquent par leur nom sur un réseau privé, les volumes conservent les données même quand les conteneurs sont supprimés, et le fichier `.env` garde les mots de passe hors du dépôt Git.
