# Architecture

Monorepo avec deux applications indépendantes : `api/` (NestJS 11, TypeScript, Prisma 7.8, PostgreSQL 17) et `front/` (Next.js 16 App Router, React 19, TanStack Query/Table, Axios, Tailwind, Zod, React Hook Form). Redis est utilisé notamment pour les sessions et le cache. R2 stocke les photos et pièces jointes ; Sharp traite les images.

```mermaid
flowchart LR
  B[Navigateur] --> F[Next.js]
  B -->|HTTP cookies et SSE| A[NestJS]
  A --> P[Prisma / PostgreSQL]
  A --> R[Redis]
  A --> S[Cloudflare R2]
  A --> M[SMTP facultatif]
  C[GitHub Actions cron] --> A
```

## Backend

`src/main.ts` configure validation globale (transform, whitelist, refus des champs inconnus), Helmet, cookies, CORS avec credentials, Swagger hors production. `src/app.module.ts` assemble les modules. Les contrôleurs exposent les routes, les DTO décrivent les entrées, les services portent les traitements. `src/prisma/` contient le client étendu pour audit et RLS, les contextes et intercepteurs. `prisma/schema.prisma` est la référence des modèles ; `prisma/migrations/` contient leur historique. Ne pas modifier une migration déjà appliquée.

## Cartographie fonctionnelle (présence dans le code, pas certification de fonctionnement)

| Domaine | Modules API | Écrans principaux sous front/src/app/dashboard |
|---|---|---|
| Identité et accès | auth, user, role, permission, casl, login-attempt | utilisateurs, profil, first-login |
| Organisation | organisation, pole, directory | hq/organisations, annuaire |
| Catalogue | category, product, supplier | produits, hq/categories, hq/fournisseurs |
| Logistique | stock, stock-order, stock-movement, stock-transfer | stocks, stocks/mouvements, stocks/transferts |
| Vente | vente, session-caisse | subsidiary/caisse |
| Finance | budget, treasury, accounting | budgets, tresorerie, clotures, comptabilite, comptabilite-generale |
| RH | hr | rh/employes, conges, planning, sanctions, departs, soldes-conges, departements |
| Pilotage | analytics, alerts, actions, strategy | rapports, mes-actions, strategie |
| Communication | messaging, notification, realtime, mail, storage | messages, composants de notifications |
| Autres pôles | production, heritage, legal, marketing, spiritual | production, patrimoine, juridique, marketing, evenements |
| Exploitation | audit, cron, health, seeder | audit |

## Multi-tenant et sécurité

Le schéma et les migrations distinguent MAIN et SUBSIDIARY, avec rattachement parent et migration imposant une maison mère unique. Les rôles peuvent avoir un périmètre organisationnel ; les permissions CASL suivent le format action:Subject. Voir `docs/PERMISSIONS-CASL.md` et confronter à `src/casl/define-ability.ts` et aux seeders, qui sont la référence effective. Les périmètres organisation/pôle et les politiques RLS complètent les droits par rôle. Ne jamais considérer un filtre front comme une autorisation serveur. Vérifier les accès croisés entre deux filiales, y compris écritures, exports et SSE. Les opérations privilégiées de seed utilisent un bypass RLS explicite ; ne pas le généraliser.

L'authentification utilise cookies HttpOnly, SameSite=Lax, Secure en production ; Redis permet la consommation atomique du refresh token. `front/src/lib/api.ts` configure Axios avec credentials et mutualise les refresh sur 401. Le front contient des guards de navigation, `src/proxy.ts`, des helpers de permissions et des contextes de filiale. Vérifier le comportement des cookies avec les domaines réels et HTTPS.

## Frontend

`src/app/` : routes et layouts ; `dashboard/_components` et sous-dossiers `_components` : composants métier ; `src/components/ui` : primitives ; `src/lib` : client API, types, permissions et utilitaires ; `src/providers` : Query et contexte filiale ; `src/hooks` : utilisateur courant et SSE. Les conventions existantes sont dans `.cursor/rules/`, `CLAUDE.md` et `front/AGENTS.md`.
