---
stability: intemporel
acte: pratiquer
route: survie
cognitive_level: L1
perturbation_modes: [chemin_incorrect, diagnostic_simple]
anti_recipe_key: chemin_incorrect+diagnostic_simple
transfer_distance: low
assessment_role: instructional_checkpoint
---

# Challenge facultatif : diagnostiquer un fichier introuvable

Temps indicatif : 10 à 15 min.

> **Statut : facultatif.** Ce challenge intervient après le noyau de démarrage si tu veux vérifier que tu sais transférer les gestes appris dans une situation légèrement différente. Il ne définit pas la sortie obligatoire de Getting Started, ne bloque pas le Prologue et ne crée aucune gate.

## 1. Le ticket

Un collègue de l'équipe Kintana te transmet un petit contrôle local. Le fichier existe, Node.js est installé, mais sa commande échoue avec un message indiquant que le module ou le fichier est introuvable.

Tu dois déterminer si le problème vient :

- de Node.js ;
- du code JavaScript ;
- ou du chemin utilisé depuis le dossier courant.

Tu vas créer un exemple factice dans un dossier jetable, provoquer uniquement une erreur de chemin, puis corriger la commande. Aucun projet Kintana réel, compte distant, dépôt Git, paquet npm ou secret n'est utilisé.

## 2. Avant de commencer

Tu dois avoir terminé le premier cycle de [`03-day_one.md`](03-day_one.md) et connaître les commandes de navigation de [`04-shell_survival.md`](04-shell_survival.md).

- Si `node -v` échoue, reprends [`02-install.md`](02-install.md) et reporte le challenge.
- Si tu ne sais pas afficher le dossier courant, reprends [`04-shell_survival.md`](04-shell_survival.md).
- N'effectue pas cet exercice dans un projet existant. Choisis un dossier personnel de pratique.

**Priorité du challenge : P4 (facultatif).** La capacité générale à lancer un programme et à lire une erreur est P1 dans le noyau ; cette variation de diagnostic n'est pas nécessaire pour passer au Prologue.

**Profondeur attendue : appliquer avec guide.** Tu dois repérer le mauvais chemin et expliquer pourquoi la seconde commande fonctionne.

## 3. Prépare le contrôle local

Choisis un seul parcours. Exécute les commandes une par une. Si le dossier `gs-path-challenge` existe déjà, ne l'écrase pas : remplace sa valeur dans la variable du parcours choisi (`$challengeDir` ou `challenge_dir`) puis conserve cette valeur pour toutes les commandes suivantes. Le contrôle affiche un message ou arrête la séquence sans fermer ton terminal.

### Windows : PowerShell

Depuis ton dossier personnel de pratique :

```powershell
$challengeDir = 'gs-path-challenge'
if (Test-Path $challengeDir) {
    throw 'Ce dossier existe déjà. Choisis un autre nom pour ne rien écraser.'
}
New-Item -ItemType Directory -Path $challengeDir | Out-Null
Set-Content -Path (Join-Path $challengeDir 'health-check.js') -Value 'console.log("Kintana : contrôle local prêt");' -Encoding utf8
Set-Location $challengeDir
```

### macOS / Linux : Bash ou zsh

Depuis ton dossier personnel de pratique :

```bash
challenge_dir='gs-path-challenge'
if [ -e "$challenge_dir" ]; then
  printf '%s\n' 'Ce dossier existe déjà. Choisis un autre nom pour ne rien écraser.' >&2
else
  mkdir "$challenge_dir" &&
  printf '%s\n' 'console.log("Kintana : contrôle local prêt");' > "$challenge_dir/health-check.js" &&
  cd "$challenge_dir"
fi
```

## 4. Exécute depuis le bon dossier

Tu es maintenant dans le dossier de challenge choisi (`gs-path-challenge` par défaut). Lance :

**PowerShell :**

```powershell
node .\health-check.js
```

**Bash / zsh :**

```bash
node ./health-check.js
```

Sortie attendue :

```text
Kintana : contrôle local prêt
```

Le fichier est trouvé et exécuté. Le contrôle local fonctionne.

## 5. Provoque une erreur de chemin, pas une erreur de code

