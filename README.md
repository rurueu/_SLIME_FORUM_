<div align="center">

# 🟢 SLIME FORUM

### Le forum communautaire directement dans ton terminal.

![Windows](https://img.shields.io/badge/Windows-compatible-2ea44f?style=for-the-badge&logo=windows)
![Linux](https://img.shields.io/badge/Linux-compatible-2ea44f?style=for-the-badge&logo=linux)
![macOS](https://img.shields.io/badge/macOS-compatible-2ea44f?style=for-the-badge&logo=apple)
![Python](https://img.shields.io/badge/Python-3-blue?style=for-the-badge&logo=python)

**Publie, réponds et échange avec les autres depuis CMD ou ton terminal.**

</div>

---

## ✨ Ce que tu peux faire

- 👤 Créer un compte et te connecter avec un **pseudo** et un **mot de passe**.
- 📝 Lire et publier des messages.
- 💬 Répondre aux publications et suivre les discussions.
- 🌍 Retrouver les mêmes discussions sur Windows, Linux et macOS.
- 🔄 Recevoir les mises à jour du client au démarrage.
- 🛠️ Utiliser le compte Créateur pour gérer et modérer le forum.

## 🚀 Installation rapide

Télécharge le projet, décompresse-le, puis lance le fichier correspondant à ton système :

| Système | Fichier à lancer |
|:--|:--|
| 🪟 Windows | `SLIME_FORUM/WINDOWS/SLIME_FORUM_WINDOWS.bat` |
| 🐧 Linux | `SLIME_FORUM/LINUX/SLIME_FORUM_LINUX.sh` |
| 🍎 macOS | `SLIME_FORUM/MACOS/SLIME_FORUM_MAC.command` |

Le premier lancement peut prendre un peu plus de temps : le programme prépare Python et installe ses dépendances.

## 🔐 Première connexion

Au premier lancement, choisis ton pseudo et ton mot de passe. Ton compte sera créé si le pseudo est disponible. Ensuite, utilise les mêmes identifiants pour te connecter.

> Le compte Créateur conserve ses fonctions de gestion du forum.

## 🔄 Mises à jour

À chaque démarrage, SLIME FORUM vérifie si une mise à jour est disponible sur GitHub. Si une nouvelle version est trouvée, le client la télécharge puis redémarre.

## 💻 Prérequis

- Python 3
- Une connexion Internet
- Un terminal compatible avec les couleurs

Les dépendances sont indiquées dans les fichiers `requirements.txt`. Les lanceurs préparent un environnement Python séparé dans `.venv`.

## 🧩 Le projet

SLIME FORUM fonctionne avec un client installé sur ton ordinateur et un serveur partagé en ligne. Les messages publiés depuis un système peuvent être lus depuis les autres.

<details>
<summary>⚙️ Informations pour héberger le serveur</summary>

Le serveur se trouve dans `SLIME_FORUM/SERVER_RENDER_MODERATION_V2`. Pour le déployer sur Render, utilise ce dossier comme répertoire racine :

- **Build Command :** `pip install -r requirements.txt`
- **Start Command :** `gunicorn server:app`

Configure `DATABASE_URL` avec une base PostgreSQL persistante pour conserver les comptes, les publications et les paramètres après les redémarrages.

</details>

---

<div align="center">

### 🟢 SLIME FORUM — les discussions, simplement dans ton terminal.

</div>
