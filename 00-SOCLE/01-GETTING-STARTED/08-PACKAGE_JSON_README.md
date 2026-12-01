---
perishability_id: PER-0003
stability: perissable
acte: comprendre
cognitive_level: L2
perturbation_modes: [fausse_piste, decision_inversee]
anti_recipe_key: fausse_piste+decision_inversee
transfer_distance: low
assessment_role: instructional_checkpoint
source_verified_on: "2026-12-01"
freshness_status: "scoped_primary_review"
source_type: primary
source_url: "https://docs.npmjs.com/cli/v10/configuring-npm/package-json/"
review_interval: "3 mois"
review_due: "2027-03-01"
source_scope: "Lecture des champs réellement présents dans le package.json du sandbox Getting Started, interprétation des scripts npm, distinction avec le README et conventions Node.js 22.23.5. Les versions et liens de documentation doivent être revérifiés lors d'une mise à jour du runtime AF."
provenance_note: "V7.1, 2026-12-01 : alignement du manifeste sandbox, des exemples engines, du pin documentaire et des liens vers la documentation Node.js 22.23.5. Les commandes de lecture, npm test et npm start ont été exécutées avec Node.js 22.16.0 / npm 10.9.2 ; cet environnement est inférieur au minimum engines du sandbox (22.23.5), donc il ne valide pas la conformité au runtime de référence. Le .nvmrc à la racine du dépôt et l'annexe centrale ne sont pas inclus dans cette archive. Aucune installation de dépendance ni publication n'a été réalisée."
canonical_resource: null
source_access_status: "PRIMARY_DOCUMENTATION_RETRIEVED_2026-12-01"
claim_alignment_status: "SCOPED_CLAIMS_CHECKED_AGAINST_PRIMARY_SOURCES_2026-12-01"
source_review_status: "SCOPED_REVIEW_COMPLETE_RUNTIME_BASELINE_NOT_EXECUTED"
claim_reviewed_on: "2026-12-01"
---

# 08 : Lire `package.json` et `README.md` sans naviguer à l'aveugle

Temps de lecture indicatif : 6 à 8 min.

Tu récupères un dépôt qu'on te demande de lancer. Avant de toucher au code, tu dois répondre à quatre questions : **à quoi sert le projet, de quoi a-t-il besoin, comment démarre-t-il et comment vérifie-t-on qu'il fonctionne ?**

Deux fichiers t'aident, mais ils ne parlent pas le même langage :

