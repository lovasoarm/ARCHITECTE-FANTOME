---
stability: evolutif
acte: restituer
route: survie
cognitive_level: L1
review_interval: 6 mois
freshness_status: "internal_reference_review"
source_type: "internal"
canonical_resource: "00-SOCLE/01-GETTING-STARTED/README.md"
source_url: null
source_scope: "Repères de vocabulaire et de navigation des ressources 00-SOCLE/01-GETTING-STARTED. Les commandes et versions restent gouvernées par les leçons et leurs sources techniques."
provenance_note: "Version réorganisée le 1er décembre 2026 pour refléter le noyau réel, les ressources facultatives et les leçons mises à jour. Ce grimoire est une référence de consultation, pas une gate ni un texte à mémoriser intégralement."
---

# Grimoire : Getting Started

Temps de consultation : 5 à 10 min selon les termes recherchés ; tu peux lire uniquement la section utile.

Ce grimoire rassemble les repères utiles du dossier `01-GETTING-STARTED`. Il sert à retrouver rapidement le sens d'un mot ou d'une commande, pas à remplacer les leçons.

**Tu n'as pas à tout apprendre par cœur.** Le noyau obligatoire reste celui de [`01-START_HERE.md`](01-START_HERE.md) et du [`README.md`](README.md) : te repérer dans le terminal, installer le runtime demandé, puis créer, exécuter, casser et réparer un premier fichier JavaScript.

Les analogies ci-dessous sont facultatives. Elles aident à visualiser un mécanisme, mais leurs limites sont indiquées ; le sens technique reste prioritaire.

## 1. Les repères du premier démarrage

| Terme | Définition | Code / repère | Analogie / limite |
|---|---|---|---|
| **Terminal** | Application dans laquelle tu saisis des commandes et lis leur résultat. | Windows Terminal, terminal intégré d'un éditeur. | Une console de pilotage. Elle affiche les résultats, mais n'interprète pas elle-même toutes les commandes. |
| **Shell** | Programme qui lit les commandes et les exécute ou transmet leur exécution. | PowerShell, Bash, zsh. | L'interprète entre toi et le système. Le terminal est la fenêtre ; le shell est le programme qui travaille dedans. |
| **Dossier courant** | Dossier dans lequel une commande commence à travailler si aucun autre chemin n'est précisé. | `pwd` / `Get-Location`. | Ton emplacement actuel. Une même commande relative peut viser un autre fichier si tu changes d'emplacement. |
| **Chemin** | Adresse qui indique où se trouve un fichier ou un dossier. | `./check.js`, `../`, `C:\Work\...`. | Une adresse. Un chemin relatif dépend du dossier courant ; un chemin absolu part d'une racine. |
| **Runtime** | Environnement qui exécute un programme. | `node -v` affiche la version de Node.js disponible. | Le moteur qui fait tourner le programme. Installer le moteur ne prouve pas que chaque application fonctionne. |
| **Script JavaScript** | Fichier contenant des instructions JavaScript. | `node check.js`. | Une petite liste d'instructions exécutées par le runtime. Le fichier ne s'exécute pas tout seul. |
| **Sortie** | Ce que le programme écrit ou renvoie pendant son exécution. | `console.log("service prêt")`. | Le résultat visible. Une sortie correcte sur un cas ne prouve pas tous les cas possibles. |
| **Erreur de syntaxe** | Le texte du programme ne respecte pas les règles grammaticales du langage. | `SyntaxError`. | Une phrase mal formée. Le runtime ne peut pas interpréter le programme comme prévu. |
| **Débogage** (*debugging*) | Démarche qui consiste à observer un problème, formuler une hypothèse, vérifier puis corriger sa cause. | Lire le fichier, la ligne et le message d'erreur. | Une enquête. Changer plusieurs choses au hasard ne permet pas d'identifier la cause. |

### Commandes de repérage

| Besoin | Bash / zsh | PowerShell |
|---|---|---|
| Afficher le dossier courant | `pwd` | `Get-Location` |
| Lister son contenu | `ls` | `Get-ChildItem` |
| Entrer dans un dossier | `cd nom` | `Set-Location nom` |
| Revenir au parent | `cd ..` | `Set-Location ..` |
| Exécuter un fichier JavaScript | `node ./check.js` | `node .\check.js` |
| Vérifier le runtime | `node -v` | `node -v` |

