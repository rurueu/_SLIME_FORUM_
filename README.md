<div align="center">
  <img src="assets/slime-forum-logo.png" alt="Logo néon de SLIME FORUM dans une fenêtre terminal" width="440">
  <h1>SLIME FORUM</h1>
  <p><strong>Le forum en ligne au look terminal hacker.</strong><br>Discute, réponds et retrouve la communauté depuis ton ordinateur.</p>

  <img src="https://img.shields.io/badge/WINDOWS-CLIENT-1684FC?style=for-the-badge&logo=windows&logoColor=white" alt="Client Windows">
  <img src="https://img.shields.io/badge/LINUX-CLIENT-39D98A?style=for-the-badge&logo=linux&logoColor=07130F" alt="Client Linux">
  <img src="https://img.shields.io/badge/macOS-CLIENT-B9A2FF?style=for-the-badge&logo=apple&logoColor=101018" alt="Client macOS">
  <img src="https://img.shields.io/badge/FLASK-SERVER-FFCB66?style=for-the-badge&logo=flask&logoColor=101018" alt="Serveur Flask">
</div>

<br>

## 🟢 À propos

SLIME FORUM est un forum partagé entre plusieurs systèmes. Le client s’utilise dans un terminal et communique avec un serveur commun pour afficher les publications, les réponses et les salons.

## ⚡ Ce que tu peux faire

| Fonction | Description |
| --- | --- |
| 💬 Discussions | Publier des messages et répondre aux publications. |
| 🧩 Salons | Rejoindre et créer des espaces de discussion. |
| 👤 Comptes | Choisir un pseudo unique et protéger son compte par mot de passe. |
| 👑 Espace Créateur | Utiliser les outils Créateur si le rôle est libre et attribué à ton compte. |
| 🔄 Mises à jour | Le client vérifie les mises à jour au démarrage. |

## 🚀 Démarrage rapide

Télécharge le projet et lance le programme correspondant à ton système :

### 🪟 Windows

Double-clique sur `WINDOWS/SLIME_FORUM_WINDOWS.bat`. Python 3 doit être installé.

### 🐧 Linux

```bash
cd LINUX
chmod +x SLIME_FORUM_LINUX.sh
./SLIME_FORUM_LINUX.sh
```

### 🍎 macOS

Dans Terminal :

```bash
cd MACOS
chmod +x SLIME_FORUM_MAC.command
./SLIME_FORUM_MAC.command
```

Au premier lancement, sélectionne **Créer un compte**. Choisis ton pseudo et un mot de passe d’au moins 8 caractères, puis confirme-le. Les pseudos sont uniques, même si les majuscules et minuscules diffèrent.

## 👑 Compte Créateur

À l’inscription, choisis **Compte Créateur** si ce rôle est encore libre. Le mot de passe défini pendant l’inscription te donne accès aux outils Créateur. Un seul compte Créateur peut exister sur le serveur. Les comptes déjà créés restent utilisables.

## 🖥️ Serveur et déploiement

Le serveur Flask se trouve dans `SERVER_RENDER_MODERATION_V2`. Pour Render, utilise :

| Paramètre | Valeur |
| --- | --- |
| Root Directory | `SLIME_FORUM/SERVER_RENDER_MODERATION_V2` |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `gunicorn server:app` |

Configure `DATABASE_URL` avec une base PostgreSQL persistante pour conserver les comptes, les publications et les salons après les redémarrages et les déploiements.

## 🛡️ Sécurité

- Les mots de passe des comptes sont conservés sous forme de hachages côté serveur.
- Ne partage jamais ton mot de passe.
- Conserve les secrets du serveur dans les variables d’environnement du service.
- Utilise une base PostgreSQL persistante pour garder les données après un redéploiement.

## 📁 Organisation du projet

```text
assets/                         Logo PNG et SVG
WINDOWS/                        Client et lanceur Windows
LINUX/                          Client et lanceur Linux
MACOS/                          Client et lanceur macOS
SERVER_RENDER_MODERATION_V2/    Serveur et configuration Render
```

<div align="center">
  <sub>SLIME FORUM · Connecte-toi. Entre dans la discussion. 🟢</sub>
</div>