- `package.json` décrit le projet pour Node.js, npm et les autres outils (c'est une configuration lisible par machine).
- `README.md` explique le projet à une personne (c'est le mode d'emploi destiné aux humains).

Cette ressource sert à lire ces deux fichiers dans le sandbox AF. Elle ne demande ni nouvelle dépendance, ni compte distant, ni modification du projet.

## 1. Les deux fichiers n'ont pas le même travail

| Fichier        | Question à laquelle il répond                                                     | Exemples de contenu                                                 |
| -------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `package.json` | « Quels réglages et quelles commandes les outils doivent-ils connaître ? »        | Nom, système de modules, scripts, dépendances, versions compatibles |
| `README.md`    | « Pourquoi ce projet existe-t-il et comment une personne peut-elle l'utiliser ? » | Objectif, prérequis, démarrage, tests, configuration, limites       |

**Règle de terrain :** le `README.md` explique les commandes ; `package.json` permet de vérifier qu'elles existent réellement. Si le README annonce `npm run dev`, mais que `dev` n'existe pas dans `scripts`, la documentation et le projet ne sont plus alignés. Il faut corriger l'un ou l'autre, pas inventer une commande.

Un README n'est pas forcément un document très long. Il doit surtout permettre à une personne qui découvre le dépôt de ne pas deviner les étapes importantes.

## 2. Lire le vrai `package.json` du sandbox

Voici le manifeste présent dans ce dossier AF :

```json
{
  "name": "parcours-sandbox",
  "private": true,
  "type": "module",
  "description": "Sandbox minimal pour les exercices du parcours.",
  "scripts": {
    "start": "node index.js",
    "test": "node --test",
    "watch": "node --watch index.js"
  },
  "engines": {
    "node": ">=22.23.5 <23",
    "npm": ">=10"
  }
}
```

Ce fichier est du **JSON** (format de données structuré). JSON ressemble parfois à un objet JavaScript, mais ce n'est pas du JavaScript :

- les noms de propriétés et les chaînes utilisent des guillemets doubles ;
- les valeurs doivent respecter le type attendu (`true`, `false`, nombre, chaîne, tableau ou objet) ;
- les commentaires ne sont pas autorisés ;
- une virgule finale après le dernier élément est interdite.

Une virgule oubliée ou un commentaire ajouté « juste pour expliquer » peut rendre le fichier illisible pour npm. Les explications doivent rester dans le README, pas dans le JSON.

### Les champs présents ici

| Champ            | Ce qu'il signifie                                                                                                            | Ce qu'il ne signifie pas                                                               |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `name`           | Nom du package/projet reconnu par l'écosystème Node et npm.                                                                  | Ce n'est pas le titre complet de la documentation.                                     |
| `private: true`  | npm refuse de publier ce package avec `npm publish`. C'est une barrière contre une publication accidentelle.                 | Cela ne rend pas le dépôt Git privé et ne protège aucun secret.                        |
| `type: "module"` | Node interprète les fichiers `.js` de cette portée comme des modules ECMAScript : ils peuvent utiliser `import` et `export`. | Cela ne convertit pas automatiquement tous les fichiers de tous les dossiers du dépôt. |
| `description`    | Phrase courte qui décrit le projet.                                                                                          | Ce n'est pas une spécification complète du comportement.                               |
| `scripts`        | Noms de commandes que npm peut exécuter.                                                                                     | Ce ne sont pas des fonctions JavaScript appelables directement depuis ton code.        |
| `engines`        | Plages de versions Node.js et npm déclarées comme compatibles avec le projet.                                                | Ce champ n'installe pas Node.js et ne sélectionne pas automatiquement la version.      |

**La portée de `type` :** Node cherche le `package.json` parent le plus proche pour déterminer comment interpréter un fichier `.js`. Dans cette portée, `"type": "module"` active les modules ECMAScript. Les extensions `.mjs` restent ESM et `.cjs` restent CommonJS, quel que soit ce champ.

**À propos de `private` :** ne confonds pas la publication d'un package npm et la visibilité d'un dépôt GitHub ou GitLab. Un dépôt public peut contenir un `package.json` avec `"private": true`. Et un fichier `.env` contenant un vrai secret reste dangereux même si `private` vaut `true`.

## 3. Comprendre les scripts avant de les lancer

Le sandbox déclare trois scripts :

| Commande        | Commande réellement exécutée | À quoi elle sert                                                                 |
| --------------- | ---------------------------- | -------------------------------------------------------------------------------- |
| `npm start`     | `node index.js`              | Démarre le point d'entrée du sandbox.                                            |
| `npm test`      | `node --test`                | Lance le test runner natif de Node.js (outil qui découvre et exécute les tests). |
| `npm run watch` | `node --watch index.js`      | Redémarre le programme surveillé lorsqu'un fichier suivi change.                 |

Pour afficher les scripts disponibles sans modifier le projet :

```bash
npm run
```

`start` et `test` ont des raccourcis npm (`npm start` et `npm test`). `watch` est un nom personnalisé : on l'appelle avec `npm run watch`.

Le script `watch` surveille le point d'entrée et les modules chargés par le programme. Il ne signifie pas « surveiller tous les fichiers du dépôt ». Pour arrêter le processus en cours dans le terminal, utilise `Ctrl+C`.

### Ce que le test vérifie vraiment

Le fichier [`tests/index.test.js`](tests/index.test.js) lance `index.js` dans un processus séparé, vérifie que le processus termine avec le code `0` et compare le texte affiché au message attendu.

C'est un **smoke test** (test de fumée : contrôle rapide qui vérifie que le démarrage essentiel fonctionne). Il prouve que le point d'entrée démarre et produit le résultat prévu. Il ne prouve pas que toutes les fonctionnalités d'une application complexe sont correctes, sûres ou prêtes pour la production.

Le test runner natif de Node repère notamment les fichiers correspondant aux motifs `*.test.js`, `*-test.js` ou à d'autres conventions documentées. Ici, `tests/index.test.js` suit une convention reconnue.

## 4. Lire `engines` et `.nvmrc` sans les confondre

Dans le manifeste :

```json
"engines": {
  "node": ">=22.23.5 <23",
  "npm": ">=10"
}
```

Cette plage signifie :

- Node doit être au moins en `22.23.5` ;
- la version doit rester inférieure à `23.0.0` ;
- npm doit être en version `10` ou supérieure.

La plage Node accepte donc `22.23.5`, ainsi que les versions ultérieures de la branche 22 qui respectent la borne. Elle n'est pas un verrouillage sur un seul correctif.

Le fichier [`.nvmrc`](../../.nvmrc) joue un autre rôle : il indique une version précise à un gestionnaire de versions compatible. Il se trouve à la racine du dépôt complet et n'est pas inclus dans cette archive de module. Pour cette édition, il doit contenir `22.23.5`, mais sa valeur n'a pas pu être contrôlée à partir de ce ZIP.

| Élément          | Rôle                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------- |
| `.nvmrc`         | Indique une version Node précise au gestionnaire de versions qui sait lire ce fichier. |
| `engines.node`   | Déclare la plage Node que le projet accepte.                                           |
| `node --version` | Affiche la version réellement active dans ton terminal.                                |

Ni `.nvmrc` ni `engines` n'installent Node à eux seuls. Et `engines` est généralement une indication : npm peut afficher un avertissement plutôt que bloquer, sauf configuration stricte (`engine-strict`).

> **Point de maintenance AF : 1er décembre 2026 :** le guide d'installation et le `package.json` de ce module sont désormais alignés sur Node `22.23.5`. Cette version est le correctif de sécurité publié le 11 novembre 2026. Le `.nvmrc` et l'annexe centrale de version se trouvent hors de cette archive : ils doivent être alignés sur `22.23.5` dans le dépôt complet avant intégration. Ne considère pas ce contrôle externe comme réalisé par la lecture de ce ZIP. Voir la [publication Node.js 22.23.5](https://nodejs.org/en/blog/release/v22.23.5).

## 5. Ce qu'un bon `README.md` doit permettre

Quand tu reprends un projet, cherche au minimum ces informations :

1. **Objectif :** quel problème le projet résout-il et pour qui ?
2. **Prérequis :** runtime, version minimale, services ou accès nécessaires.
3. **Installation :** quelle procédure utiliser ? Si le projet a un lockfile npm, consulte d'abord [`06-package_managers.md`](06-package_managers.md) pour choisir entre `npm install` et `npm ci`.
4. **Démarrage :** quelle commande lancer, depuis quel dossier ?
5. **Vérification :** comment lancer les tests et reconnaître un résultat attendu ?
6. **Configuration :** quelles variables sont nécessaires, sans publier leurs vraies valeurs ?
7. **Limites :** que le projet ne fait-il pas encore, et quels problèmes connus faut-il connaître ?

Un README ne doit pas recopier tout le code ni devenir une promesse marketing. Il doit donner à un autre développeur une route fiable pour comprendre, démarrer et vérifier le projet.

Pour la sécurité des variables et des fichiers `.env`, consulte [`07-devsec_perso.md`](07-devsec_perso.md). Ne mets jamais de vrais secrets dans un README, un exemple de configuration ou une capture.

## 6. Repérage guidé : reprendre le sandbox sans rien casser

**Contexte :** un autre développeur te transmet le sandbox AF. Tu dois lui dire comment le lancer et comment vérifier qu'il démarre, sans installer d'outil ni modifier les fichiers.

Depuis le dossier `00-SOCLE/01-GETTING-STARTED`, exécute les commandes une par une. Les commandes fonctionnent dans Bash, zsh, Git Bash et PowerShell :

```bash
node --version
npm --version
npm pkg get name private type description scripts engines
npm run
npm test
npm start
```

Compare les sorties au `package.json` montré plus haut et au README du dossier.

Réponds à ces questions :

- Quel est le nom du projet ?
- `private: true` rend-il le dépôt Git privé ?
- Quelle commande démarre le projet ? Quelle commande lance le test ?
- Le projet déclare-t-il des dépendances externes dans `dependencies` ou `devDependencies` ?
- Le test prouve-t-il le bon fonctionnement de toute l'application ou seulement son démarrage attendu ?
- Quelle version est épinglée dans `.nvmrc`, et quelle plage est déclarée dans `engines.node` ?

**Résultat attendu :** tu sais retrouver les commandes disponibles, expliquer la différence entre les deux fichiers et vérifier le démarrage sans supposer qu'une dépendance doit être installée.

Cette vérification est une pratique guidée facultative. Elle ne crée pas une gate supplémentaire et ne bloque pas la sortie de Getting Started.

## 7. Priorité et profondeur attendue

| Sujet                                                                       | Priorité recommandée pour maintenant | Profondeur attendue                                                |
| --------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------ |
| Distinguer `package.json` et `README.md`                                    | P2 : important à savoir appliquer    | Expliquer et reconnaître un décalage entre les deux                |
| Lire `scripts`, `type`, `private` et `engines`                              | P2 : important à savoir appliquer    | Expliquer, puis appliquer avec guide sur un dépôt                  |
| Vérifier les commandes disponibles et un test                               | P2 : important à savoir appliquer    | Appliquer avec guide                                               |
| Lire les champs avancés (`exports`, `workspaces`, `peerDependencies`, etc.) | P4 : complémentaire ou différé       | Reconnaître leur existence et consulter la documentation au besoin |

**Pour le GOD OBJECTIF :** savoir lire le manifeste et la documentation d'un dépôt est une compétence récurrente d'ingénierie. La capacité générale est durable ; les champs précis de `package.json` appartiennent à l'écosystème Node.js. Pour cette ressource, l'importance à long terme est P3 (à comprendre et reconnaître), puis la lecture et l'application deviennent P2 lorsqu'un projet Node l'exige.

**Pour maintenant :** cette ressource est une référence facultative de Getting Started, à ouvrir lorsqu'un projet Node possède un `package.json`. Elle n'est pas un prérequis du premier exercice JavaScript et ne crée aucune gate.

**Prérequis :** savoir ouvrir un terminal et reconnaître un fichier. Avoir terminé Git 101 ou installé une dépendance n'est pas nécessaire pour lire le manifeste.

**À reporter :** publication npm, workspaces, packages multi-entrées, `exports`, `peerDependencies`, `overrides` et conception de monorepo. Ces sujets seront abordés lorsqu'un projet ou une étape les rendra utiles.

## Sources officielles et politique de fraîcheur

Documentation consultée le 1er décembre 2026 :

- [npm CLI 10 : `package.json`](https://docs.npmjs.com/cli/v10/configuring-npm/package-json/) : champs `private`, `type`, `scripts` et `engines`.
- [npm CLI 10 : scripts](https://docs.npmjs.com/cli/v10/using-npm/scripts/) : commandes `npm start`, `npm test` et `npm run <nom>`.
- [Node.js v22.23.5 : Packages](https://nodejs.org/docs/v22.23.5/api/packages.html) : portée du champ `type`, `.mjs` et `.cjs`.
- [Node.js v22.23.5 : Test runner](https://nodejs.org/docs/v22.23.5/api/test.html) : découverte et exécution des tests avec `node --test`.
- [Node.js v22.23.5 : CLI](https://nodejs.org/docs/v22.23.5/api/cli.html) : option `--watch`.
- [Node.js 22.23.5 : publication de sécurité du 11 novembre 2026](https://nodejs.org/en/blog/release/v22.23.5) : suivi du correctif postérieur au pin de l'archive.

Les champs et commandes sont stables dans leur rôle, mais les versions, options et politiques de support peuvent évoluer. Revalide les références lors d'une mise à jour du runtime AF ou avant de copier une procédure dans un nouveau projet.

## Note de validation de cette édition

Le `package.json`, `index.js` et `tests/index.test.js` proviennent du sandbox réel de l'archive. Les commandes suivantes ont été exécutées avec **Node.js `22.16.0` et npm `10.9.2`** : `npm pkg get`, `npm run`, `npm test` et `npm start` ont réussi ; `npm run watch` a démarré et affiché le message attendu avant son arrêt contrôlé.

Cette exécution confirme le comportement observé, mais **ne valide pas le minimum `engines.node >=22.23.5`**, car le runtime de test était plus ancien. Aucun `npm install`, téléchargement de dépendance, accès distant ou changement du projet n'a été effectué.
