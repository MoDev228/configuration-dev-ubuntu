# Environnement de développement Ubuntu

Guide personnel pour installer, configurer, vérifier et maintenir un poste de développement sous Ubuntu.

> **Environnement de référence :** Ubuntu 26.10 (Stonking), Zsh, Node.js avec NVM, Python avec uv, PHP avec Composer, MySQL, PostgreSQL, Git et VS Code.
>
> Les versions des paquets évoluent avec Ubuntu. Vérifie toujours les versions candidates avec `apt policy <paquet>` avant une installation. Certaines commandes sont facultatives et ne doivent être exécutées que si l'outil est nécessaire.

---

## Sommaire

1. [Principes de sécurité](#1-principes-de-sécurité)
2. [Mise à jour et outils système](#2-mise-à-jour-et-outils-système)
3. [Zsh et Oh My Zsh](#3-zsh-et-oh-my-zsh)
4. [Outils en ligne de commande](#4-outils-en-ligne-de-commande)
5. [Git, GitHub CLI et SSH](#5-git-github-cli-et-ssh)
6. [Node.js, NVM et pnpm](#6-nodejs-nvm-et-pnpm)
7. [Python, pipx et uv](#7-python-pipx-et-uv)
8. [PHP et extensions](#8-php-et-extensions)
9. [Composer](#9-composer)
10. [MySQL](#10-mysql)
11. [PostgreSQL](#11-postgresql)
12. [Docker et Docker Compose](#12-docker-et-docker-compose)
13. [Visual Studio Code](#13-visual-studio-code)
14. [Contrôles rapides](#14-contrôles-rapides)
15. [Maintenance](#15-maintenance)
16. [Commandes Git et Docker utiles](#16-commandes-git-et-docker-utiles)

---

## 1. Principes de sécurité

- Utiliser `sudo` uniquement pour les opérations système qui le nécessitent.
- Ne jamais utiliser `sudo` avec `npm`, `pnpm`, `pip`, `uv` ou Composer installé dans le répertoire personnel.
- Ne jamais placer de mot de passe, jeton API, clé privée SSH ou fichier `.env` dans Git.
- Ne jamais exécuter un script distant avec `curl | bash` sans avoir vérifié sa provenance et son contenu.
- Installer les extensions VS Code et les dépendances uniquement depuis des éditeurs ou projets de confiance.
- Garder MySQL et PostgreSQL accessibles uniquement localement sur un poste de développement, sauf besoin réseau explicite.
- Faire une sauvegarde avant toute suppression ou modification importante.

### Fichiers sensibles à ignorer dans Git

Exemple à adapter dans le fichier `.gitignore` de chaque projet :

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
id_ed25519
id_rsa
`;

Ne jamais publier une clé privée. Le fichier `.gitignore` ne retire pas un secret déjà suivi par Git : il faut alors le retirer de l'index et, si le secret a été publié, le révoquer.

---

## 2. Mise à jour et outils système

### Identifier Ubuntu

```bash
cat /etc/os-release
lsb_release -a
uname -r
```

### Mettre à jour l'index APT

```bash
sudo apt update
```

### Examiner les mises à jour disponibles

```bash
apt list --upgradable
```

### Installer les mises à jour

```bash
sudo apt upgrade
```

Lire la liste des changements proposés avant de confirmer. Ubuntu peut déployer certaines mises à jour progressivement.

### Installer les outils de base

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  wget \
  unzip \
  zip \
  build-essential \
  gcc \
  g++ \
  make
```

### Vérifier le compilateur

```bash
gcc --version
g++ --version
make --version
```

---

## 3. Zsh et Oh My Zsh

### Installer Zsh

```bash
sudo apt install -y zsh
zsh --version
```

### Définir Zsh comme shell par défaut

```bash
chsh -s "$(command -v zsh)"
```

Fermer puis rouvrir la session pour appliquer le changement.

### Installer Oh My Zsh

Consulter d'abord le script officiel avant de l'exécuter :

```bash
less <(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)
```

Après vérification, lancer l'installation :

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### Installer les plugins

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"

git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
```

### Installer Powerlevel10k

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

Dans `~/.zshrc` :

```zsh
ZSH_THEME="powerlevel10k/powerlevel10k"

plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
)
```

Le plugin `zsh-syntax-highlighting` doit rester en dernier dans la liste des plugins.

Recharger :

```bash
source ~/.zshrc
```

### Installer MesloLGS Nerd Font

Télécharger les variantes MesloLGS NF depuis le dépôt officiel de Powerlevel10k, puis installer les fichiers de police dans :

```bash
mkdir -p ~/.local/share/fonts
fc-cache -f
```

Sélectionner ensuite la police dans les paramètres du terminal. Ne télécharger les polices que depuis une source fiable.

---

## 4. Outils en ligne de commande

### Installation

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

### Particularités des noms de commandes Ubuntu

Sur Ubuntu, certains paquets exposent un exécutable avec un nom différent :

- `fd-find` fournit généralement `fdfind`.
- `bat` peut être disponible sous le nom `batcat`.

Ajouter dans `~/.zshrc` si ces alias sont utiles :

```zsh
alias fd='fdfind'
alias bat='batcat'
```

Recharger :

```bash
source ~/.zshrc
```

### Vérifier les outils

```bash
tree --version
htop --version
btop --version
jq --version
rg --version
fdfind --version
fzf --version
batcat --version
ncdu --version
tmux -V
http --version
```

---

## 5. Git, GitHub CLI et SSH

### Installer Git et GitHub CLI

```bash
sudo apt install -y git gh
```

Si le paquet `gh` n'est pas disponible dans les dépôts configurés, suivre la procédure d'installation officielle : https://github.com/cli/cli/blob/trunk/docs/install_linux.md.

### Configurer Git

Remplacer l'adresse par l'adresse e-mail associée au compte GitHub :

```bash
git config --global user.name "MoDev228"
git config --global user.email "ADRESSE_EMAIL"
git config --global init.defaultBranch main
git config --global pull.ff only
```

Vérifier :

```bash
git config --global --list --show-origin
git --version
gh --version
```

### Authentifier GitHub CLI

```bash
gh auth login
gh auth status
```

### Générer une clé SSH ED25519

Ne pas écraser une clé existante sans l'avoir vérifiée :

```bash
ls -la ~/.ssh
```

Si aucune clé adaptée n'existe :

```bash
ssh-keygen -t ed25519 -C "ADRESSE_EMAIL"
```

Démarrer l'agent et charger la clé :

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Afficher uniquement la clé publique à ajouter dans les paramètres GitHub :

```bash
cat ~/.ssh/id_ed25519.pub
```

Tester :

```bash
ssh -T git@github.com
```

**Sécurité :** partager uniquement le fichier se terminant par `.pub`. Ne jamais transmettre `~/.ssh/id_ed25519`, qui est la clé privée.

---

## 6. Node.js, NVM et pnpm

### Installer NVM

Vérifier la dernière version publiée sur https://github.com/nvm-sh/nvm avant de remplacer le numéro de version ci-dessous.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

Recharger Zsh :

```bash
source ~/.zshrc
```

Si nécessaire, ajouter dans `~/.zshrc` :

```zsh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

### Installer Node.js LTS

```bash
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
```

### Gérer les versions

```bash
nvm ls
nvm install 24
nvm use 24
nvm uninstall 24
```

### Vérifier

```bash
node --version
npm --version
command -v node
```

### Installer pnpm

Avec Node.js chargé par NVM :

```bash
npm install --global pnpm
```

Vérifier :

```bash
pnpm --version
pnpm config get registry
```

**Sécurité :** ne pas utiliser `sudo npm` ou `sudo pnpm`. Les scripts de cycle de vie des paquets peuvent exécuter du code pendant l'installation ; examiner les dépendances et privilégier les paquets maintenus.

---

## 7. Python, pipx et uv

### Installer Python et pipx

```bash
sudo apt install -y python3 python3-venv python3-pip pipx
```

Configurer le PATH utilisateur :

```bash
pipx ensurepath
```

Fermer puis rouvrir le terminal si le PATH vient d'être modifié.

### Installer uv avec pipx

```bash
pipx install uv
uv --version
```

### Créer un projet Python

```bash
mkdir -p ~/develop/python
cd ~/develop/python
uv init mon-projet
cd mon-projet
```

### Ajouter une dépendance

```bash
uv add requests
uv run python -c "import requests; print(requests.__version__)"
```

### Exécuter le projet

```bash
uv run python
```

### Bonnes pratiques

- Utiliser un environnement virtuel par projet.
- Versionner `pyproject.toml` et `uv.lock`.
- Ne pas versionner `.venv/`.
- Éviter `sudo pip install` et les installations globales dans le Python géré par Ubuntu.

Exemple de règles `.gitignore` :

```gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.env
.env.*
!.env.example
```

---

## 8. PHP et extensions

### Vérifier la version disponible

```bash
apt policy php
```

### Installer PHP CLI et les extensions utiles

```bash
sudo apt install -y \
  php-cli \
  php-common \
  php-curl \
  php-mbstring \
  php-xml \
  php-zip \
  php-intl \
  php-pgsql \
  php-mysql \
  php-sqlite3 \
  php-bcmath \
  php-gd
```

### Vérifier PHP

```bash
php --version
php --ini
php -m
```

### Vérifier les pilotes PDO

```bash
php -r 'print_r(PDO::getAvailableDrivers());'
```

Les pilotes attendus dépendent des extensions installées : `mysql`, `pgsql` et `sqlite`.

---

## 9. Composer

### Installer Composer dans le répertoire utilisateur

Cette procédure compare la signature SHA-384 de l'installateur avec celle publiée par Composer avant de l'exécuter.

```bash
mkdir -p "$HOME/.local/bin"
cd "$(mktemp -d)"

EXPECTED_CHECKSUM="$(curl -fsSL https://composer.github.io/installer.sig)"
curl -fsSLo composer-setup.php https://getcomposer.org/installer
ACTUAL_CHECKSUM="$(php -r "echo hash_file('sha384', 'composer-setup.php');")"

if [ "$EXPECTED_CHECKSUM" != "$ACTUAL_CHECKSUM" ]; then
  echo "Erreur : signature de l'installateur Composer invalide."
  rm -f composer-setup.php
  exit 1
fi

php composer-setup.php --install-dir="$HOME/.local/bin" --filename=composer
rm -f composer-setup.php
```

S'assurer que `~/.local/bin` est dans le PATH :

```zsh
export PATH="$HOME/.local/bin:$PATH"
```

### Vérifier Composer

```bash
composer --version
composer diagnose
composer config --global sort-packages true
```

### Dans chaque projet PHP

```bash
composer install
composer audit
```

Versionner `composer.lock` pour une application. Ne jamais publier les identifiants privés présents dans la configuration Composer.

---

## 10. MySQL

### Installer le serveur et le client

```bash
apt policy mysql-server mysql-client
sudo apt install -y mysql-server mysql-client
```

### Vérifier le service

```bash
systemctl is-active mysql
systemctl is-enabled mysql
mysql --version
```

### Connexion administrateur locale

```bash
sudo mysql
```

Dans le client SQL :

```sql
SELECT VERSION();
SELECT USER(), CURRENT_USER();
SHOW VARIABLES WHERE Variable_name IN ('bind_address', 'port', 'mysqlx_bind_address');
SELECT user, host, account_locked FROM mysql.user ORDER BY user, host;
```

Quitter :

```sql
exit;
```

### Créer une base et un compte dédiés à un projet

Exemple à personnaliser. Utiliser un mot de passe unique et robuste ; ne pas le placer dans un dépôt Git.

```sql
CREATE DATABASE nom_du_projet
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER 'utilisateur_projet'@'localhost'
  IDENTIFIED BY 'REMPLACER_PAR_UN_SECRET_LONG';

GRANT ALL PRIVILEGES ON nom_du_projet.*
  TO 'utilisateur_projet'@'localhost';

SHOW GRANTS FOR 'utilisateur_projet'@'localhost';
```

Tester depuis le terminal :

```bash
mysql -u utilisateur_projet -p -h localhost nom_du_projet
```

**Sécurité :** ne pas utiliser `root` dans une application. Accorder les privilèges uniquement sur la base concernée. Pour un serveur de développement local, conserver une écoute sur `127.0.0.1` tant qu'un accès réseau n'est pas nécessaire. Ne pas ouvrir le port 3306 sur Internet.

---

## 11. PostgreSQL

### Installer le serveur et le client

```bash
apt policy postgresql postgresql-client
sudo apt install -y postgresql postgresql-client
```

### Vérifier le cluster et le service

```bash
pg_lsclusters
pg_isready
systemctl is-active postgresql
```

Le service global peut apparaître comme `active (exited)` sur certaines installations : vérifier surtout l'état du cluster avec `pg_lsclusters`.

### Lister les rôles

```bash
sudo -u postgres psql -c "\du"
```

### Créer un rôle applicatif

Vérifier d'abord que le rôle n'existe pas déjà :

```bash
sudo -u postgres psql
```

Dans PostgreSQL :

```sql
CREATE ROLE utilisateur_projet LOGIN PASSWORD 'REMPLACER_PAR_UN_SECRET_LONG';
CREATE DATABASE nom_du_projet OWNER utilisateur_projet;
\du
\q
```

### Tester la connexion TCP

```bash
psql -h localhost -U utilisateur_projet -d nom_du_projet -W
```

Dans PostgreSQL :

```sql
SELECT current_user, current_database(), version();
\q
```

**Sécurité :** privilégier SCRAM-SHA-256 pour l'authentification par mot de passe. Ne pas exposer le port 5432 publiquement. Créer un rôle par application avec les droits strictement nécessaires.

---

## 12. Docker et Docker Compose

### Installer Docker Engine depuis le dépôt officiel

Suivre la documentation officielle : https://docs.docker.com/engine/install/ubuntu/.

Les commandes ci-dessous ajoutent le dépôt APT officiel. Vérifier le nom de code Ubuntu pris en charge par Docker avant l'installation.

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Installer les paquets :

```bash
sudo apt update
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### Activer et vérifier Docker

```bash
sudo systemctl enable --now docker
systemctl is-active docker
docker --version
docker compose version
```

### Tester l'installation

```bash
sudo docker run --rm hello-world
```

### Utiliser Docker sans sudo : avertissement important

L'ajout au groupe `docker` permet généralement de contrôler Docker sans `sudo` :

```bash
sudo usermod -aG docker "$USER"
```

Il faut ensuite ouvrir une nouvelle session. **Attention : le groupe `docker` confère des privilèges équivalents à root sur la machine.** Ne l'accorde qu'à un utilisateur de confiance. Ne pas activer cette facilité sans comprendre ce risque.

---

## 13. Visual Studio Code

### Vérifier VS Code

```bash
code --version
```

### Lister les extensions

```bash
code --list-extensions
code --list-extensions --show-versions
```

### Installer quelques extensions utiles

#### PHP

```bash
code --install-extension bmewburn.vscode-intelephense-client
code --install-extension xdebug.php-debug
```

#### JavaScript / React

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

#### Python

```bash
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-python.debugpy
```

#### HTML / CSS / Tailwind

```bash
code --install-extension bradlc.vscode-tailwindcss
code --install-extension ecmel.vscode-html-css
```

#### Markdown et icônes

```bash
code --install-extension yzhang.markdown-all-in-one
code --install-extension pkief.material-icon-theme
```

Installer uniquement les extensions réellement utiles. Une extension dispose de capacités importantes dans l'éditeur : vérifier son éditeur, sa réputation et ses permissions.

### Ouvrir les paramètres JSON

```bash
code "$HOME/.config/Code/User/settings.json"
```

Exemple minimal :

```json
{
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.minimap.enabled": false
}
```

Valider le JSON avant de synchroniser les paramètres.

---

## 14. Contrôles rapides

### Versions des outils

```bash
echo "=== SYSTÈME ==="
lsb_release -ds
uname -r

echo "=== SHELL ==="
zsh --version

echo "=== GIT ==="
git --version
gh --version | head -n 1

echo "=== NODE ==="
node --version
npm --version
pnpm --version

echo "=== PYTHON ==="
python3 --version
pipx --version
uv --version

echo "=== PHP ==="
php --version | head -n 1
composer --version

echo "=== BASES DE DONNÉES ==="
mysql --version
psql --version

echo "=== DOCKER ==="
docker --version
docker compose version

echo "=== VS CODE ==="
code --version | head -n 1
```

Certaines commandes échoueront si l'outil correspondant n'est pas installé ; c'est normal pour les composants facultatifs.

### État des services

```bash
systemctl is-active mysql
systemctl is-active postgresql
systemctl is-active docker
```

### Connexions et diagnostics

```bash
gh auth status
ssh-add -l
composer diagnose
pg_isready
```

---

## 15. Maintenance

### APT

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

### Paquets devenus inutiles

Examiner les paquets proposés avant de confirmer :

```bash
sudo apt autoremove
```

### Espace disque et mémoire

```bash
df -h
free -h
```

### Processus

```bash
btop
```

### Dépôts PHP

Dans chaque projet :

```bash
composer audit
composer outdated
```

### Dépendances Node.js

Dans chaque projet :

```bash
npm audit
```

Avec pnpm :

```bash
pnpm audit
```

Lire les rapports avant d'appliquer des mises à jour majeures.

---

## 16. Commandes Git et Docker utiles

### Git

```bash
git init
git status
git add .
git diff --cached
git commit -m "message du commit"
git remote -v
git push -u origin main
```

Avant `git add .`, vérifier que les fichiers sensibles et les fichiers générés sont bien exclus :

```bash
git status --short
git diff --cached
```

### Docker

```bash
docker ps
docker ps -a
docker image ls
docker pull IMAGE:TAG
docker run --rm IMAGE:TAG
docker logs NOM_OU_ID
docker stop NOM_OU_ID
docker rm NOM_OU_ID
```

### Docker Compose

Dans le dossier contenant le fichier `compose.yaml` ou `docker-compose.yml` :

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

**Attention :** `docker compose down -v` supprime également les volumes déclarés par le projet et peut détruire des données. Ne l'utiliser qu'après avoir vérifié les volumes et les sauvegardes.

---

## Contribution et mises à jour

Ce dépôt est un aide-mémoire personnel. Avant d'ajouter une commande :

1. Vérifier qu'elle correspond à une version d'Ubuntu ou à un outil réellement utilisé.
2. Expliquer brièvement son objectif.
3. Ajouter une commande de vérification lorsque c'est pertinent.
4. Signaler les risques de sécurité et les opérations destructives.
5. Éviter de stocker des secrets, des clés privées ou des données personnelles.

