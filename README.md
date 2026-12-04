# PROTOCOLE ZÉRO — V3 multijoueur

## Architecture
- Front-end statique hébergé sur GitHub Pages.
- Supabase Realtime pour présence et messages entre joueurs.
- Aucun serveur personnel à maintenir.

## Configuration Supabase
1. Crée un projet sur https://supabase.com/.
2. Dans Project Settings → API, copie le Project URL et la clé `anon` / publishable.
3. Dans Project Settings → Realtime, vérifie que Realtime est activé.
4. Aucun schéma SQL n'est nécessaire pour ce prototype : il utilise Presence et Broadcast.
5. Ouvre le jeu et renseigne URL + clé publique sur chaque appareil.

Important : ne jamais mettre la clé `service_role` ou une clé secrète dans le navigateur ou dans GitHub.

## Publier sur GitHub Pages
1. Crée un dépôt GitHub (par exemple `protocole-zero`).
2. Ajoute `index.html` à la racine du dépôt.
3. Dans Settings → Pages, choisis `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Attends la publication puis ouvre l'URL Pages sur chaque appareil.

## Jouer
1. Chaque appareil ouvre la même URL et configure Supabase.
2. Un joueur crée le salon et partage le code à 5 caractères.
3. Les autres rejoignent avec leur pseudo et le code.
4. L'organisateur choisit 2 ou 3 joueurs. Le nombre de personnes doit correspondre exactement.
5. Lancement : tirage aléatoire des rôles et interfaces distinctes.
6. L'organisateur garde la main sur le passage à l'épreuve suivante.

## Limites connues de cette V3 prototype
- Le salon est un canal Realtime protégé uniquement par un code difficile à deviner : il n'y a pas d'authentification utilisateur.
- Le rôle et les événements sont gérés côté navigateur. Ce n'est pas une architecture anti-triche ou sécurisée pour un déploiement public à grande échelle.
- Le mode deux joueurs distribue Chef de projet et Testeur ; le mode trois distribue Développeur, Chef de projet et Testeur.
- Pour une utilisation en classe, testez d'abord avec trois appareils sur le même réseau et gardez le même projet Supabase configuré sur chacun.
- Le testeur est le seul à voir les commandes de manipulation ; les autres voient leurs fiches de rôle.
