# Ateliers Docker — Virtualisation et introduction au Cloud (L3)

Ce dépôt regroupe les livrables techniques des deux ateliers Docker :
1. **Atelier 1** : Construire et publier ses propres images (`app/`, `Ping/`, `couches/`).
2. **Atelier 2** : Conserver les données et connecter les conteneurs (`compteur/`, `site/`).
3. **Bonus** : Déploiement orchestré de `monapp` avec **Docker Swarm** (`stack.yml`).

---

## Structure du dépôt

```text
TPDocker/
├── app/                     # Atelier 1 : application Flask (monapp 1.0 / 1.1) + .dockerignore
├── Ping/                    # Atelier 1 : image utilitaire Alpine (ENTRYPOINT + CMD)
├── couches/                 # Atelier 1 : optimisation des couches (Dockerfile.un / Dockerfile.trois)
├── compteur/                # Atelier 2 : application Flask v3.0 reliée à Redis
├── site/                    # Atelier 2 : page statique servie via bind mount Nginx
├── captures/                # Captures d'écran des résultats (Atelier 1)
├── stack.yml                # Bonus : fichier de déploiement Docker Swarm
├── Rendu_TP_Docker.docx     # Compte-rendu Atelier 1
├── Rendu_TP_Docker_Partie2.md # Compte-rendu complet Atelier 2 (questions 1 à 10 + bonus)
└── README.md
```

---

## Atelier 1 — Construire et publier ses propres images

### Lien Docker Hub
- **Dépôt Docker Hub :** https://hub.docker.com/r/omrano13/monapp
- **Images publiées :**
  - `omrano13/monapp:1.1` (Atelier 1 — digest `sha256:56e259485439ad498cbad0799d023a736dbe23a6a953d927c280a4122803a389`)
  - `omrano13/monapp:3.0` (Atelier 2 — digest `sha256:191eed22babbd39f932747419704bcdfecde200d1d3396c56a55bb9c46fc3755`)

### 1. Application Flask (`app/`)
Contient `app.py`, `requirements.txt`, `Dockerfile` et `.dockerignore` (excluant `.git`, `__pycache__`, `*.pyc`, `.env`).

```powershell
cd app
docker build -t monapp:1.1 .
docker run -d --name monapp -p 8080:5000 monapp:1.1
curl.exe http://localhost:8080
docker rm -f monapp
```

![Partie 1 - Dockerfile](captures/partie1_dockerfile.png)
![Partie 2 - EXPOSE](captures/partie2_expose.png)
![Partie 5 - Run efficace](captures/partie5_run_efficace.png)
![Partie 6 - Cache](captures/partie6_cache.png)

### 2. Image Ping (`Ping/`)
Démontre la combinaison `ENTRYPOINT ["ping", "-c", "3"]` et `CMD ["127.0.0.1"]` :

```powershell
cd Ping
docker build -t monping .
docker run --rm monping
docker run --rm monping 8.8.8.8
```

![Partie 3 - CMD et ENTRYPOINT](captures/partie3_cmd_entrypoint.png)

### 3. Optimisation des couches (`couches/`)
Comparaison entre un `RUN` unique chaîné (`Dockerfile.un`, image `130 MB`) et trois `RUN` séparés (`Dockerfile.trois`, image `165 MB`) :

```powershell
cd couches
docker build -f Dockerfile.un -t couches:un .
docker build -f Dockerfile.trois -t couches:trois .
docker images couches
```

![Partie 4 - Couches et CoW](captures/partie4_couches_cow.png)

### 4. Publication sur un registry (`registry:2` / Docker Hub)

```powershell
docker run -d --name registry -p 5001:5000 registry:2
docker tag monapp:1.1 localhost:5001/monapp:1.1
docker push localhost:5001/monapp:1.1
```

![Partie 7 - Registry](captures/partie7_registry.png)

---

## Atelier 2 — Stockage et réseaux

Les réponses détaillées aux 10 questions et aux valeurs « À noter » sont disponibles dans [Rendu_TP_Docker_Partie2.md](Rendu_TP_Docker_Partie2.md).

### 1. Conserver le compteur dans un volume (`monapp:2.0`)
Le fichier `/data/compteur.txt` est persisté dans le volume `compteur`, ce qui conserve le nombre de visites même après suppression et recréation du conteneur :

