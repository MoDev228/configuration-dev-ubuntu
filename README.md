# Commandes de configuration — Environnement Ubuntu

> Commandes utilisées pour installer et configurer l'environnement de développement.

---

## 1. Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

---

# 2. Outils système de base

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  wget \
  unzip \
  zip \
  build-essential
```

---

# 3. Zsh

## Installation

```bash
sudo apt install -y zsh
```

## Vérification

```bash
zsh --version
```

## Définir Zsh comme shell par défaut

```bash
chsh -s "$(which zsh)"
```

---

# 4. Oh My Zsh

## Installation

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## Vérification

```bash
echo "$ZSH"
```

---

# 5. Plugins Zsh

## zsh-autosuggestions

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"
```

## zsh-syntax-highlighting

```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
```

---

# 6. Powerlevel10k

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

Dans `~/.zshrc` :

```zsh
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Puis :

```bash
source ~/.zshrc
```

---

# 7. MesloLGS Nerd Font

Créer le dossier :

```bash
mkdir -p ~/.local/share/fonts/MesloLGS
```

Après avoir placé les fichiers `.ttf` dans ce dossier :

```bash
fc-cache -fv
```

---

# 8. Configuration Zsh

Éditer :

```bash
nano ~/.zshrc
```

Configuration des plugins :

```zsh
plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
)
```

Recharger :

```bash
source ~/.zshrc
```

---

# 9. Outils CLI

```bash
sudo apt update
```

```bash
sudo apt install -y \
  tree \
  htop \
  btop \
  jq \
  ripgrep \
  fd-find \
  fzf \
  bat \
  ncdu \
  tmux \
  httpie
```

## Aliases Ubuntu

Éditer :

```bash
nano ~/.zshrc
```

Ajouter :

```zsh
alias fd='fdfind'
alias bat='batcat'
```

Recharger :

```bash
source ~/.zshrc
```

---

# 10. Git

## Installation

```bash
sudo apt install -y git
```

## Configuration

```bash
git config --global user.name "MoDev228"
git config --global user.email "TON_EMAIL"
git config --global init.defaultBranch main
```

## Vérification

```bash
git config --global --list --show-origin
```

---

# 11. GitHub CLI

## Ajouter le dépôt officiel GitHub CLI

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
```

## Installation

```bash
sudo apt update
sudo apt install -y gh
```

## Authentification

```bash
gh auth login
```

## Vérification

```bash
gh auth status
```

---

# 12. SSH pour GitHub

## Générer une clé ED25519

```bash
ssh-keygen -t ed25519 -C "TON_EMAIL"
```

## Démarrer ssh-agent

```bash
eval "$(ssh-agent -s)"
```

## Ajouter la clé

```bash
ssh-add ~/.ssh/id_ed25519
```

## Vérifier les clés chargées

```bash
ssh-add -l
```

## Afficher la clé publique

```bash
cat ~/.ssh/id_ed25519.pub
```

## Tester GitHub

```bash
ssh -T git@github.com
```

---

# 13. Node.js avec NVM

## Installation de NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

## Charger NVM

```bash
source ~/.zshrc
```

Ou :

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

## Installer Node.js

```bash
nvm install --lts
```

Pour installer une version précise :

```bash
nvm install 24
```

## Utiliser une version

```bash
nvm use 24
```

## Définir la version par défaut

```bash
nvm alias default 24
```

## Vérifier

```bash
node --version
npm --version
```

---

# 14. pnpm

## Définir PNPM_HOME

```bash
export PNPM_HOME="$HOME/.local/share/pnpm"
```

## Ajouter pnpm au PATH

```bash
case ":$PATH:" in
  *":$PNPM_HOME/bin:"*) ;;
  *) export PATH="$PNPM_HOME/bin:$PATH" ;;
esac
```

## Installer pnpm

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

## Vérifier

```bash
pnpm --version
```

---

# 15. Python

## Installation

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv
```

## Vérification

```bash
python3 --version
pip3 --version
```

---

# 16. PHP

## Vérifier la version disponible

```bash
apt policy php
```

## Installation

```bash
sudo apt update
sudo apt install -y \
  php \
  php-cli \
  php-common \
  php-curl \
  php-mbstring \
  php-mysql \
  php-pgsql \
  php-xml \
  php-zip
```

## Vérification

```bash
php --version
```

## Extensions

```bash
php -m
```

---

# 17. Composer

## Télécharger l'installateur

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

## Vérifier le programme d'installation

```bash
php -r "if (hash_file('sha384', 'composer-setup.php') === 'HASH_OFFICIEL') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```

> Remplacer `HASH_OFFICIEL` par le hash actuellement publié par Composer.

## Installer Composer

```bash
sudo php composer-setup.php \
  --install-dir=/usr/local/bin \
  --filename=composer
```

## Supprimer l'installateur

```bash
php -r "unlink('composer-setup.php');"
```

## Vérifier

```bash
composer --version
```

