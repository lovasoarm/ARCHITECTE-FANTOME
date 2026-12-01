---
perishability_id: PER-0002

stability: perissable
acte: comprendre
cognitive_level: L1
perturbation_modes: [consigne_simple, erreur_observable]
anti_recipe_key: consigne_simple+erreur_observable
transfer_distance: low
assessment_role: instructional_checkpoint
source_verified_on: "2026-12-01"
freshness_status: "verified_reference"
source_type: primary
source_url: https://nodejs.org/en/learn/command-line/run-nodejs-scripts-from-the-command-line
review_interval: "3 mois"
review_due: "2027-03-01"
source_scope: "Références officielles consultées le 1er décembre 2026 pour l'exécution d'un fichier JavaScript avec Node.js et les commandes de création de dossier/fichier utilisées dans cette leçon. La version Node demandée reste celle déclarée par la politique de cette édition AF dans 02-install.md et 06-ANNEXES-TRANSVERSES/03-NODE_VERSION.md. Ce périmètre ne certifie pas chaque éditeur, distribution Linux ou poste utilisateur."
provenance_note: "V6.6, 2026-12-01 : alignement du contrôle Node.js sur 22.23.5 et ajout de garde-fous anti-écrasement pour le dossier et le fichier du premier exercice. Les commandes Bash ont été exécutées dans un environnement local ; les commandes PowerShell ont été relues contre la documentation Microsoft, mais PowerShell n'est pas disponible pour une exécution ici. Cette revue ne vaut pas validation experte indépendante ni test multi-plateforme exhaustif."
canonical_resource: null
source_access_status: "SOURCE_PUBLISHER_AND_CONTENT_SCOPE_RETRIEVED_OR_CORROBORATED_2026-12-01"
claim_alignment_status: "OFFICIAL_SOURCE_IDENTITY_AND_CONCEPT_SCOPE_CONFIRMED_2026-12-01"
source_review_status: "SCOPED_REFERENCE_REVIEW_COMPLETE_2026-12-01"
claim_reviewed_on: "2026-12-01"
---

> **Repère simple :** ton fichier contient les instructions ; Node.js les exécute ; le terminal affiche le résultat ou l'erreur.

# 03 : DAY ONE (contexte, environnement, premier code)

Temps de lecture : environ 4 min. Temps de pratique : environ 15 min.

## Ce que tu vas faire

Tu vas créer un fichier JavaScript, le lancer avec Node.js, provoquer une erreur de syntaxe, puis la corriger.

À la fin, tu sauras :

- créer et enregistrer un fichier `.js` dans un dossier de travail ;
- lancer ce fichier depuis le terminal ;
- reconnaître une erreur de syntaxe simple et retrouver la ligne concernée ;
- vérifier que ta correction fonctionne réellement.

Tu n'as pas besoin de connaître JavaScript à l'avance. On travaille sur une seule instruction, pas sur une application complète.

## Ta priorité dans cette étape

- **Importance pour le GOD OBJECTIF (cap professionnel visé à long terme) : fondamentale.** Un ingénieur doit pouvoir exécuter du code, observer son comportement et vérifier une correction.
- **Priorité maintenant : P1 (fondamental à maîtriser).** Ce premier cycle fait partie du noyau obligatoire de Getting Started.
- **Profondeur attendue : appliquer avec guide.** Tu dois réussir la procédure et expliquer simplement ce que tu as observé. L'autonomie complète viendra avec la pratique.
- **Prérequis :** avoir parcouru `01A-00-why-getting-started.md`, `04-shell_survival.md` et `02-install.md` dans cet ordre. Node.js doit être installé et ton éditeur doit pouvoir enregistrer un fichier texte.
- **À reporter :** Git, npm, frameworks, tests automatisés, Docker, déploiement et outils IA. Rien de cela n'est nécessaire pour ce premier fichier.

Ces repères décrivent l'attente pédagogique de cette séance. Ils ne créent pas un nouveau statut officiel ni une gate supplémentaire dans le dépôt.

## 1. Vérifie que tu peux commencer