Ces commandes sont des repères. Avant de les utiliser, vérifie le dossier courant et adapte le nom du fichier à ce qui existe réellement.

## 2. Git : garder une trace des changements

Git n'est pas requis pour le premier fichier JavaScript. Ouvre [`05-git_101.md`](05-git_101.md) lorsqu'une activité demande de conserver un historique ou de travailler sur une branche.

| Terme | Définition | Code / repère | Analogie / limite |
|---|---|---|---|
| **Dépôt** (*repository*) | Dossier dont Git suit l'historique des changements. | `git init`, `git status`. | Le registre d'un projet. Il ne sauvegarde pas automatiquement tes fichiers sur Internet. |
| **Working tree** | État actuel des fichiers dans ton dossier de travail. | `git status`, `git diff`. | Le bureau sur lequel tu modifies les fichiers. |
| **Staging area** (*index*) | Zone où tu sélectionnes les changements qui entreront dans le prochain commit. | `git add fichier`, `git diff --cached`. | Le plateau de préparation avant l'enregistrement. `git add` ne crée pas encore le commit. |
| **Commit** | Enregistrement local d'un ensemble de changements sélectionnés, accompagné d'un message. | `git commit -m "..."`. | Un point dans l'historique. Ce n'est pas une sauvegarde distante ni une preuve que le code est correct. |
| **Branche** (*branch*) | Pointeur mobile vers une ligne de développement dans l'historique. | `git switch -c feature/diagnostic`. | Une piste de travail séparée. Une branche ne copie pas tout le projet dans un autre dossier. |
| **Diff** | Différence entre deux états de fichiers. | `git diff`, `git diff --cached`. | La liste de ce qui change. Lis-la avant de valider un changement important. |
| **`.gitignore`** | Règles qui empêchent certains fichiers non suivis d'être proposés à l'ajout. | `.env`, `node_modules/`. | Un filtre d'entrée, pas un effaceur : il ne retire pas automatiquement un fichier déjà suivi. |

Commandes à connaître d'abord :

```bash
git status
git add fichier
git diff --cached
git commit -m "Décris le changement"
git log --oneline
```

Ne lance pas `git restore`, `git reset`, `git clean` ou une commande de réécriture d'historique sans comprendre ce qu'elle peut écarter. La leçon Git 101 les replace dans un exercice isolé.

## 3. Dépendances et fichiers de projet

Ouvre [`06-package_managers.md`](06-package_managers.md) lorsque le projet a besoin d'une bibliothèque externe. Ouvre [`08-PACKAGE_JSON_README.md`](08-PACKAGE_JSON_README.md) lorsqu'il faut comprendre le manifeste ou les instructions d'un dépôt.

| Terme | Définition | Code / repère | Analogie / limite |
|---|---|---|---|
| **Dépendance** | Bibliothèque ou paquet dont le projet utilise le code. | `npm install zod`. | Une pièce fournie par un autre projet. Elle apporte une capacité, mais aussi une dépendance à maintenir. |
| **Dépendance directe** | Paquet déclaré et demandé directement par le projet. | Entrée dans `dependencies` ou `devDependencies`. | Un fournisseur choisi par le projet. |
| **Dépendance transitive** | Paquet installé parce qu'une dépendance directe en a elle-même besoin. | Visible dans l'arbre et le lockfile. | Le fournisseur du fournisseur. Tu ne l'as pas forcément choisi directement. |
| **Package manager** | Outil qui résout, télécharge et installe les dépendances d'un projet. | `npm install`, `pnpm install`. | La logistique des bibliothèques. Utilise le gestionnaire déjà adopté par le dépôt. |
| **`package.json`** | Manifeste lisible par les outils Node.js : nom, scripts, dépendances et règles du projet. | `npm run test`. | Le contrat technique du projet. Ce n'est pas le mode d'emploi humain. |
| **README** | Documentation destinée aux personnes qui découvrent ou utilisent le projet. | Objectif, prérequis, démarrage, tests, limites. | Le guide d'accueil. Il doit décrire des commandes qui existent réellement. |
| **Lockfile** | Fichier qui enregistre la résolution précise des dépendances. | `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`. | La liste exacte des fournitures résolues. Il doit rester cohérent avec le gestionnaire du projet. |
| **`node_modules/`** | Dossier local où les paquets installés sont placés ou reliés. | Généralement ignoré par Git. | Le stock installé sur cette machine. On partage le manifeste et le lockfile, pas ce dossier. |
| **`npm ci`** | Installation propre à partir d'un lockfile npm existant et cohérent. | `npm ci`. | Repartir du plan enregistré. La commande supprime le `node_modules` existant et échoue si le lockfile ne correspond pas au manifeste. |
| **`engines`** | Déclare les versions de runtime ou d'outil compatibles avec un projet. | `"node": ">=22 <23"`. | Une plage de compatibilité, pas un installateur ni un sélecteur de version. |