## Diagnostic

```bash
composer diagnose
```

---

# 18. MySQL

## Installation

```bash
sudo apt update
sudo apt install -y mysql-server
```

## Vérifier le service

```bash
systemctl is-enabled mysql
systemctl is-active mysql
```

## Sécuriser MySQL

```bash
sudo mysql_secure_installation
```

## Connexion administrateur

```bash
sudo mysql
```

## Créer l'utilisateur de développement

```sql
CREATE USER 'modev'@'localhost' IDENTIFIED BY 'MOT_DE_PASSE';
```

## Vérifier l'utilisateur

```sql
SELECT User, Host
FROM mysql.user;
```

## Vérifier les privilèges

```sql
SHOW GRANTS FOR 'modev'@'localhost';
```

## Tester la connexion

```bash
mysql -u modev -p
```

---

# 19. Créer une base MySQL pour un projet

```sql
CREATE DATABASE nom_de_la_base
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

Accorder les droits uniquement sur cette base :

```sql
GRANT ALL PRIVILEGES
ON nom_de_la_base.*
TO 'modev'@'localhost';
```

Appliquer :

```sql
FLUSH PRIVILEGES;
```

---

# 20. PostgreSQL

## Installation

```bash
sudo apt update
sudo apt install -y postgresql postgresql-client
```

## Vérifier le service

```bash
systemctl is-enabled postgresql
systemctl is-active postgresql
```

## Vérifier les clusters

```bash
pg_lsclusters
```

## Créer le rôle `modev`

```bash
sudo -u postgres createuser --createdb --pwprompt modev
```

## Afficher les rôles

```bash
sudo -u postgres psql -c "\du"
```

## Tester la connexion

```bash
psql -U modev -h localhost -d postgres -W
```

## Tester la connexion SQL

```sql
SELECT current_user, current_database(), version();
```

## Quitter PostgreSQL

```sql
\q
```

---

# 21. Docker

## Installer les prérequis

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

## Créer le répertoire des clés

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

## Ajouter la clé officielle Docker

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## Ajouter le dépôt Docker

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## Mettre à jour les dépôts

```bash
sudo apt update
```

## Installer Docker

```bash
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

## Vérifier

```bash
docker --version
docker compose version
```

## Activer Docker au démarrage

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

## Vérifier le service

```bash
systemctl is-enabled docker
systemctl is-active docker
```

---

# 22. Utiliser Docker sans sudo

Ajouter l'utilisateur courant au groupe Docker :

```bash
sudo usermod -aG docker "$USER"
```

Actualiser la session :

```bash
newgrp docker
```

Vérifier :

```bash
groups
```

## Tester Docker

```bash
docker run hello-world
```

---

# 23. Visual Studio Code

## Vérifier VS Code

```bash
code --version
```

## Lister les extensions

```bash
code --list-extensions
```

## Lister les extensions avec versions

```bash
code --list-extensions --show-versions
```

---

# 24. Extensions VS Code

## PHP

```bash
code --install-extension bmewburn.vscode-intelephense-client
code --install-extension xdebug.php-debug
```

## JavaScript / React

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension dsznajder.es7-react-js-snippets
```

## Python

```bash
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-python.debugpy
code --install-extension ms-python.vscode-python-envs
```

## Prettier

```bash
code --install-extension esbenp.prettier-vscode
```

## Tailwind CSS

```bash
code --install-extension bradlc.vscode-tailwindcss
```

## HTML / CSS

```bash
code --install-extension ecmel.vscode-html-css
code --install-extension fallenmax.mithril-emmet
```

## SCSS

```bash
code --install-extension sibiraj-s.vscode-scss-formatter
code --install-extension glenn2223.live-sass
```

## Markdown

```bash
code --install-extension yzhang.markdown-all-in-one
```

## Icônes

```bash
code --install-extension pkief.material-icon-theme
```

## Base de données

```bash
code --install-extension cweijan.dbclient-jdbc
```

## Live Server

```bash
code --install-extension ritwickdey.liveserver
```

---

# 25. Configuration VS Code

Ouvrir les paramètres JSON :

```bash
code ~/.config/Code/User/settings.json
```

Ou depuis VS Code :

```text
Ctrl + Shift + P
Preferences: Open User Settings (JSON)
```

Exemple de configuration :

```json
{
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.minimap.enabled": false
}
```

---

# 26. Vérification globale

```bash
echo "=== SYSTÈME ==="
lsb_release -ds

echo
echo "=== SHELL ==="
zsh --version

echo
echo "=== GIT ==="
git --version

echo
echo "=== GITHUB CLI ==="
gh --version | head -n 1

echo
echo "=== NODE ==="
node --version

echo
echo "=== NPM ==="
npm --version

echo
echo "=== PNPM ==="
pnpm --version

echo
echo "=== PYTHON ==="
python3 --version

echo
echo "=== PHP ==="
php --version | head -n 1