Ce contrôle n'est pas un examen et il n'y a pas de score à calculer. Repère simplement ce qui bloque :

| Ce qui bloque | Ce que tu fais |
|---|---|
| Tu ne sais pas ouvrir le terminal ou retrouver le dossier courant. | Reprends `04-shell_survival.md`, puis reviens ici. |
| La commande `node -v` n'est pas reconnue, ou la version affichée ne correspond pas à celle demandée par AF. | Reprends `02-install.md`. Ne change pas le pin du dépôt de ta propre initiative. |
| Tu ne sais pas créer ou enregistrer un fichier dans ton éditeur. | Continue jusqu'à l'étape 3 : la procédure pour ouvrir le dossier et le fichier est indiquée. |

Dans ton terminal, exécute uniquement cette commande :

```bash
node -v
```

La sortie attendue pour cette édition est `v22.23.5`, conformément au guide `02-install.md`. Le pin de la racine du dépôt et la référence centrale `06-ANNEXES-TRANSVERSES/03-NODE_VERSION.md` doivent aussi être alignés sur `22.23.5` avant l'intégration complète du module. Cette valeur est le **pin de reproductibilité de cette édition AF**, pas une affirmation qu'il s'agit de la dernière version Node.js disponible. Ne modifie pas ce numéro isolément dans cette leçon.

Si la commande échoue ou affiche une autre version, arrête-toi ici et corrige l'installation avant de continuer. Tu n'as pas besoin de vérifier `npm -v` ni `git --version` aujourd'hui.

## 2. Crée ton premier fichier

On utilise un mini-contexte Kintana : deux lots indépendants arrivent dans une file de traitement. Le premier contient 6 événements en attente, le second en contient 7. Pour cette simulation, on veut afficher leur total : 13.

C'est volontairement petit : on apprend à exécuter et vérifier du code, pas à construire le service qui compterait réellement les événements en production.

### Choisis ton terminal

Utilise **un seul** des deux parcours ci-dessous. Les commandes sont séparées exprès : exécute-les une par une, dans l'ordre. Ne colle pas tout le bloc d'un coup.

Avant la première commande, place-toi dans le dossier où tu souhaites conserver tes exercices, pas dans un dossier de pratique déjà créé. Si tu es déjà dans le dossier de ta précédente séance, retourne d’abord dans son dossier parent avec `Set-Location ..` (PowerShell) ou `cd ..` (Bash / zsh). Les commandes ci-dessous vérifient l'existence du dossier et du fichier avant toute écriture : si un élément existe déjà, aucun contenu n'est remplacé. Tu peux choisir un autre nom en modifiant la variable `practiceDir` ou `practice_dir` puis en conservant ce nom pour toute la séance.

### Windows : PowerShell 5.1 ou PowerShell 7

**Étape 1 : vérifie puis crée le dossier.**

```powershell
$practiceDir = 'day_one'
if (Test-Path -LiteralPath $practiceDir) {
    throw "Le dossier '$practiceDir' existe déjà. Choisis un autre nom ou retourne dans le dossier parent. Aucun fichier n'a été modifié."
}
New-Item -ItemType Directory -Path $practiceDir | Out-Null
```

N'utilise pas `-Force` ici : si le dossier existe déjà, le contrôle arrête cette séquence au lieu de réutiliser silencieusement un ancien dossier.

**Étape 2 : entre dans ce dossier.**

```powershell
Set-Location -LiteralPath $practiceDir
```

**Étape 3 : vérifie puis crée le fichier JavaScript.**

```powershell
if (Test-Path -LiteralPath 'kintana.js') {
    throw "Le fichier 'kintana.js' existe déjà. Renomme-le ou choisis un autre dossier. Son contenu n'a pas été remplacé."
}
Set-Content -LiteralPath 'kintana.js' -Value 'console.log(6 + 7);' -Encoding utf8
```

Le contrôle précède l'écriture. Si le fichier existe, `Set-Content` n'est pas exécuté.

**Étape 4 : exécute le fichier.**

```powershell
node .\kintana.js
```

### macOS / Linux : Bash ou zsh

