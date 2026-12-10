# ERP VIFAA — reprise technique

Dépôt : https://github.com/ptijjo/erp — branche main. Documentation préparée le 10 décembre 2026 à partir d'une lecture statique de l'arborescence et des fichiers de configuration et d'infrastructure. Les commandes restent à valider sur un clone propre.

## Démarrage rapide (développement local)

Prérequis : Git, Docker Compose, Node.js (les Dockerfiles utilisent 22.22 ; vérifier la compatibilité npm et des dépendances verrouillées), npm. Utiliser une base locale vierge, jamais la production.

```bash
git clone https://github.com/ptijjo/erp.git
cd erp
cp .env.example .env
cp api/.env.example api/.env
cp front/.env.example front/.env
```

Les trois modèles sont fournis dans le dossier de passation. Les copier dans le clone avant ces commandes. Renseigner les mots de passe locaux PostgreSQL, Redis, JWT et admin ; aligner les identifiants PostgreSQL et Redis entre racine et API. Générer les secrets avec `openssl rand -hex 32`. Encoder les caractères spéciaux du mot de passe dans DATABASE_URL. Ne jamais committer les fichiers .env.

```bash
docker compose up -d db redis
cd api
npm ci
npm run db:generate
npm run db:migrate
npm run start:dev
```

Le seeder Nest s'exécute au démarrage. Il provisionne la maison mère, les pôles, les rôles et les permissions, ainsi que le compte initial. Utiliser les identifiants de développement configurés. `npm run seed` permet aussi de lancer le contexte Nest sans serveur HTTP.

Dans un second terminal, depuis la racine :

```bash
cd front
npm ci
npm run dev -- --port 3000
```

- Front : http://localhost:3000
- API : http://localhost:3001
- Swagger : http://localhost:3001/docs (hors production)

Le Compose existant contient aussi pgAdmin et un service API, mais pas de service front. Le démarrage ci-dessus ne lance que les dépendances pour éviter les conflits de ports et la configuration Prisma en conteneur.

## Documentation

- [Architecture et domaines](docs/ARCHITECTURE.md)
- [Configuration](docs/ENVIRONMENT.md)
- [Exploitation et passation](docs/HANDOVER.md)
- Documentation existante du dépôt : `docs/PERMISSIONS-CASL.md`, `docs/cron-jobs.md`.

## Contrôles

API : `npm run test`, `npm run test:e2e`, `npm run test:cov`, `npm run build`. Front : `npm run check`, `npm run test:guards`, `npm run build`. Le lint API applique des corrections automatiquement. Ne pas annoncer de couverture ni de réussite sans exécution.
