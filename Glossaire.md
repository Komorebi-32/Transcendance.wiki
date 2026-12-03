[[English|Glossary]] · **Français** (traduction : la version anglaise fait foi)

# Glossaire

Les mots de notre stack, en langage simple et par ordre alphabétique. Ajoute un terme quand tu as dû le chercher : quelqu'un d'autre en aura besoin aussi.

### API REST

Un style d'API web où les URL désignent des ressources et où les méthodes HTTP disent quoi en faire : `GET /api/users/42` lit l'utilisateur 42, `POST /api/users` en crée un, `PATCH` modifie et `DELETE` supprime. Les données circulent en JSON. Notre API répond sous `/api`.

### CommonJS et ESM

Deux façons pour des fichiers JavaScript de se charger entre eux. **ESM** utilise `import`/`export` et c'est le standard moderne : l'app web l'utilise. **CommonJS** utilise `require()`/`module.exports` : l'API l'utilise, comme NestJS le fait d'habitude. On écrit toujours `import` en TypeScript, et ce sont les réglages du compilateur qui décident du format produit. `@ft/shared` est buildé dans les deux formats, pour que les deux apps puissent le charger. Voir le [§2 de la base de la plateforme](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/platform/base-overview.fr.md#2-configuration-de-typescript).

### Contrat

Ce qu'une partie du projet promet à une autre : la forme d'une réponse d'API, une route, un événement WebSocket, une table partagée de la base. Les types et schémas partagés vivent dans `@ft/shared`, où chaque export est un contrat. En changer un touche un autre groupe : voir le [§3.2 de CONTRIBUTING](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.fr.md#32-types).

### Controller (NestJS)

Une classe qui répond aux requêtes HTTP. `@Controller('health')` sur la classe et `@Get()` sur une méthode font répondre cette méthode à `GET /api/health` (`main.ts` ajoute `/api` à chaque route). Un controller ne gère que la partie HTTP, et laisse le vrai travail à un provider.

### Corepack

Un outil livré avec Node 22. `corepack enable` installe la version exacte de pnpm fixée dans le `package.json` racine (`"packageManager"`), pour que tout le monde utilise le même pnpm. Node 25 et plus ne l'incluent plus : une raison de plus de lancer `nvm use` d'abord.

### Décorateur

Une étiquette `@Quelquechose(...)` sur une classe, une méthode ou un paramètre. Elle n'exécute pas ta logique : elle décrit le code à un framework. NestJS lit les décorateurs au démarrage pour savoir quelle classe est un controller, quelle méthode répond à quelle route, etc.

### Fiche de décision

Un court fichier dans [`documentation/decisions/`](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/README.fr.md) qui explique un choix technique : contexte, décision, pourquoi, conséquences. Lis les fiches existantes avant de rouvrir un débat, et écris-en une quand l'équipe en tranche un nouveau.

### Injection de dépendances

NestJS crée lui-même les providers et donne à chaque classe ceux que son constructeur demande. Tu écris `constructor(private readonly users: UsersService) {}` et tu n'appelles jamais `new UsersService()`. Importe les classes injectées avec un `import` normal, pas avec `import type` : les imports de type seul disparaissent à la compilation, et NestJS a besoin de la vraie classe pendant que l'app tourne.

### Lockfile

`pnpm-lock.yaml` : la version exacte de chaque dépendance, pour que tout le monde et la CI installent la même chose. pnpm l'écrit ; ne le modifie jamais à la main. Commite-le chaque fois qu'il change.

### Module (NestJS)

Une classe marquée `@Module({...})` qui regroupe une fonctionnalité : ses controllers, ses providers, les modules qu'elle importe et les providers qu'elle partage. `AppModule` est la racine : NestJS part de lui et suit les `imports` pour trouver tout le reste. Un controller qu'aucun module accessible depuis `AppModule` ne liste n'existe pas, et ses routes renvoient 404. Chaque groupe possède un module de fonctionnalité : A System, B Identity, C Social, D Content. À ne pas confondre avec un module JavaScript, qui est juste un fichier avec des `import`/`export`.

### Monorepo

Un seul dépôt git pour plusieurs packages. Le nôtre contient l'API, l'app web et le package partagé, donc un changement de contrat et le code qui l'utilise arrivent dans la même pull request. Voir la [décision 0001](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/0001-monorepo-pnpm-typescript.fr.md).

### nvm

Node Version Manager : installe plusieurs versions de Node.js côte à côte et passe de l'une à l'autre. Lance `nvm use` dans le dépôt : il lit `.nvmrc` et passe à Node 22.

### ORM

Object-Relational Mapping : une bibliothèque qui relie les tables de la base à des objets dans le code. Une table devient un modèle (`users` → `User`), une ligne devient un objet, une colonne devient un champ, et on écrit les requêtes en code plutôt qu'en SQL à la main. Nous utilisons Prisma : voir la [décision 0002](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/0002-orm-prisma.fr.md).

### Package

Un dossier avec un `package.json`, qui donne son nom, ses dépendances, ses scripts (`dev`, `build`…) et ce qu'il exporte. Les nôtres sont `@ft/api` (NestJS, dans `apps/api`), `@ft/web` (React, dans `apps/web`) et `@ft/shared` (types et schémas Zod, dans `packages/shared`). Les deux apps ne s'importent jamais entre elles : elles partagent seulement `@ft/shared`.

### pnpm

Le gestionnaire de paquets que nous utilisons à la place de npm : il installe les dépendances et relie nos packages entre eux. Il est rapide (chaque bibliothèque est stockée une seule fois sur ton disque), strict (un package ne peut importer que ce qu'il déclare) et fait pour les monorepos. Ne lance jamais `npm install` ici : ça créerait un deuxième lockfile.

### Provider (NestJS)

Une classe qui contient de la logique : requêtes à la base, règles métier, appels à d'autres services. On l'appelle d'habitude un service (`UsersService`). NestJS la crée et la donne aux classes qui en ont besoin (voir Injection de dépendances). Les controllers restent légers et appellent les providers.

### PWA

Progressive Web App : un site qui peut s'installer sur un téléphone ou un ordinateur comme une app, et continuer à marcher hors ligne. Il lui faut un manifest (nom, icônes) et un service worker (un script qui met des fichiers en cache).

### Squash merge

La seule méthode de merge activée sur notre dépôt : tous les commits d'une pull request deviennent un seul commit sur `main`. Commite aussi souvent que tu veux sur ta branche, puisque `main` ne reçoit qu'un commit par pull request. Voir le [§4.3 de CONTRIBUTING](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.fr.md#43-merger).

### SSR

Server-Side Rendering : le serveur construit le HTML complet d'une page et l'envoie prêt à afficher, au lieu que le navigateur le construise en JavaScript. Les pages s'affichent plus vite et les moteurs de recherche les lisent mieux. Notre app web ne l'utilise pas : Vite construit une application monopage qui s'affiche dans le navigateur.

### WebSocket

Une connexion qui reste ouverte entre le navigateur et le serveur, pour que chacun puisse envoyer un message à tout moment. HTTP, c'est comme envoyer des lettres : le navigateur demande et le serveur répond. Un WebSocket, c'est comme une ligne téléphonique ouverte. Nous l'utilisons pour les mises à jour en direct : présence, chat, notifications.

### Workspace (pnpm)

Tout le dépôt, tel que déclaré dans `pnpm-workspace.yaml` (`apps/*` et `packages/*`). pnpm installe tous les packages du workspace d'un coup et les relie entre eux : `"@ft/shared": "workspace:*"` dans un `package.json` veut dire « utilise la copie de ce dépôt, ne la télécharge jamais ». npm et Yarn appellent chaque package « un workspace », d'où la confusion entre les deux mots.

### Zod

Une bibliothèque de validation. Un **schéma** Zod est un objet normal qui décrit la forme de certaines données et la vérifie pendant que l'app tourne : `schema.parse(data)` renvoie les données ou lève une erreur, et `schema.safeParse(data)` renvoie `{ success, data }` ou `{ success, error }`. Les types TypeScript disparaissent à la compilation, donc ils ne peuvent pas vérifier des données qui arrivent du réseau ; les schémas, si. `z.infer<typeof Schema>` transforme un schéma en type TypeScript, pour que chaque forme ne soit écrite qu'une fois. Exemple : [`health.ts`](https://github.com/Komorebi-32/Transcendance/blob/main/packages/shared/src/health.ts).