**Étape 1 : vérifie puis crée le dossier.**

```bash
practice_dir='day_one'
if [ -e "$practice_dir" ]; then
  printf '%s\n' "Le dossier '$practice_dir' existe déjà. Choisis un autre nom ou retourne dans le dossier parent. Aucun fichier n'a été modifié." >&2
else
  mkdir "$practice_dir"
fi
```

Si le message d'existence apparaît, arrête-toi : ne lance pas l'étape suivante avec ce nom. Choisis un autre nom dans `practice_dir` puis recommence depuis le dossier parent. `mkdir` sans `-p` refuse de réutiliser silencieusement un dossier existant.

**Étape 2 : entre dans ce dossier.**

```bash
cd "$practice_dir"
```

**Étape 3 : vérifie puis crée le fichier JavaScript.**

```bash
if [ -e 'kintana.js' ]; then
  printf '%s\n' "Le fichier 'kintana.js' existe déjà. Renomme-le ou choisis un autre dossier. Son contenu n'a pas été remplacé." >&2
else
  printf '%s\n' 'console.log(6 + 7);' > 'kintana.js'
fi
```

Le contrôle précède l'écriture : si le fichier existe, la redirection `>` n'est pas exécutée et son contenu reste intact.

**Étape 4 : exécute le fichier.**

```bash
node kintana.js
```

### Résultat attendu

Quel que soit ton système, le terminal doit afficher :

```text
13
```

Si tu obtiens autre chose, ne relance pas les commandes au hasard. Vérifie d'abord que tu es dans le dossier de pratique choisi (`day_one` par défaut), que le fichier s'appelle exactement `kintana.js` et que son contenu est bien celui indiqué.

## 3. Ouvre le fichier dans ton éditeur

Tu vas maintenant modifier le fichier. Il faut donc l'ouvrir dans l'éditeur où tu écris ton code.

- **Avec VS Code :** dans le menu `File` / `Fichier`, choisis `Open Folder` / `Ouvrir un dossier`, puis sélectionne le dossier de pratique que tu viens de créer (`day_one` par défaut). Dans l'explorateur à gauche, clique sur `kintana.js`.
- **Avec un autre éditeur :** utilise `Open` / `Ouvrir` et sélectionne directement le fichier `kintana.js` dans le dossier de pratique choisi.

Vérifie que le fichier contient exactement :

```js
console.log(6 + 7);
```

Enregistre le fichier avant de revenir au terminal.

## 4. Provoque une erreur, puis lis-la

Le **débogage** (*debugging* : chercher pourquoi un programme ne fonctionne pas, puis corriger la cause) commence par une observation. On va provoquer une erreur volontairement, sans rien casser sur ta machine.

Dans `kintana.js`, remplace temporairement le contenu par :

```js
console.log(6 + );
```

Enregistre le fichier. Reviens dans le terminal, toujours placé dans le dossier de pratique choisi, puis relance la commande adaptée à ton système :

**PowerShell :**

```powershell
node .\kintana.js
```

**Bash / zsh :**

```bash
node kintana.js
```

