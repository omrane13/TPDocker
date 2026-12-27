# Compte-rendu — TP Docker : Conserver les données et connecter les conteneurs

**Matière :** Virtualisation et introduction au Cloud — Licence 3  
**Dossier de travail :** `d:\LIM3\CLOUD\TPDocker`

---

## Partie 1 — Conserver le compteur de l'application dans un volume

### Valeurs « À noter »
- **Numéro de visite affiché (après recréation de `web`) :** `3` (`Conteneur 4e8d7c7c0959 (version 2.0) : visite n° 3`)
- **Ligne affichée par `web2` :** `Conteneur 1fd3d7c57931 (version 2.0) : visite n° 4`
- **Valeur affichée par `alpine` (`cat /data/compteur.txt`) :** `4`

### Réponses aux questions
- **Question 1.** *Le conteneur a été supprimé, pourtant le compteur continue à 3. Où le fichier `compteur.txt` est-il enregistré ? Pourquoi n'a-t-il pas été supprimé avec le conteneur ?*  
  Le fichier `compteur.txt` est enregistré dans le volume Docker nommé `compteur` (monté sur `/data` via `-v compteur:/data`), qui est un espace de stockage géré par Docker en dehors du conteneur. Contrairement à la couche en écriture du conteneur, un volume est indépendant du cycle de vie des conteneurs et n'est donc pas supprimé lorsque le conteneur est effacé.

- **Question 2.** *Le nom de conteneur affiché par `web2` est-il le même que celui de `web` ? Le numéro de visite continue-t-il ? Expliquez.*  
  Non, le nom (identifiant/hostname) affiché par `web2` (`1fd3d7c57931`) est différent de celui de `web` (`4e8d7c7c0959`), car il s'agit de deux conteneurs distincts. En revanche, le numéro de visite continue bien (à `4`) parce que les deux conteneurs sont branchés sur le **même volume** `compteur` et lisent/écrivent donc le même fichier `/data/compteur.txt`.