Reviens dans le dossier parent :

**PowerShell :**

```powershell
Set-Location ..
```

**Bash / zsh :**

```bash
cd ..
```

Depuis ce dossier parent, relance volontairement la commande sans préciser le sous-dossier :

**PowerShell :**

```powershell
node .\health-check.js
```

**Bash / zsh :**

```bash
node ./health-check.js
```

La commande doit échouer parce que `health-check.js` n'est pas dans le dossier courant. Le message exact varie selon la version et le système ; cherche l'indication `MODULE_NOT_FOUND` ou `Cannot find module` et le chemin que Node a tenté de charger.

**Ne modifie pas le fichier.** Le code est toujours correct. C'est le chemin relatif donné à Node qui ne désigne pas le bon emplacement.

## 6. Corrige la commande

Tu as deux solutions : retourner dans le sous-dossier, ou indiquer le chemin relatif depuis le dossier parent.

Ici, utilise la deuxième solution :

**PowerShell :**

```powershell
node ".\$challengeDir\health-check.js"
```

**Bash / zsh :**

```bash
node "./$challenge_dir/health-check.js"
```

Tu dois retrouver :

```text
Kintana : contrôle local prêt
```

## 7. Ce que tu dois pouvoir expliquer

Réponds avec tes propres mots, sans recopier la correction :

1. Pourquoi le fichier fonctionnait-il depuis le dossier de challenge choisi ?
2. Pourquoi `node health-check.js` échouait-il depuis le dossier parent ?
3. Pourquoi `node "./$challenge_dir/health-check.js"` fonctionne-t-il sans modifier le fichier ?
4. Quel contrôle simple permet de savoir depuis quel dossier tu lances la commande ?

**Réponse attendue :** le chemin relatif est interprété depuis le dossier courant. Le fichier n'était ni absent du disque ni syntaxiquement incorrect ; la première commande, lancée depuis le parent, cherchait simplement au mauvais emplacement. `pwd` ou `Get-Location` permet de vérifier le dossier courant.

## 8. Preuve facultative

Dans ton journal local, tu peux noter :

- le dossier depuis lequel la première exécution a réussi ;
- le message observé lors de l'exécution depuis le parent ;
- la commande corrigée et sa sortie ;
- une phrase qui distingue une erreur de chemin d'une `SyntaxError`.

Aucune capture d'écran, aucun commit, aucun rapport séparé et aucun dépôt distant ne sont exigés. N'inclus pas de chemin personnel sensible ni d'information privée.

## 9. Autocorrection et limites

| Observation | Diagnostic raisonnable | Première action |
|---|---|---|
| `node -v` ne répond pas | Runtime ou chemin système à vérifier. | Reprendre `02-install.md`. |
| `Cannot find module` sur `health-check.js` | Chemin du fichier probablement incorrect. | Vérifier le dossier courant et le chemin donné à Node. |
| `SyntaxError` | Le fichier existe peut-être, mais son texte ne peut pas être analysé. | Ouvrir le fichier et lire la ligne indiquée. |
| La sortie attendue apparaît | Ce scénario précis fonctionne. | Noter ce qui a été vérifié et ce qui ne l'a pas été. |

Ce challenge ne prouve pas que tu sais diagnostiquer toutes les erreurs Node.js, configurer un projet complet ou intervenir sur un service en production. Il vérifie uniquement un réflexe de base : distinguer le runtime, le fichier et le chemin utilisé pour l'exécuter.

Tu peux supprimer le dossier jetable uniquement après avoir vérifié son emplacement et son nom. Si tu préfères ne rien supprimer, laisse-le dans ton espace de pratique. Ne lance pas une commande de suppression générique depuis la racine d'un autre projet.

## Après le challenge

Le challenge est terminé lorsque tu peux expliquer le mauvais chemin et reproduire la correction. Tu peux ensuite ouvrir le [Prologue](../02-PROLOGUE/README.md) si le noyau obligatoire est terminé.

Une case non cochée, un environnement indisponible ou un challenge ignoré ne bloque pas la suite. N'inscris pas `PASS` si tu n'as pas réalisé l'action ; note `BLOCKED` si un problème d'environnement t'a empêché de la tester.
