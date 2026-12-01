---
perishability_id: PER-0119

stability: perissable
acte: comprendre
cognitive_level: L2
perturbation_modes: [defaut_cache, preuve_partielle]
anti_recipe_key: defaut_cache+preuve_partielle
transfer_distance: low
assessment_role: instructional_checkpoint
source_verified_on: "2026-12-01"
freshness_status: "verified_reference"
source_type: primary
source_url: https://docs.npmjs.com/cli/v10/commands/npm-ci/
review_interval: "3 mois"
review_due: "2027-03-01"
source_scope: "Documentation officielle npm CLI v10 pour npm install, npm ci, package.json et npm audit ; documentation officielle Zod pour safeParse ; documentation officielle pnpm et Bun pour leurs lockfiles et installations reproductibles ; archive Node.js 22.23.5 utilisée comme runtime de référence de cette édition AF. Les commandes et le scénario Zod sont conçus pour ce périmètre. Cette revue ne certifie pas toutes les versions de gestionnaires, tous les systèmes d'exploitation, ni chaque dépendance disponible dans les registres."
provenance_note: "V6.5, 2026-12-01 : revue ciblée de la leçon, de ses responsabilités dans Getting Started, des références officielles et de la cohérence avec 02-install.md, 05-git_101.md, 07-devsec_perso.md et 08-PACKAGE_JSON_README.md. La syntaxe JavaScript a été contrôlée ; l'installation réelle de Zod et l'exécution du scénario n'ont pas pu être achevées dans l'environnement de revue, car l'accès au registre npm a expiré. Ne pas interpréter cette revue comme une exécution du laboratoire ni comme une validation multi-plateforme indépendante."
canonical_resource: null
source_access_status: "SOURCE_PUBLISHER_AND_CONTENT_SCOPE_RETRIEVED_OR_CORROBORATED_2026-12-01"
claim_alignment_status: "OFFICIAL_SOURCE_IDENTITY_AND_CONCEPT_SCOPE_CONFIRMED_2026-12-01"
source_review_status: "SCOPED_REFERENCE_REVIEW_COMPLETE_2026-12-01"
claim_reviewed_on: "2026-12-01"
---

# 05 : Package managers : installer des dépendances sans perdre le contrôle

Temps de lecture : environ 12 à 15 min. Temps de pratique : environ 15 à 20 min.

Un projet logiciel utilise rarement uniquement du code écrit par son équipe. Il dépend aussi de bibliothèques externes. Un **package manager** (gestionnaire de paquets) les déclare, les récupère, résout leurs versions et prépare leur installation.

Le but n'est pas d'installer dix outils. Tu vas comprendre le mécanisme avec **npm**, le gestionnaire fourni avec Node.js, puis reconnaître les différences avec pnpm et Bun.

