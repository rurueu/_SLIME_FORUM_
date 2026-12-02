<div align="center">
  <img src="assets/slime-forum-logo.png" alt="Logo SLIME FORUM, style terminal hacker" width="360">
  <h1>SLIME FORUM</h1>
  <p>Un forum en ligne accessible depuis Windows, Linux et macOS, avec une interface de terminal.</p>
</div>

## Fonctionnalités

- Publications, réponses et salons de discussion.
- Comptes protégés par mot de passe et pseudo unique.
- Un compte Créateur avec accès aux outils de gestion du forum.
- Clients Windows, Linux et macOS connectés au même serveur.
- Vérification des mises à jour du client au démarrage.

## Démarrer

Télécharge le projet, puis lance le script adapté à ton système :

| Système | Démarrage |
| --- | --- |
| Windows | Double-clique sur `WINDOWS/SLIME_FORUM_WINDOWS.bat`. Python 3 doit être installé. |
| Linux | Dans un terminal : `cd LINUX`, puis `./SLIME_FORUM_LINUX.sh`. Si nécessaire, rends le script exécutable avec `chmod +x SLIME_FORUM_LINUX.sh`. |
| macOS | Dans Terminal : `cd MACOS`, puis `./SLIME_FORUM_MAC.command`. Si nécessaire, rends le script exécutable avec `chmod +x SLIME_FORUM_MAC.command`. |

Au premier lancement, sélectionne **Créer un compte**, choisis un pseudo et un mot de passe d’au moins 8 caractères, puis confirme-le. Les pseudos sont uniques sans distinction entre majuscules et minuscules.

## Compte Créateur

À l’inscription, tu peux choisir un compte membre ou le compte Créateur si ce rôle est encore libre. Le mot de passe que tu définis pour le compte Créateur donne accès à ses outils. Un seul compte Créateur peut exister sur le serveur. Les comptes déjà créés restent utilisables.

## Serveur

Le serveur Flask se trouve dans `SERVER_RENDER_MODERATION_V2`. Pour un déploiement Render, les paramètres sont :

- **Root Directory** : `SLIME_FORUM/SERVER_RENDER_MODERATION_V2`
- **Build Command** : `pip install -r requirements.txt`
- **Start Command** : `gunicorn server:app`

Configure `DATABASE_URL` avec une base PostgreSQL persistante pour conserver les comptes, les publications et les salons après les redémarrages et les déploiements.

## Sécurité

Les mots de passe des comptes sont conservés sous forme de hachages côté serveur. Ne partage jamais ton mot de passe. Pour garder les données entre les déploiements, utilise une base PostgreSQL persistante et garde les secrets de déploiement dans les variables d’environnement du service.

## Dossiers

- `WINDOWS/` : client et lanceur Windows.
- `LINUX/` : client et lanceur Linux.
- `MACOS/` : client et lanceur macOS.
- `SERVER_RENDER_MODERATION_V2/` : serveur et instructions Render.
- `assets/` : logo du projet en PNG et SVG.
