SERVEUR RENDER — SLIME FORUM

Root Directory : SLIME_FORUM/SERVER_RENDER_MODERATION_V2
Build Command : pip install -r requirements.txt
Start Command : gunicorn server:app

Configure DATABASE_URL avec une base PostgreSQL persistante pour conserver les comptes, messages, salons, bans et paramètres aux redémarrages et déploiements. Sans cette variable, le serveur utilise SQLite local, potentiellement éphémère sur Render.

Le compte Créateur existant est conservé : sa première connexion avec CREATEUR et son code actuel crée le compte protégé sans changer ce code. Pour les autres pseudos libres, le premier login crée automatiquement le compte si le mot de passe fait au moins 8 caractères.
