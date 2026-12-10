# Configuration des environnements

Trois fichiers modèles : racine (Compose), api (Nest/Prisma), front (Next). Les valeurs réelles sont locales ou injectées par le gestionnaire de déploiement. Ne pas partager les secrets dans Git, tickets ou messagerie non sécurisée.

| Variables | Usage |
|---|---|
| POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB | Création du service PostgreSQL Compose ; Prisma CLI peut aussi les lire depuis la racine |
| PGADMIN_DEFAULT_EMAIL, PGADMIN_DEFAULT_PASSWORD | Accès pgAdmin si démarré |
| DATABASE_URL | Connexion PostgreSQL de Prisma au runtime |
| NODE_ENV, PORT, FRONTEND_URL | Mode, port HTTP, origine CORS exacte |
| BASE_URL | Utilisée par le contrôleur health actuel ; ne résout pas sa récursion |
| REDIS_HOST, REDIS_PORT, REDIS_USERNAME, REDIS_PASSWORD | Connexion Redis (username facultatif selon ACL) |
| JWT_SECRET | Secret de signature, aléatoire et distinct par environnement |
| JWT_ACCESS_EXPIRES_SECONDS, REFRESH_TOKEN_TTL_SECONDS | Durées de session en secondes |
| JWT_ACCESS_COOKIE_NAME, REFRESH_TOKEN_COOKIE_NAME | Noms des cookies ; aligner front et API |
| REFRESH_SESSION_REDIS_PREFIX | Préfixe des clés de session |
| CRON_SECRET | Secret du header X-Cron-Secret |
| MAIL_ENABLED, SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM | Notifications email ; désactivées en local par défaut |
| PASSWORD_ROUNDS | Coût bcrypt, exemple 12 |
| SEED_ORGANIZATION_NAME, SEED_ADMIN_EMAIL, SEED_ADMIN_PASSWORD, SEED_ADMIN_ROLE | Provisionnement initial ; conserver le nom de la maison mère existante en production |
| SEED_ADMIN_FIRST_NAME, SEED_ADMIN_LAST_NAME | Identité facultative du compte initial |
| EMAIL_ADMIN, PASSWORD_ADMIN | Overrides du compte initial, prioritaires si non vides |
| THROTTLE_LIMIT, THROTTLE_TTL_MS | Limite de requêtes et fenêtre en millisecondes |
| MAX_LOGIN_FAILS, BLOCK_SECONDS, FAIL_COUNTER_TTL_SECONDS | Protection des tentatives de connexion |
| CLOUDFLARE_R2_ACCESS_KEY_ID, CLOUDFLARE_R2_SECRET_ACCESS_KEY, CLOUDFLARE_R2_BUCKET_NAME, CLOUDFLARE_R2_ENDPOINT, CLOUDFLARE_R2_PUBLIC_BASE_URL | Stockage R2 ; fournir des identifiants dédiés au développement pour tester les uploads |
| NEXT_PUBLIC_BASE_URL | URL API accessible au navigateur ; obligatoire en pratique malgré validation facultative |
| NEXT_PUBLIC_JWT_ACCESS_EXPIRES_SECONDS | Alignement du refresh proactif avec API |
| SKIP_ENV_VALIDATION | Option technique de build Next ; ne pas utiliser pour masquer une configuration invalide |

Les NEXT_PUBLIC_* sont publiques et intégrées au build : reconstruire le front si elles changent. Les secrets GitHub Actions ERP_API_URL et ERP_CRON_SECRET sont distincts des fichiers locaux ; voir cron-jobs.md.

Attention : prisma.config.ts préfère POSTGRES_* complets et reconstruit alors une URL localhost:5432, même si DATABASE_URL est définie. En local, aligner les deux configurations. En conteneur, éviter ces trois variables dans l'environnement API ou corriger la priorité pour utiliser DATABASE_URL avec le hostname db. Ne jamais lancer une migration sans vérifier la cible.

Inventaire établi à partir des modèles existants et des fichiers de configuration inspectés ; compléter par une recherche globale de process.env, ConfigService.get/getOrThrow et des variables de workflow avant validation finale.