- **Question 3.** *Complétez :*  
  « Supprimer un conteneur ne supprime pas **son volume (ni les données qu'il contient)**. Pour effacer définitivement le compteur, il faudrait taper la commande **`docker volume rm compteur`**. »

---

## Partie 2 — Utiliser un dossier de votre poste : le bind mount

### Valeur « À noter »
- **Texte affiché (après modification de `site/index.html`) :** `Version 2 de mon site` (`<h1>Version 2 de mon site</h1>`)

### Réponses aux questions
- **Question 4.** *Vous n'avez ni reconstruit d'image ni relancé le conteneur. Pourquoi la modification apparaît-elle quand même ?*  
  Avec un *bind mount* (`-v "${PWD}/site:/usr/share/nginx/html"`), le dossier `site` du poste hôte n'est pas copié dans l'image : il est monté directement dans le dossier `/usr/share/nginx/html` du conteneur. Nginx lit donc en temps réel les fichiers présents sur le poste, et toute modification enregistrée côté hôte est immédiatement visible.

- **Question 5.** *Complétez :*  
  « Avec `:ro`, le conteneur peut **lire** les fichiers du dossier, mais il ne peut pas **les modifier / y écrire**. C'est utile pour un serveur web, qui a seulement besoin de **lire (servir)** ses pages. »

*(Vérification effectuée : `docker exec site touch /usr/share/nginx/html/test.html` a bien renvoyé `touch: /usr/share/nginx/html/test.html: Read-only file system`.)*

---

## Partie 3 — Faire communiquer deux conteneurs

### Valeur « À noter »
- **Adresse IP de `a1` :** `172.17.0.2`

### Réponses aux questions
- **Question 6.** *Sur le réseau par défaut, `a1` répond-il quand on l'appelle par son nom ? Et par son adresse IP ?*  
  Sur le réseau par défaut, `a1` **ne répond pas** par son nom (`ping: bad address 'a1'`), mais il **répond** par son adresse IP `172.17.0.2` (`2 packets transmitted, 2 packets received, 0% packet loss`).

- **Question 7.** *Pourquoi `a2` répond-il à son nom sur le réseau `tpnet` ? Pourquoi est-il préférable qu'une application utilise un nom plutôt qu'une adresse IP ?*  
  Sur un réseau créé avec `docker network create` (`tpnet`), Docker fournit un service DNS interne qui traduit automatiquement le nom d'un conteneur en son adresse IP. Il est préférable d'utiliser un nom plutôt qu'une adresse IP car l'adresse IP d'un conteneur est dynamique et peut changer lorsqu'il est supprimé puis recréé, alors que son nom reste constant.

---

## Partie 4 — Relier l'application à une base de données

### Valeur « À noter »
- **Numéro de visite affiché (après suppression et recréation de `redis`) :** `3` (`Conteneur 7a5105e6c3fb (version 3.0) : visite n° 3`)

### Réponses aux questions
- **Question 8.** *Comment l'application trouve-t-elle le conteneur Redis ? Citez l'option de `docker run` qui lui donne le nom, et le service de Docker qui traduit ce nom en adresse IP.*  
  L'application lit la variable d'environnement `REDIS_HOST`, passée via l'option `-e REDIS_HOST=redis` lors du `docker run` du conteneur `web`. C'est le **DNS interne de Docker** sur le réseau `backnet` qui traduit le nom `redis` (donné au conteneur par `--name redis`) en son adresse IP.

- **Question 9.** *Pourquoi le compteur affiche-t-il 3 alors que le conteneur Redis a été supprimé ?*  
  Parce que les données de Redis sont stockées dans `/data` qui est monté sur le volume `redis-data` (`-v redis-data:/data`), et que Redis est lancé avec `--appendonly yes` (persistance sur disque). La suppression du conteneur `redis` ne supprime pas le volume `redis-data` ; le nouveau conteneur retrouve donc l'état du compteur (`2` -> `3`).

- **Question 10.** *Nous n'avons pas mis d'option `-p` pour Redis. Qui a besoin de parler à Redis : votre poste, ou seulement le conteneur `web` ? Pourquoi est-ce plus sûr de ne pas publier le port de la base de données ?*  
  Seul le conteneur `web` a besoin de communiquer avec Redis (via le réseau interne `backnet`) ; le poste hôte n'en a pas besoin. Ne pas publier le port (`-p`) de la base de données évite d'exposer directement Redis sur le poste (et potentiellement sur le réseau extérieur), réduisant ainsi la surface d'attaque.

---

## Pour aller plus loin (facultatif)

- **Tests exécutés :**
  - `docker run --rm --network frontnet alpine:3.20 wget -qO- http://web:5000` -> `Conteneur 7a5105e6c3fb (version 3.0) : visite n° 4`
  - `docker run --rm --network frontnet alpine:3.20 ping -c 2 redis` -> `ping: bad address 'redis'`
- **Question bonus.** *Pourquoi un conteneur de `frontnet` peut-il joindre `web` mais pas `redis` ? Quel est l'intérêt de cette organisation ?*  
  Le conteneur `web` est branché sur les deux réseaux (`frontnet` et `backnet`), il est donc joignable depuis `frontnet`. En revanche, `redis` n'est branché que sur `backnet` : il est invisible et injoignable depuis `frontnet`. Cette segmentation réseau isole la base de données des clients externes (principe de défense en profondeur / cloisonnement réseau) : seul le serveur applicatif `web` peut accéder à `redis`.

---

## Fichiers finaux du dossier `compteur`

- [app.py](file:///d:/LIM3/CLOUD/TPDocker/compteur/app.py)
- [requirements.txt](file:///d:/LIM3/CLOUD/TPDocker/compteur/requirements.txt)
- [Dockerfile](file:///d:/LIM3/CLOUD/TPDocker/compteur/Dockerfile)