> **Contexte Kintana :** un worker (petit processus chargé d'un travail précis) doit vérifier sa configuration avant de commencer à traiter les événements reçus. Une bibliothèque de validation peut l'aider, mais l'équipe doit savoir exactement quelle dépendance a été ajoutée et comment la réinstaller sur une autre machine.

## Quand ouvrir cette ressource ?

Cette fiche est une référence à consulter **avant une activité qui demande d'installer ou de mettre à jour une dépendance**. Elle n'est pas nécessaire pour exécuter le premier fichier JavaScript de `03-day_one.md` et ne bloque pas la sortie du noyau de démarrage.

### Priorité et profondeur attendue

| Sujet | Priorité maintenant | Profondeur attendue |
|---|---|---|
| Ajouter, retirer et utiliser une dépendance avec npm | **P2 - Important à savoir appliquer**, lorsqu'une activité en a besoin | Appliquer avec guide |
| Distinguer `dependencies` et `devDependencies` | **P2 - Important à savoir appliquer** | Expliquer et appliquer avec guide |
| Comprendre et conserver le lockfile | **P2 - Important à savoir appliquer** | Expliquer et appliquer avec guide |
| Refaire une installation avec `npm ci` | **P2 - Important à savoir appliquer** | Appliquer avec guide |
| SemVer, dépendances transitives et scripts d'installation | **P3 - À comprendre et reconnaître** | Expliquer les grandes règles et les risques principaux |
| pnpm et Bun | **P3 - À comprendre et reconnaître** | Identifier le gestionnaire et le lockfile d'un projet |
| Workspaces, overrides et résolution avancée | **P4 - Complémentaire ou différé** | Reporter jusqu'à un projet qui les utilise |

**Importance pour le GOD OBJECTIF (cap professionnel visé à long terme) : fondamentale.** Un ingénieur doit savoir maîtriser les dépendances, comprendre les changements de versions et rendre une installation reproductible.

**Priorité dans Getting Started : différée tant qu'aucune activité ne demande de dépendance.** Lorsqu'une activité en exige une, le noyau de cette fiche devient une compétence P2 à appliquer avec guide. Ces repères pédagogiques ne créent aucune gate supplémentaire et ne remplacent pas les statuts officiels du dépôt.

**Prérequis :** savoir ouvrir un terminal, naviguer dans un dossier et exécuter `node -v`. Suis le runtime indiqué dans `02-install.md` et par le `.nvmrc` du dépôt AF. Si Node.js ou npm n'est pas reconnu, corrige d'abord l'installation ; n'essaie pas de contourner le problème en installant un second runtime.

**À reporter :** migration de gestionnaire, workspaces, résolution complexe de dépendances, publication de paquets et optimisation avancée du cache.

## 1. Ce qu'un package manager fait vraiment

Un gestionnaire de paquets a trois responsabilités liées :

1. **Résoudre les dépendances :** trouver des versions compatibles entre les bibliothèques demandées par le projet et celles dont elles dépendent.
2. **Récupérer les paquets :** télécharger leurs métadonnées et leurs fichiers depuis un registre (serveur qui héberge les paquets), généralement le registre npm public ou un registre privé configuré par l'équipe.
3. **Préparer l'installation :** organiser les paquets pour que le projet puisse les importer ou les utiliser. Certains paquets déclarent aussi des scripts exécutés pendant leur installation.

Une dépendance peut en apporter d'autres :

```text
Ton application
    |
    +--> zod
    |
    +--> autre-bibliotheque
              |
              +--> dependance-transitive
```

- Une **dépendance directe** est déclarée parce que ton projet l'utilise.
- Une **dépendance transitive** est requise par une autre dépendance. Tu ne l'as pas forcément déclarée toi-même.

Le gestionnaire doit trouver un ensemble de versions qui fonctionne ensemble. Il ne fait pas que télécharger un fichier ZIP.

## 2. Les quatre éléments à ne pas confondre

| Élément | Rôle | À retenir |
|---|---|---|
| `package.json` | Manifeste du projet : nom, scripts et dépendances déclarées | Décrit ce que le projet demande |
| `package-lock.json` | Lockfile npm (fichier qui conserve la résolution précise des dépendances) | Décrit les versions résolues par npm pour cette installation |
| `node_modules/` | Dossier où npm place les paquets installés | Contient les fichiers utilisés localement par le projet |
| Registre npm | Service qui distribue les paquets et leurs métadonnées | Source distante, pas une preuve que chaque paquet est sûr |

### `dependencies` ou `devDependencies` ?

- `dependencies` contient les paquets dont l'application a besoin pour fonctionner dans son environnement d'exécution.
- `devDependencies` contient les outils utiles pour développer, tester, vérifier ou construire le projet, mais qui ne sont pas nécessaires à son fonctionnement normal en production.

Exemples : une bibliothèque utilisée pour valider une configuration au démarrage est généralement une `dependency`. Un outil de test utilisé uniquement pendant le développement est généralement une `devDependency`.

Ne classe pas une dépendance selon son nom ou sa popularité : demande-toi **si le logiciel en a besoin lorsqu'il fonctionne réellement**.

### Le lockfile n'est pas un deuxième `package.json`

`package.json` peut demander une plage de versions. Le lockfile conserve la résolution choisie par le gestionnaire, y compris les dépendances transitives et leurs versions résolues.

```text
package.json       -> ce que le projet accepte et déclare
package-lock.json  -> la résolution précise retenue par npm
node_modules/      -> les paquets installés sur cette machine
```

Règles à retenir :

- **Committe le lockfile** avec le projet : il fait partie de la définition de l'installation.
- **Ne committe pas `node_modules/`** : ce dossier est régénéré par le gestionnaire.
- **Ne supprime pas le lockfile pour “réparer” une installation** sans comprendre le problème : tu peux déclencher une nouvelle résolution de versions.
- Un lockfile améliore la reproductibilité, mais ne garantit pas à lui seul que tous les environnements seront identiques. Le runtime, le système, l'architecture, la configuration et les scripts d'installation peuvent aussi compter.

Pour revoir le rôle de `package.json`, consulte [`08-PACKAGE_JSON_README.md`](08-PACKAGE_JSON_README.md). Pour savoir ce qui doit ou non être enregistré dans Git, consulte [`05-git_101.md`](05-git_101.md).

## 3. Le parcours de base avec npm

**Reste dans un dossier d'exercice neuf.** Ne lance pas ces commandes à la racine d'un projet existant, dans le dépôt AF ou dans un dossier contenant déjà le travail d'une équipe.

Vérifie d'abord les versions :

```bash
node -v
npm -v
```

La version de Node demandée par AF est celle déclarée dans son `.nvmrc` et expliquée dans `02-install.md`. La version de npm dépend du runtime installé. Si les versions ne correspondent pas à l'activité, règle l'environnement avant de continuer.

### Étape A : créer un dossier de pratique

Choisis **un seul** parcours adapté à ton terminal.

**Windows / PowerShell :**

```powershell
New-Item -ItemType Directory -Path "$HOME\af-package-lab"
Set-Location "$HOME\af-package-lab"
Get-Location
```

**macOS / Linux / Bash / zsh :**

```bash
mkdir "$HOME/af-package-lab"
cd "$HOME/af-package-lab"
pwd
```

Ces commandes supposent que `af-package-lab` n'existe pas encore. Si le terminal indique que le dossier existe déjà, ne l'écrase pas : choisis un nouveau nom de dossier, puis adapte le chemin des commandes suivantes.

### Étape B : créer le manifeste npm

```bash
npm init -y
```

`npm init -y` crée un `package.json` avec des valeurs par défaut. L'option `-y` évite de répondre à chaque question. Ce fichier est le point de départ du projet, pas une installation de dépendances.

Le projet de pratique utilisera les modules JavaScript modernes et un script nommé `check` :

```bash
npm pkg set type=module
npm pkg set "scripts.check=node check-config.js"
```

`npm pkg set` modifie le `package.json` sans te demander de réécrire tout le fichier. La commande `check` lancera le fichier `check-config.js` que tu vas créer.

### Étape C : ajouter une dépendance utilisée par l'application

On utilise **Zod** (bibliothèque qui vérifie si une donnée respecte une structure définie) pour contrôler le nom du worker Kintana avant son démarrage.

```bash
npm install zod
```

Cette commande :

- ajoute `zod` dans `dependencies` de `package.json` ;
- résout et récupère Zod ainsi que ses dépendances éventuelles ;
- crée ou met à jour `package-lock.json` ;
- installe les paquets dans `node_modules/`.

Le code de l'application utilise cette bibliothèque pendant son exécution : `dependencies` est donc le bon emplacement.

### Étape D : créer le contrôle de configuration

Dans ton éditeur, ouvre le dossier `af-package-lab`, crée un fichier `check-config.js` et colle exactement ce code :

```js
import { z } from "zod";

const ServiceConfigSchema = z.object({
  name: z.string().min(1),
});

const input = {
  name: "kintana-event-worker",
};

const result = ServiceConfigSchema.safeParse(input);

if (!result.success) {
  console.error("Configuration invalide :");
  console.error(result.error.issues);
  process.exitCode = 1;
} else {
  console.log(`Configuration valide pour ${result.data.name}.`);
}
```

Ce code définit une règle : `name` doit être une chaîne de caractères non vide.

- `z.object(...)` décrit la forme attendue de l'objet.
- `z.string()` exige une chaîne de caractères.
- `.min(1)` refuse une chaîne vide.
- `safeParse(...)` vérifie la donnée et renvoie un résultat contrôlable, au lieu de faire planter le programme avec une exception non gérée.
- `process.exitCode = 1` indique au terminal que le contrôle a échoué.

### Étape E : exécuter le script

```bash
npm run check
```

Résultat attendu pour l'entrée fournie :

```text
Configuration valide pour kintana-event-worker.
```

Si tu vois `Missing script: "check"`, vérifie que tu es dans le dossier contenant `package.json`, puis relance la commande de l'étape B.

Si tu vois `Cannot find package 'zod'`, vérifie que tu es dans le bon dossier, puis contrôle l'installation avec `npm ls zod`. N'installe pas une seconde copie globale pour contourner le problème.

### Étape F : vérifier le cas invalide

Dans `check-config.js`, remplace temporairement :

```js
name: "kintana-event-worker",
```

par :

```js
name: 42,
```

Relance :

```bash
npm run check
```

Le résultat doit maintenant indiquer une erreur de validation : le nombre `42` ne respecte pas la règle `z.string()`. Le processus doit se terminer avec un code de sortie différent de zéro. C'est volontaire : un système automatisé peut ainsi détecter que la configuration n'est pas acceptable.

**Remets ensuite la valeur valide** `"kintana-event-worker"` et vérifie une dernière fois avec `npm run check`.

Tu viens de vérifier deux chemins : configuration acceptée et configuration rejetée. Le contrôle est utile parce qu'il bloque une mauvaise configuration avant que le worker commence à traiter des événements.

## 4. Réinstaller à partir du lockfile

Une autre personne récupère le projet. Elle ne doit pas deviner quelles versions installer ni choisir une bibliothèque à la main.

Avec npm, la séquence courante est :

```bash
npm install
npm ci
```

Ces commandes ne font pas la même chose :

| Commande | Rôle | Quand l'utiliser |
|---|---|---|
| `npm install` | Installe les dépendances déclarées et peut mettre à jour le lockfile si le manifeste ou la résolution l'exige | En développement, notamment après un changement volontaire de dépendance |
| `npm ci` | Repart du lockfile existant et installe l'arbre qui y est enregistré | Pour une installation propre et dans une CI (intégration continue) |

**Dans notre dossier jetable**, exécute maintenant :

```bash
npm ci
npm run check
```

`npm ci` exige un `package-lock.json` cohérent avec `package.json`. Il supprime le `node_modules/` existant avant de réinstaller et ne réécrit pas `package.json` ni `package-lock.json`. Si le manifeste et le lockfile ne correspondent pas, il échoue au lieu de choisir silencieusement une nouvelle résolution.

Attention : `npm ci` supprime le `node_modules/` du projet courant avant de le recréer. Ne le lance pas dans un dossier choisi au hasard ; vérifie toujours le chemin et le projet concernés.

En CI, utilise le mode propre adapté au gestionnaire du projet :

- npm : `npm ci` ;
- pnpm : `pnpm install --frozen-lockfile` ;
- Bun : `bun install --frozen-lockfile`.

N'applique pas une commande npm à un projet pnpm ou Bun. Le gestionnaire et son lockfile doivent rester cohérents.

## 5. npm, pnpm et Bun : reconnaître le gestionnaire du projet

Tu n'as pas besoin d'installer les trois. Ouvre d'abord le `README`, les scripts d'intégration continue et le manifeste du projet pour voir quel outil l'équipe a choisi.

| Gestionnaire | Lockfile habituel | Ajouter une dépendance | Installation verrouillée |
|---|---|---|---|
| npm | `package-lock.json` | `npm install nom-du-paquet` | `npm ci` |
| pnpm | `pnpm-lock.yaml` | `pnpm add nom-du-paquet` | `pnpm install --frozen-lockfile` |
| Bun | `bun.lock` | `bun add nom-du-paquet` | `bun install --frozen-lockfile` |

Règle simple : **un projet, un gestionnaire de référence et son lockfile**. Ne crée pas un deuxième lockfile « pour essayer » sans décision explicite de migration. Un changement de gestionnaire doit être planifié, testé et documenté ; il ne se résume pas à remplacer le nom de la commande.

### Pourquoi pnpm et Bun ne sont pas simplement des alias de npm

Ils remplissent le même besoin général, mais leur organisation du stockage, leur résolution, leurs options et leurs comportements peuvent différer. Par exemple, pnpm utilise un magasin de paquets partagé et une structure de liens ; cette structure peut révéler une dépendance que le projet utilise sans l'avoir déclarée correctement.

Bun fournit aussi un runtime JavaScript et d'autres outils, en plus de son gestionnaire de paquets. Changer pour Bun peut donc modifier davantage de choses qu'une simple étape d'installation.

**Ne choisis pas un outil à partir d'une promesse générale de vitesse ou d'économie de disque.** Mesure-le sur le projet concerné et respecte d'abord l'outil déjà adopté par le dépôt.

## 6. Versions : lire une plage sans la confondre avec une version installée

Dans `package.json`, une dépendance peut être déclarée avec une plage SemVer (règles de numérotation et de compatibilité des versions).

```json
{
  "dependencies": {
    "exemple": "^1.4.2"
  }
}
```

Repères fréquents pour une version stable supérieure ou égale à `1.0.0` :

- `^1.4.2` accepte les versions compatibles à partir de `1.4.2` et avant `2.0.0`.
- `~1.4.2` accepte les versions à partir de `1.4.2` et avant `1.5.0`.
- `1.4.2` demande précisément cette version.

La règle `^` est plus subtile pour les versions `0.x` : ne transpose pas mécaniquement l'exemple ci-dessus à toutes les bibliothèques. Lorsqu'une précision compte, consulte la documentation SemVer et la plage réellement déclarée.

Le numéro dans `package.json` exprime ce que le projet accepte. Le lockfile enregistre la résolution concrète retenue. C'est pour cela qu'il faut examiner les deux lors d'une mise à jour.

## 7. Sécurité : installer du code, c'est aussi lui faire confiance

Un paquet externe n'est pas automatiquement sûr parce qu'il est populaire ou présent dans le registre.

Certains paquets déclarent des **scripts de cycle de vie** (commandes lancées à certaines étapes de l'installation ou de la préparation). Ces scripts peuvent exécuter du code sur ta machine. Une installation est donc une action qui mérite un minimum de vérification.

Avant d'ajouter une dépendance dans un vrai projet :

1. vérifie le nom exact du paquet et sa source ; les noms proches peuvent être trompeurs ;
2. vérifie pourquoi le projet en a besoin et si une fonctionnalité déjà présente suffit ;
3. regarde sa documentation, son activité, ses scripts et ses dépendances lorsque le contexte le justifie ;
4. relis le changement du `package.json` et du lockfile ;
5. exécute les tests du projet après l'installation ou la mise à jour.

Tu peux consulter les avis de sécurité connus avec :

```bash
npm audit
```

`npm audit` compare l'arbre des dépendances à des avis publiés par le registre configuré. Il peut signaler une vulnérabilité connue ; il ne prouve pas qu'un paquet est sûr et ne détecte pas toutes les formes de code malveillant.

Ne lance pas automatiquement :

```bash
npm audit fix --force
```

`npm audit fix` peut modifier les versions installées et le lockfile. L'option `--force` peut autoriser des changements hors des plages déclarées, y compris des versions majeures susceptibles de casser le projet. Lis le rapport, examine le diff, consulte les notes de migration et lance les tests avant de retenir une correction.

Pour approfondir la protection des secrets et de l'environnement, consulte [`07-devsec_perso.md`](07-devsec_perso.md). Cette fiche explique le minimum utile ; elle ne remplace pas une revue de sécurité des dépendances.

## 8. Diagnostic : les premiers réflexes

| Symptôme | Première vérification | Ce qu'il ne faut pas faire tout de suite |
|---|---|---|
| `npm` ou `node` n'est pas reconnu | Vérifier `node -v`, `npm -v` et reprendre `02-install.md` | Installer plusieurs runtimes au hasard |
| `package.json` est introuvable | Vérifier le dossier courant avec `pwd` ou `Get-Location` | Créer un deuxième projet dans le mauvais dossier |
| `Cannot find package ...` | Vérifier le nom, le dossier courant et `npm ls nom-du-paquet` | Installer le paquet globalement sans comprendre le projet |
| `Missing script: "check"` | Vérifier `scripts.check` dans `package.json` | Inventer une autre commande ou renommer tous les scripts |
| `npm ci` refuse le lockfile | Lire l'erreur et comparer le manifeste au lockfile | Supprimer le lockfile pour faire disparaître l'erreur |
| Une mise à jour casse l'application | Relire le diff, la version résolue et les changements incompatibles | Lancer `npm update` ou `npm audit fix --force` à l'aveugle |

Le bon réflexe est toujours le même : **observer le dossier, lire le message complet, vérifier le manifeste et le lockfile, puis choisir une action ciblée**.

## 9. Preuve de compréhension

Tu n'as pas besoin de cloner Kintana, de publier un paquet, de migrer vers pnpm ou de produire un dossier de livraison pour terminer cette fiche.

À partir du labo local, vérifie que tu sais :

- montrer dans `package.json` que Zod est déclaré dans `dependencies` ;
- retrouver `package-lock.json` et expliquer ce qu'il conserve ;
- montrer que `node_modules/` contient les paquets installés ;
- exécuter `npm run check` avec une configuration valide ;
- provoquer le rejet d'une configuration invalide, puis revenir au cas valide ;
- expliquer pourquoi `npm ci` a besoin du lockfile et ce qu'il remplace.

**Preuve observable :** le résultat de `npm run check` pour le cas valide, le résultat du cas invalide et le retour final au cas valide après `npm ci`. Tu peux simplement noter ces résultats ; aucune capture, aucun dépôt distant et aucun livrable métier ne sont requis.

Si une commande n'a pas été exécutée sur ta machine, écris-le. Une procédure lue ou simulée n'est pas une preuve d'exécution.

## Ancrage produit / terrain : Kintana

Dans [Kintana](../../06-ANNEXES-TRANSVERSES/77-FIL-ROUGE-KINTANA/README.md), un worker d'ingestion doit refuser une configuration invalide avant de consommer des événements. Zod illustre une façon de formaliser cette règle ; le choix d'une bibliothèque, sa version et son emplacement dans `dependencies` doivent rester justifiés par le besoin réel.

Cet ancrage est un contexte pédagogique. **Il ne demande pas d'installer Kintana, de cloner son dépôt, de créer un `SETUP.md` ou de produire une mission supplémentaire.** Les missions d'environnement et de sécurité restent dans leurs ressources respectives.

## Repères de décision

- **Pourquoi :** les dépendances évitent de réécrire des capacités déjà disponibles ; le manifeste et le lockfile rendent leur choix visible et leur installation plus reproductible.
- **Quand l'utiliser :** lorsqu'un projet ou une activité a besoin d'une bibliothèque, d'un outil de test ou d'un outil de construction.
- **Quand l'éviter :** lorsqu'une fonction native suffit, lorsqu'un paquet n'a pas de justification claire ou lorsqu'un projet possède déjà un gestionnaire de référence.
- **Limites :** un lockfile ne garantit ni l'absence de vulnérabilité, ni un comportement identique sur tous les systèmes, ni la qualité du code téléchargé.

## À retenir

1. `package.json` déclare les dépendances ; le lockfile conserve la résolution ; `node_modules/` contient l'installation locale.
2. `dependencies` sert à l'exécution de l'application ; `devDependencies` sert aux outils de développement et de vérification.
3. Ajoute une dépendance avec le gestionnaire déjà choisi par le projet.
4. Conserve le lockfile dans Git et ne committe pas `node_modules/`.
5. `npm ci` réinstalle depuis un lockfile cohérent ; il supprime d'abord le `node_modules/` existant.
6. Une installation peut exécuter des scripts de paquets : vérifie ce que tu ajoutes et ne traite pas `npm audit` comme une garantie de sécurité.

## Sources officielles consultées le 1er décembre 2026

- [Node.js 22.23.5 : archive et runtime de référence de cette édition AF](https://nodejs.org/en/download/archive/v22.23.5)
- [npm CLI v10 : `npm install`](https://docs.npmjs.com/cli/v10/commands/npm-install/)
- [npm CLI v10 : `npm ci`](https://docs.npmjs.com/cli/v10/commands/npm-ci/)
- [npm CLI v10 : `npm init`](https://docs.npmjs.com/cli/v10/commands/npm-init/)
- [npm : `package.json`, scripts et dépendances](https://docs.npmjs.com/cli/v10/configuring-npm/package-json/)
- [npm CLI v10 : `npm audit`](https://docs.npmjs.com/cli/v10/commands/npm-audit/)
- [Zod : utilisation de base et `safeParse`](https://zod.dev/basics)
- [Semantic Versioning : spécification SemVer](https://semver.org/)
- [pnpm : installation et lockfile](https://pnpm.io/cli/install)
- [Bun : format du lockfile](https://bun.sh/docs/pm/lockfile)
- [Bun : commande d'installation](https://bun.sh/docs/pm/cli/install)