```powershell
docker volume create compteur
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080   # visite n° 1
curl.exe http://localhost:8080   # visite n° 2
docker rm -f web
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080   # visite n° 3
docker run --rm -v compteur:/data alpine:3.20 cat /data/compteur.txt
docker rm -f web
```

### 2. Bind mount avec Nginx (`site/`)
Montage d'un dossier local dans `/usr/share/nginx/html` (puis en lecture seule avec `:ro`) :

```powershell
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:alpine
curl.exe http://localhost:8082
# Test lecture seule : renvoie "Read-only file system"
docker exec site touch /usr/share/nginx/html/test.html
docker rm -f site
```

### 3. Communication entre conteneurs par réseau (`tpnet`)
Sur un réseau créé avec `docker network create`, le DNS interne de Docker permet aux conteneurs de se joindre par leur nom :

```powershell
docker network create tpnet
docker run -d --name a2 --network tpnet alpine:3.20 sleep 3600
docker run --rm --network tpnet alpine:3.20 ping -c 2 a2
docker rm -f a2
docker network rm tpnet
```

### 4. Application reliée à Redis (`compteur/` — `monapp:3.0`)
Le compteur est stocké dans Redis (`redis:7-alpine` avec `--appendonly yes`) sur le volume `redis-data`, et les deux conteneurs communiquent via le réseau `backnet` :

```powershell
cd compteur
docker build -t monapp:3.0 .
docker network create backnet
docker volume create redis-data

docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
docker run -d --name web --network backnet -p 8080:5000 -e REDIS_HOST=redis monapp:3.0

curl.exe http://localhost:8080   # visite n° 1
curl.exe http://localhost:8080   # visite n° 2

# Suppression et recréation de Redis : le compteur continue à 3
docker rm -f redis
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
curl.exe http://localhost:8080   # visite n° 3
```

**Isolation réseau (Bonus Atelier 2) :**
```powershell
docker network create frontnet
docker network connect frontnet web
docker run --rm --network frontnet alpine:3.20 wget -qO- http://web:5000   # OK (visite n° 4)
docker run --rm --network frontnet alpine:3.20 ping -c 2 redis            # Échoue (redis isolé sur backnet)
```

---

## Bonus — Déploiement avec Docker Swarm (`stack.yml`)

### Choix d'architecture
Pour déployer `monapp` avec **Docker Swarm**, j'ai choisi une stack définie dans `stack.yml` composée de deux services :
- **`web` (`monapp:3.0`, 2 réplicas)** : l'application Flask est répliquée sur 2 conteneurs afin d'assurer la haute disponibilité et de démontrer la répartition de charge automatique (*routing mesh* / load balancing interne de Swarm sur le port `8080`).
- **`redis` (`redis:7-alpine`, 1 réplica)** : une instance unique centralise le compteur `visites` pour éviter toute désynchronisation entre les réplicas `web`. Les données sont persistées via `--appendonly yes` dans le volume `redis-data`, et le port `6379` n'est pas exposé à l'extérieur pour des raisons de sécurité.
- **Réseau `backnet` (`driver: overlay`)** : permet la communication inter-services chiffrée et la résolution DNS automatique (`REDIS_HOST=redis`) entre les réplicas `web` et `redis`.
- **Politique de redémarrage (`on-failure`)** : garantit la relance automatique d'un conteneur en cas d'arrêt inattendu.

### Commandes de déploiement et résultat observé

```powershell
docker swarm init
docker stack deploy -c stack.yml monapp
docker stack services monapp
```

```text
ID             NAME           MODE         REPLICAS   IMAGE            PORTS
t2psgxs1xoha   monapp_redis   replicated   1/1        redis:7-alpine
o5e881gb4m43   monapp_web     replicated   2/2        monapp:3.0       *:8080->5000/tcp
```

Test de répartition de charge entre les 2 réplicas avec compteur partagé dans Redis :
```powershell
curl.exe http://localhost:8080   # Conteneur 9872a92caacc (version 3.0) : visite n° 1
curl.exe http://localhost:8080   # Conteneur 987b6b26a642 (version 3.0) : visite n° 2
curl.exe http://localhost:8080   # Conteneur 9872a92caacc (version 3.0) : visite n° 3
```

Nettoyage de la stack Swarm :
```powershell
docker stack rm monapp
docker swarm leave --force
```
