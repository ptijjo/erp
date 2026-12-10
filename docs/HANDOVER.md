# Passation, exploitation et risques

## Priorités avant remise

1. Valider le démarrage sur un clone vierge selon README ; vérifier npm ci et la compatibilité Node/npm (Dockerfiles Node 22.22, front déclare npm 12.0.1).
2. Corriger la configuration des ports : exemples actuels API 3001, CORS 5173, front API 8686, Docker front 3005, npm start front 3011. Le guide choisit 3000/3001 en local, sans changer les ports de production.
3. Corriger `/health` : le contrôleur appelle BASE_URL/health, potentiellement lui-même. Préférer des checks directs PostgreSQL/Redis et une route de liveness sans récursion. Les Dockerfiles testent actuellement `/` et acceptent tout statut inférieur à 500 ; renforcer les checks.
4. Corriger la priorité de DATABASE_URL dans Prisma avant de lancer l'API du Compose. Configurer REDIS_HOST=redis et DATABASE_URL avec db en réseau Docker ; ne pas réutiliser les valeurs localhost. Le Compose n'inclut pas le front et publie DB/Redis/pgAdmin : ne pas exposer ces ports publiquement.
5. Vérifier que les fichiers .env réels et secrets ne figurent ni dans les fichiers suivis ni dans l'historique Git ; révoquer tout secret exposé. Vérifier la visibilité publique du dépôt avec le client. Les package.json déclarent des applications privées, l'API UNLICENSED : ne pas présumer d'une licence open source.
6. Exécuter tests, couverture, build, contrôle des types et audit des dépendances. Les tests E2E comportent des mocks : ajouter des validations avec PostgreSQL réel et RLS actif, sous le rôle runtime réel (pas superuser/propriétaire exempté).
7. Vérifier les valeurs de seed au démarrage et leurs effets sur les rôles existants. Ne pas supposer que changer SEED_ADMIN_PASSWORD réinitialise un compte existant.

## Déploiement

Les Dockerfiles sont séparés. API : build Nest et génération Prisma, puis entrypoint `prisma migrate deploy` avant lancement ; seed au démarrage Nest. Front : build Next avec NEXT_PUBLIC_* en arguments, serveur sur 3005. API Docker expose 3000 par défaut, surcharge possible. Les paramètres Coolify réellement déployés ne sont pas accessibles dans le dépôt : relever les domaines, ports, réseaux, variables, volumes et branche de déploiement. Sauvegarder la DB avant migration ; prévoir une restauration testée et un rollback compatible avec le schéma. Redis et R2 ont leurs propres besoins de conservation.

Cron : workflow `.github/workflows/cron-leave-renewal.yml`, renouvellement des congés le 1er mai à 06:00 UTC ; vérifier secrets ERP_API_URL/ERP_CRON_SECRET et la dernière exécution. Ne pas déclencher sur production pour un simple test. Voir docs/cron-jobs.md.

## Recette de reprise

- [ ] Clone propre, installation, migrations et seed sur DB locale vierge.
- [ ] Connexion admin, premier login, déconnexion, expiration et rotation de session.
- [ ] Création de deux filiales de test et vérification des accès croisés interdits (API directe comprise).
- [ ] Catalogue, stocks, commande/transfert, budget, vente et clôture de caisse : vérifier cohérence des montants et mouvements.
- [ ] RH : employés, contrats, congés, planning ; vérifier périmètres et confidentialité.
- [ ] Messagerie/SSE, notifications, pièces jointes privées et photos avec stockage de test.
- [ ] Tests unitaires/E2E, build front/API, couverture enregistrée.
- [ ] Sauvegarde/restauration testée, déploiement staging, validation métier.

## Informations à compléter par le développeur sortant

| Information | À renseigner |
|---|---|
| Version réellement en production / SHA | Non vérifié |
| Fonctionnalités validées par le client | Non communiqué |
| Bugs connus, travaux en cours et priorités | Non communiqué |
| Hébergeur, domaines, Coolify, sauvegardes | À transmettre séparément |
| Propriétaire DB, Redis, R2, SMTP, DNS et GitHub | À identifier |
| Contacts métier et procédure incident | À identifier |

Attribuer des comptes nominatifs et les droits minimaux. Si le client doit devenir propriétaire, transférer le dépôt à son organisation GitHub après accord, plutôt que partager un compte personnel. Sinon inviter le développeur comme collaborateur. Transmettre les secrets via coffre sécurisé, puis révoquer les anciens accès après validation. Ne jamais inclure de données RH ou financières réelles dans les fixtures.

## Limites de cette documentation

Audit statique partiel de la branche main : arborescence, manifests, modèles env, bootstrap, configuration Prisma, Docker, Redis, seeder (extrait), client Axios, cookies et docs existantes. Aucun test/build exécuté, aucun audit exhaustif des contrôleurs, règles métier, historique Git ou déploiement. Les modèles env proposés sont des candidats à valider, pas une garantie d'exhaustivité. Aucun fichier du dépôt distant n'a été modifié.