Règle simple : si tu vois `package-lock.json`, le projet utilise normalement npm ; `pnpm-lock.yaml` indique pnpm ; `yarn.lock` indique Yarn. Ne crée pas un deuxième lockfile pour « essayer » un autre gestionnaire.

## 4. Sécurité personnelle : protéger les accès et les secrets

Ouvre [`07-devsec_perso.md`](07-devsec_perso.md) avant de créer une clé, de manipuler un jeton, d'utiliser un dépôt distant ou de partager des informations non publiques.

| Terme | Définition | Code / repère | Analogie / limite |
|---|---|---|---|
| **Secret** | Valeur qui donne accès à un compte, une API, un service ou une donnée protégée. | Mot de passe, token, clé privée, chaîne de connexion. | Une clé d'accès. Ne l'envoie pas dans un chat, un commit ou une capture. |
| **MFA** | Authentification qui demande plusieurs preuves de catégories différentes. | Passkey, clé de sécurité, TOTP selon le service. | Plusieurs verrous. Le SMS n'est pas la seule méthode et les méthodes de récupération comptent aussi. |
| **Clé SSH publique** | Partie partageable d'une paire SSH, à enregistrer auprès du service distant. | Fichier qui se termine généralement par `.pub`. | Le cadenas que le service connaît. Elle ne remplace pas la clé privée. |
| **Clé SSH privée** | Partie secrète utilisée par le client pour prouver qu'il possède la clé. | Fichier sans suffixe `.pub`. | La clé qui doit rester sur ta machine. Ne la partage jamais. |
| **Passphrase** | Phrase secrète qui protège le fichier de clé privée. | Demandée lors de l'utilisation de la clé selon sa configuration. | Un verrou supplémentaire sur la clé elle-même. |
| **`.env`** | Fichier local de variables de configuration, qui peut contenir des secrets. | `API_TOKEN=...` | Une enveloppe locale. Son nom ne garantit aucune protection : il faut l'ignorer avec Git et contrôler son contenu. |
| **`.env.example`** | Modèle partageable qui montre les noms de variables sans valeurs réelles. | `API_TOKEN=replace-me`. | La liste des champs à remplir, pas les vrais accès. |
| **Secret exposé** | Secret divulgué dans un commit, un log, un ticket, une capture ou un service externe. | Révoquer ou remplacer avant de nettoyer l'historique. | Une clé copiée ne redevient pas secrète quand on efface le message. |

**Ordre à retenir en cas de fuite :** neutraliser l'accès (révoquer ou remplacer), prévenir le responsable concerné et examiner l'utilisation, puis organiser le nettoyage des copies et de l'historique si nécessaire. Supprimer la ligne dans le dernier commit ne suffit pas.

## 5. Route, preuve et progression

| Terme | Définition | Repère | Limite |
|---|---|---|---|
| **CORE** | Parcours canonique et dépendances définis par AF. | [`58-ROUTE-APPRENANT-COHERENTE.md`](../../06-ANNEXES-TRANSVERSES/58-ROUTE-APPRENANT-COHERENTE.md). | Ne le remplace pas par une liste de fichiers lus. |
| **Mode Survie** | Sélection accélérée de preuves existantes, selon les règles et dépendances du curriculum. | [`09-ROUTE-SURVIE.md`](09-ROUTE-SURVIE.md). | Ce n'est ni une seconde certification ni un raccourci qui annule les prérequis. |
| **Preuve** | Artefact ou observation vérifiable qui montre ce qui a réellement été fait. | Code exécuté, test, diff, diagnostic ou décision documentée. | Une lecture ou une affirmation personnelle ne prouve pas une exécution. |
| **Gate** | Validation formelle prévue par le curriculum pour franchir une étape. | Critères et seuils de la ressource canonique concernée. | Un challenge facultatif ou une case personnelle ne devient pas une gate. |
| **BLOCKED** | Travail empêché par un prérequis ou un environnement indisponible. | Noter le blocage et sa cause. | Ce n'est pas `PASS` et ce n'est pas un échec moral. |
| **Simulation** | Situation pédagogique contrôlée qui imite certains aspects du terrain. | Laboratoire Kintana, panne injectée, données fictives. | Elle ne vaut pas expérience professionnelle réelle. |