Node.js doit signaler une **SyntaxError** (erreur de syntaxe : le texte du programme ne respecte pas les règles d'écriture de JavaScript). Le message exact peut varier selon la version. Repère le nom du fichier et la ligne indiquée ; observe aussi le caractère ou l'expression près de l'endroit signalé.

Tu n'as pas besoin de comprendre chaque mot du message. Pour cette première séance, retiens simplement ceci : Node ne peut pas exécuter ce fichier tant que cette instruction est invalide.

## 5. Répare et vérifie

Retourne dans `kintana.js` et restaure exactement cette instruction :

```js
console.log(6 + 7);
```

Enregistre, puis relance la commande Node adaptée à ton terminal. Le résultat attendu est de nouveau :

```text
13
```

Tu viens de suivre une première boucle de travail :

1. **Prédire :** deux lots de 6 et 7 événements donnent un total attendu de 13.
2. **Exécuter :** Node.js lance ton fichier et affiche `13`.
3. **Casser :** tu introduis une syntaxe invalide et observes l'erreur.
4. **Réparer :** tu remets une instruction valide et vérifies le résultat.

C'est le début du débogage. Les modules suivants approfondiront la lecture des erreurs, les tests et le diagnostic de problèmes plus sérieux.

## Ce que cet exercice prouve, et ce qu'il ne prouve pas

**Tu as réussi cette séance si :**

- `kintana.js` affiche `13` lorsqu'il contient `console.log(6 + 7);` ;
- tu as vu Node.js signaler l'erreur lorsque le `+` n'avait pas de valeur après lui ;
- tu as restauré le fichier et retrouvé `13` ;
- tu peux expliquer que `console.log(...)` affiche une valeur dans le terminal et que `+` additionne ici deux nombres.

Cette preuve reste locale et simple. Tu n'as pas à créer un dépôt Git, à prendre une capture d'écran, à rédiger un rapport, à cloner Kintana ni à produire un livrable séparé. Le noyau Getting Started demande uniquement ce premier cycle ; cette leçon n'ajoute pas de gate cachée.

**Limite terrain :** dans un vrai service, additionner deux compteurs ne garantit pas que le total soit juste. Il faudrait notamment savoir si les lots sont indépendants, si un événement peut être compté deux fois et à quel moment les compteurs sont lus. Ces problèmes seront étudiés plus tard, au moment où les données et les systèmes le permettront. Ici, les nombres sont fournis pour apprendre la mécanique d'exécution.

## Ce qu'on ne fait pas aujourd'hui

- installer React, Vue, Next.js, Docker ou d'autres outils ;
- ajouter des dépendances avec npm ;
- configurer Git ou publier un dépôt ;
- demander à une IA de produire le fichier à ta place.

L'objectif est que tu comprennes le lien entre le fichier, Node.js, le terminal et le résultat. Le reste viendra au bon moment.

## Le mécanisme, sans magie

- **Le fichier `.js`** contient les instructions écrites en JavaScript.
- **Node.js** est le *runtime* (l'environnement qui exécute le code JavaScript en dehors d'un navigateur).
- **Le terminal** est la fenêtre dans laquelle tu lances des commandes et lis leur résultat.
- **Le shell** (le programme qui comprend les commandes saisies dans le terminal, comme PowerShell, Bash ou zsh) transmet ici la commande à Node.js.
- **`console.log(...)`** affiche la valeur demandée dans la sortie du programme, visible dans le terminal.

Le terminal ne devine pas ce que tu voulais faire. Il affiche ce que le programme a réellement produit, ou le message expliquant pourquoi l'exécution a échoué.

## Prochaine étape

Quand ce premier cycle fonctionne, le noyau obligatoire de Getting Started est terminé. Ouvre le [Prologue](../02-PROLOGUE/README.md), puis suis l'ordre indiqué : il prépare le [Référentiel](../03-REFERENTIEL/README.md) avant Fundamentals. Ne saute pas directement au Référentiel.

## Sources et périmètre de vérification

- Node.js, [Run Node.js scripts from the command line](https://nodejs.org/en/learn/command-line/run-nodejs-scripts-from-the-command-line) : exécution d'un fichier JavaScript depuis la ligne de commande.
- Microsoft, [New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item) et [Set-Content pour Windows PowerShell 5.1](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-content?view=powershell-5.1) : création du dossier et écriture du fichier sous PowerShell.
- GNU, [mkdir](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html) : création du dossier sous les shells Unix.
- Référence de version de cette édition : [`02-install.md`](02-install.md) et [`03-NODE_VERSION.md`](../../06-ANNEXES-TRANSVERSES/03-NODE_VERSION.md). La valeur du runtime est maintenue à ces emplacements, pas dans cette leçon seule.

Références consultées le 1er décembre 2026. Les commandes Bash ont été exécutées dans l'environnement de contrôle disponible. Les commandes PowerShell s'appuient sur la documentation Microsoft indiquée ; leur exécution n'a pas été testée sur chaque version de Windows. Aucune compatibilité multi-plateforme exhaustive ni revue experte indépendante n'est revendiquée.
