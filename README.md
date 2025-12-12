# foad-admin-linux

Ce dépôt contient les livrables de la FOAD du jour, composée de 2 projets :

1) **Projet Docker** (Play with Docker Classroom) : création d’une image Docker avec un `index.html` personnalisé et **push** sur Docker Hub.  
2) **Projet Serveur** (Debian) : installation + sécurisation d’un serveur, puis déploiement de l’application via Docker en récupérant l’image du projet 1.

---

## Structure du dépôt

```
foad-admin-linux/
├── README.md
├── sshd_config
└── media/
    ├── fal-00.png (ou .jpg)
    ├── fal-01.png (ou .jpg)
    ├── fal-02.png (ou .jpg)
    ├── fal-03.png (ou .jpg)
    └── fal-04.png (ou .jpg)
```

---

## Projet 1 — Docker (Play with Docker)

### Objectif
Créer une image Docker (base **nginx:alpine**) contenant un fichier `index.html` personnalisé, puis pousser l’image sur Docker Hub.

### Étapes réalisées

#### 1) Vérification de l’environnement (Alpine)
```bash
cat /etc/os-release
```

#### 2) Installer un éditeur (nano)
```bash
apk update
apk add nano
```

#### 3) Créer le contenu web
```bash
mkdir -p foad-web
cd foad-web
nano index.html
```

Exemple de contenu (personnalisable) :
```html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>FOAD - Docker</title>
</head>
<body>
  <h1>FOAD Admin Linux</h1>
  <p>Application servie depuis un conteneur Docker.</p>
</body>
</html>
```

#### 4) Dockerfile
```bash
nano Dockerfile
```

```dockerfile
FROM nginx:alpine
COPY ../Downloads/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

#### 5) Build de l’image
Docker ID utilisé : **chtuloulou**

```bash
docker build -t chtuloulou/foad-web:1.0 .
```

#### 6) Test local (run + curl)
```bash
docker run -d --name foad-web -p 8080:80 chtuloulou/foad-web:1.0
docker ps
curl -s http://localhost:8080 | head
```

#### 7) Push sur Docker Hub
```bash
docker login
docker push chtuloulou/foad-web:1.0
```

📸 Capture associée : **media/fal-00.(png|jpg)**

---

## Projet 2 — Serveur Debian

### Spécifications demandées
- OS : **Debian 12 ou 13**
- CPU : **2**
- RAM : **2 Go**
- Disque : **20 Go**
- Utilisateur : **foad** avec droits **sudo**
- `sudo` sans mot de passe pour l’utilisateur `foad`
- Applications : **ufw**, **docker**

### Installation (VirtualBox)
- Création de la VM avec les ressources demandées.
- Installation Debian en mode serveur (sans environnement graphique).
- Activation du réseau (NAT pour Internet + éventuellement Host-Only pour SSH selon besoin).

📸 Capture associée : **media/fal-01.(png|jpg)**

### Vérification système
```bash
hostnamectl
```
📸 Capture associée : **media/fal-02.(png|jpg)**

---

## Configuration utilisateur `foad` + sudo NOPASSWD

### Création de l’utilisateur et ajout au groupe sudo
```bash
sudo adduser foad
sudo usermod -aG sudo foad
```

### Sudo sans mot de passe
```bash
sudo visudo -f /etc/sudoers.d/foad
```

Contenu :
```text
foad ALL=(ALL) NOPASSWD:ALL
```

Validation :
```bash
sudo visudo -c
```

---

## Installation des paquets (ufw, docker, ssh)

```bash
sudo apt update
sudo apt -y full-upgrade
sudo apt install -y ufw docker.io openssh-server
sudo systemctl enable --now docker
sudo systemctl enable --now ssh
sudo usermod -aG docker foad
```

Test Docker :
```bash
docker run --rm hello-world
```

📸 Capture associée : **media/fal-04.(png|jpg)**

---

## Sécurisation du serveur

### 1) Script de mise à jour dans /usr/local/bin/
```bash
sudo nano /usr/local/bin/update-os
sudo chmod +x /usr/local/bin/update-os
```

Contenu :
```bash
#!/bin/bash
set -e
apt update
apt -y full-upgrade
apt -y autoremove --purge
```

### 2) Clés SSH + fichier ~/.ssh/config (côté client)
Génération des clés :
```bash
ssh-keygen -t ed25519 -C "foad-admin-linux"
```

Copie de la clé vers le serveur :
```bash
ssh-copy-id foad@IP_DU_SERVEUR
```

Entrée SSH dans `~/.ssh/config` (exemple) :
```sshconfig
Host foad-server
  HostName IP_DU_SERVEUR
  User foad
  IdentityFile ~/.ssh/id_ed25519
```

📸 Capture associée : **media/fal-03.(png|jpg)**

### 3) Interdire la connexion root + désactiver le mot de passe SSH
Le fichier `sshd_config` **nettoyé** (sans commentaires) est fourni à la racine de ce dépôt : **./sshd_config**

Sur le serveur, appliquer la configuration :
```bash
sudo cp ./sshd_config /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart ssh
```

⚠️ Important : s’assurer que l’authentification par clé fonctionne avant de mettre `PasswordAuthentication no`, sinon risque de perte d’accès.

### 4) Pare-feu UFW
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

---

## Déploiement via Docker (sur le serveur)

### Récupération de l’image du projet 1
```bash
docker pull chtuloulou/foad-web:1.0
```

### Lancer le conteneur
```bash
docker run -d --name foad-web -p 8080:80 chtuloulou/foad-web:1.0
docker ps
curl -s http://localhost:8080 | head
```

---

## Récap livrables

### Captures (dans `media/`)
- `fal-00` : push Docker Hub (`docker push ...`)
- `fal-01` : VM visible dans VirtualBox
- `fal-02` : sortie `hostnamectl`
- `fal-03` : entrée `~/.ssh/config`
- `fal-04` : `docker run --rm hello-world`

### Fichiers
- `sshd_config` : configuration SSH nettoyée (sans `#`)