Les priorités pédagogiques ne remplacent pas les statuts officiels :

- **P1** : fondamental à maîtriser.
- **P2** : important à savoir appliquer.
- **P3** : à comprendre et reconnaître.
- **P4** : complémentaire, différé ou facultatif.
- **P5** : référence à consulter au besoin.

La profondeur attendue peut aller de « reconnaître » à « concevoir et arbitrer ». Un contenu P4 n'est pas un retard à rattraper avant de continuer.

## 6. Quel fichier ouvrir selon ton besoin ?

| Tu veux… | Ouvre… |
|---|---|
| Comprendre le premier passage et l'ordre du dossier | [`01-START_HERE.md`](01-START_HERE.md) puis [`README.md`](README.md) |
| Comprendre pourquoi ce dossier existe | [`01A-00-why-getting-started.md`](01A-00-why-getting-started.md) |
| Installer Node.js et l'éditeur | [`02-install.md`](02-install.md) |
| Te repérer dans le terminal | [`04-shell_survival.md`](04-shell_survival.md) |
| Créer, exécuter et corriger ton premier fichier | [`03-day_one.md`](03-day_one.md) |
| Garder l'historique de tes changements | [`05-git_101.md`](05-git_101.md) |
| Ajouter et installer une dépendance | [`06-package_managers.md`](06-package_managers.md) |
| Protéger tes comptes, clés et secrets | [`07-devsec_perso.md`](07-devsec_perso.md) |
| Lire `package.json` et le README d'un projet | [`08-PACKAGE_JSON_README.md`](08-PACKAGE_JSON_README.md) |
| Comprendre la voie accélérée sans sauter les dépendances | [`09-ROUTE-SURVIE.md`](09-ROUTE-SURVIE.md) |
| Faire un diagnostic facultatif de chemin et d'exécution | [`95-challenge.md`](95-challenge.md) |
| Examiner des critères de preuve lorsque demandé | [`97-CHECKPOINT-PACK/README.md`](97-CHECKPOINT-PACK/README.md) |
| Travailler plus tard le transfert terrain des Fundamentals | [`98-FUNDAMENTAL-FIELD-PRACTICE.md`](98-FUNDAMENTAL-FIELD-PRACTICE.md), après l'étape correspondante |

## 7. Trois erreurs fréquentes à distinguer

| Symptôme | Ce que cela peut signifier | Première vérification |
|---|---|---|
| `node` n'est pas reconnu | Runtime absent ou chemin système non configuré. | Reprendre [`02-install.md`](02-install.md). |
| `Cannot find module` pour ton propre fichier | Le chemin fourni ne correspond peut-être pas au dossier courant ou au nom du fichier. | `pwd` / `Get-Location`, puis vérifier le chemin ; voir [`95-challenge.md`](95-challenge.md). |
| `SyntaxError` | Le fichier JavaScript contient une erreur de syntaxe. | Ouvrir le fichier et lire la ligne indiquée ; voir [`03-day_one.md`](03-day_one.md). |
| `npm ci` refuse l'installation | Lockfile absent ou non aligné avec `package.json`, entre autres causes possibles. | Vérifier le gestionnaire et le lockfile ; voir [`06-package_managers.md`](06-package_managers.md). |
| Un fichier `.env` apparaît dans Git | Il n'est peut-être pas ignoré, ou il est déjà suivi. | Arrêter avant le commit et suivre [`07-devsec_perso.md`](07-devsec_perso.md). |

Un message d'erreur est un indice, pas un diagnostic complet. Vérifie toujours le chemin, la commande et le contexte avant de modifier plusieurs choses.

## Pour approfondir

Le [Code d'honneur du Grimoire](../../05-MAITRISE/06-ANNEXES/91-18_GRIMOIRE_CODE_HONNEUR.md) explique comment utiliser les grimoires du curriculum. Cette lecture reste une référence, pas un prérequis de Getting Started.

---

**À retenir :** un outil ne remplace pas ton raisonnement. Identifie ce que tu veux faire, vérifie où tu te trouves, lis le résultat, puis choisis la prochaine action. C'est le premier réflexe d'ingénierie que ce dossier cherche à installer.