echo
echo "=== COMPOSER ==="
composer --version

echo
echo "=== MYSQL ==="
mysql --version

echo
echo "=== POSTGRESQL ==="
psql --version

echo
echo "=== DOCKER ==="
docker --version

echo
echo "=== DOCKER COMPOSE ==="
docker compose version

echo
echo "=== VS CODE ==="
code --version | head -n 1
```

---

# 27. Vérification des services

## MySQL

```bash
systemctl is-enabled mysql
systemctl is-active mysql
```

## PostgreSQL

```bash
systemctl is-enabled postgresql
systemctl is-active postgresql
```

## Docker

```bash
systemctl is-enabled docker
systemctl is-active docker
```

---

# 28. Vérification GitHub

```bash
gh auth status
```

```bash
ssh-add -l
```

```bash
ssh -T git@github.com
```

---

# 29. Vérification Composer

```bash
composer diagnose
```

---

# 30. Vérification Docker

```bash
docker run hello-world
```

```bash
docker ps
```

```bash
docker images
```

---

# 31. Vérification MySQL

```bash
mysql -u modev -p \
  -e "SELECT USER(), CURRENT_USER(), VERSION();"
```

---

# 32. Vérification PostgreSQL

```bash
psql -U modev -h localhost -d postgres -W
```

Puis :

```sql
SELECT current_user, current_database(), version();
```

Quitter :

```sql
\q
```

---

# 33. Vérification SSH

```bash
ls -la ~/.ssh
```

```bash
ssh-add -l
```

```bash
cat ~/.ssh/id_ed25519.pub
```

```bash
ssh -T git@github.com
```

---

# 34. Vérification Zsh

```bash
echo "$SHELL"
```

```bash
echo "$ZSH"
```

```bash
grep -vE '^[[:space:]]*(#|$)' ~/.zshrc
```

---

# 35. Vérification des extensions VS Code

```bash
code --list-extensions --show-versions
```

---

# 36. Maintenance quotidienne

## Mise à jour APT

```bash
sudo apt update
sudo apt upgrade
```

## Vérifier les paquets pouvant être supprimés

```bash
sudo apt autoremove
```

## Vérifier l'espace disque

```bash
df -h
```

## Vérifier l'utilisation mémoire

```bash
free -h
```

## Vérifier les processus

```bash
btop
```

---

# 37. Commandes Git essentielles

## Initialiser un dépôt

```bash
git init
```

## Vérifier l'état

```bash
git status
```

## Ajouter les fichiers

```bash
git add .
```

## Créer un commit

```bash
git commit -m "Message du commit"
```

## Ajouter un dépôt distant SSH

```bash
git remote add origin git@github.com:MoDev228/NOM_DU_REPO.git
```

## Vérifier le remote

```bash
git remote -v
```

## Envoyer vers GitHub

```bash
git push -u origin main
```

---

# 38. Commandes Docker essentielles

## Voir les conteneurs actifs

```bash
docker ps
```

## Voir tous les conteneurs

```bash
docker ps -a
```

## Voir les images

```bash
docker images
```

## Télécharger une image

```bash
docker pull IMAGE:TAG
```

## Créer et démarrer un conteneur

```bash
docker run IMAGE
```

## Démarrer un conteneur interactif

```bash
docker run -it IMAGE bash
```

## Supprimer un conteneur

```bash
docker rm NOM_OU_ID
```

## Supprimer une image

```bash
docker rmi IMAGE
```

---

# 39. Commandes Docker Compose essentielles

## Démarrer les services

```bash
docker compose up
```

## Démarrer en arrière-plan

```bash
docker compose up -d
```

## Arrêter les services

```bash
docker compose down
```

## Voir les services

```bash
docker compose ps
```

## Voir les logs

```bash
docker compose logs
```

## Suivre les logs

```bash
docker compose logs -f
```

## Reconstruire les images

```bash
docker compose build
```

## Reconstruire et démarrer

```bash
docker compose up -d --build
```

---

# 40. Raccourcis de vérification

## Versions principales

```bash
zsh --version
git --version
gh --version
node --version
npm --version
pnpm --version
python3 --version
php --version
composer --version
mysql --version
psql --version
docker --version
docker compose version
code --version
```

## Services

```bash
systemctl is-active mysql
systemctl is-active postgresql
systemctl is-active docker
```

## GitHub / SSH

```bash
gh auth status
ssh-add -l
ssh -T git@github.com
```

## Composer

```bash
composer diagnose
```

## Docker

```bash
docker run hello-world
```

---

# 41. Fin de configuration

L'environnement est organisé autour des outils suivants :

```text
Ubuntu
├── Zsh
├── Oh My Zsh
├── Powerlevel10k
├── Git
├── GitHub CLI
├── SSH
├── Node.js
├── npm
├── pnpm
├── Python
├── PHP
├── Composer
├── MySQL
├── PostgreSQL
├── Docker
├── Docker Compose
└── VS Code
```
