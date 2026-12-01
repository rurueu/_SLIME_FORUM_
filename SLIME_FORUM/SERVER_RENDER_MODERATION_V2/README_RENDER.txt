SERVEUR RENDER — SLIME FORUM

Root Directory : SLIME_FORUM/SERVER_RENDER_MODERATION_V2
Build Command : pip install -r requirements.txt
Start Command : gunicorn server:app

Configure DATABASE_URL avec une base PostgreSQL persistante pour conserver les comptes, messages, salons, bans et paramètres aux redémarrages et déploiements. Sans cette variable, le serveur utilise SQLite local, potentiellement éphémère sur Render.

Le compte Créateur existant est conservé : sa première connexion avec CREATEUR et son code actuel crée le compte protégé. Si aucun compte Créateur n'existe, l'inscription peut en créer un en choisissant le pseudo et le mot de passe (8 caractères minimum) ; ce mot de passe donne accès à tous les outils Créateur. Un seul compte Créateur est permis. Les autres comptes s'inscrivent comme membres et chaque pseudo est unique, sans distinction entre majuscules et minuscules.
