---
stability: intemporel
acte: comprendre
cognitive_level: L2
perturbation_modes: [consigne_simple, navigation]
anti_recipe_key: consigne_simple+navigation
transfer_distance: low
assessment_role: instructional_checkpoint
---

> **Scène : retrouver son chemin.** Tu arrives dans un atelier avec plusieurs pièces. Avant de chercher un outil ou de lancer une machine, tu vérifies dans quelle pièce tu te trouves.

# Shell Survival : se repérer sans se perdre

Temps de lecture : environ 8 à 10 min. Temps de pratique : environ 5 à 8 min.

Ton objectif n'est pas de mémoriser un catalogue de commandes. Tu dois savoir **où tu te trouves, ce que contient le dossier courant et comment te déplacer sans toucher au mauvais endroit**. Ces gestes préparent l'installation et ton premier fichier JavaScript.

## Ta priorité dans cette étape

- **Importance pour le GOD OBJECTIF (cap professionnel à long terme) : fondamentale.** Un ingénieur doit pouvoir se repérer dans un environnement de travail avant d'y exécuter une commande, d'y modifier un fichier ou d'y diagnostiquer un problème.
- **Priorité maintenant : P1 (fondamental à maîtriser).** Cette capacité fait partie du premier passage obligatoire de Getting Started.
- **Profondeur attendue : appliquer avec guide.** Tu dois réaliser la navigation ci-dessous, vérifier les chemins affichés et expliquer simplement ce que fait chaque commande. Tu n'as pas à devenir expert du shell.
- **Prérequis :** aucun prérequis technique en shell. Il te faut seulement un terminal ouvert.
- **À reporter :** recherche avancée, commandes récursives, pipes (enchaîner la sortie d'une commande vers une autre), redirections (envoyer une sortie vers un fichier), copie, déplacement, suppression et scripts shell. Tu les apprendras lorsqu'une activité en aura réellement besoin.

Ces priorités décrivent l'attente pédagogique de cette étape. Elles ne remplacent aucun statut officiel du dépôt et ne créent pas de gate supplémentaire.

## 1. Terminal et shell : deux choses différentes

- Le **terminal** est l'application dans laquelle tu écris et lis les commandes (par exemple Windows Terminal ou Terminal sur macOS).
- Le **shell** est le programme qui interprète les commandes que tu saisis (par exemple PowerShell, Bash ou zsh).

Windows Terminal peut ouvrir PowerShell. L'application Terminal de macOS ouvre généralement zsh. Ce sont donc deux rôles différents : l'application fournit la fenêtre, le shell comprend les commandes.

### Ouvre le bon terminal

- **Windows :** ouvre PowerShell depuis le menu Démarrer. Tu peux aussi ouvrir Windows Terminal et choisir PowerShell. Lance-le avec ton compte normal, pas en administrateur.
- **macOS :** ouvre l'application Terminal, généralement dans `Applications > Utilitaires`.
- **Linux :** ouvre l'application Terminal de ton environnement de bureau. Utilise le shell déjà disponible, généralement Bash.

Tu n'as pas besoin d'installer un deuxième shell pour cette leçon. Choisis **un seul** parcours ci-dessous : PowerShell sous Windows, ou Bash/zsh sous macOS et Linux. Ne mélange pas les syntaxes.

## 2. Les commandes de base

Le **dossier courant** (_current working directory_ : le dossier dans lequel le shell travaille maintenant) est ton point de départ. Une commande qui utilise un nom de fichier ou de dossier sans chemin complet cherche généralement cet élément depuis ce dossier.

Un **chemin** (_path_ : l'adresse d'un fichier ou d'un dossier) indique où se trouve un élément. Les commandes ci-dessous servent à afficher ce chemin, voir le contenu du dossier et changer d'emplacement.

| Action                               | Bash / zsh             | PowerShell                                          |
| ------------------------------------ | ---------------------- | --------------------------------------------------- |
| Afficher le dossier courant          | `pwd`                  | `Get-Location`                                      |
| Lister le contenu du dossier courant | `ls`                   | `Get-ChildItem`                                     |
| Entrer dans un sous-dossier existant | `cd nom-du-dossier`    | `Set-Location nom-du-dossier`                       |
| Revenir au dossier parent            | `cd ..`                | `Set-Location ..`                                   |
| Revenir au dossier personnel         | `cd ~`                 | `Set-Location $HOME`                                |
| Créer un dossier                     | `mkdir nom-du-dossier` | `New-Item -ItemType Directory -Path nom-du-dossier` |

**Important pour les exemples du tableau :** `nom-du-dossier` est un nom de remplacement, pas un dossier qui existe forcément. Quand tu utilises `cd` ou `Set-Location`, remplace-le par le nom exact d'un dossier visible dans la liste. N'exécute pas le texte de remplacement en espérant qu'un dossier apparaisse par magie.

Quelques repères :

- `..` signifie « le dossier parent » (le dossier qui contient celui où tu te trouves).
- `~` dans Bash/zsh et `$HOME` dans PowerShell désignent ton dossier personnel.
- Si un nom contient des espaces, entoure-le de guillemets : `cd "Mes projets"` ou `Set-Location "Mes projets"`.
- Sous Linux et macOS, respecte les majuscules et minuscules d'un nom. `Projet` et `projet` peuvent désigner deux dossiers différents.

## 3. Pratique sûre : créer un espace de test

On va créer un dossier personnel nommé `af-shell-practice`, y entrer, vérifier le chemin, puis revenir au dossier parent. Tu ne touches ni au curriculum AF ni à un projet existant.

Exécute **une commande à la fois**, dans l'ordre. Après chaque commande, lis le résultat avant de passer à la suivante. Ne copie pas le texte du prompt (par exemple `PS C:\>`), uniquement la commande présentée.

### Windows : PowerShell 5.1 ou PowerShell 7

**Étape 1 : Va dans ton dossier personnel.**

```powershell
Set-Location $HOME
```

**Étape 2 : Vérifie où tu te trouves.**

```powershell
Get-Location
```

Le chemin affiché correspond à ton dossier personnel Windows.

**Étape 3 : Crée l'espace de pratique.**

```powershell
New-Item -ItemType Directory -Path af-shell-practice -Force
```

Cette commande crée le dossier `af-shell-practice` dans ton dossier personnel. Si ce dossier existe déjà, `-Force` réutilise le dossier existant ; il ne supprime pas son contenu.

**Étape 4 : Entre dans le dossier.**

```powershell
Set-Location af-shell-practice
```

**Étape 5 : Vérifie le nouveau chemin.**

```powershell
Get-Location
```

Le chemin affiché doit se terminer par `af-shell-practice`.

**Étape 6 : Reviens au dossier parent.**

```powershell
Set-Location ..
```

**Étape 7 : Vérifie que le dossier est bien là.**

```powershell
Get-ChildItem
```

Repère `af-shell-practice` dans la liste.

### macOS / Linux : Bash ou zsh

**Étape 1 : Va dans ton dossier personnel.**

```bash
cd ~
```

**Étape 2 : Vérifie où tu te trouves.**

```bash
pwd
```

Le chemin affiché correspond à ton dossier personnel.

**Étape 3 : Crée l'espace de pratique.**

```bash
mkdir -p af-shell-practice
```

Cette commande crée le dossier `af-shell-practice`. Avec `-p`, elle ne signale pas d'erreur si le dossier existe déjà et ne remplace pas son contenu.

**Étape 4 : Entre dans le dossier.**

```bash
cd af-shell-practice
```

**Étape 5 : Vérifie le nouveau chemin.**

```bash
pwd
```

Le chemin affiché doit se terminer par `/af-shell-practice`.

**Étape 6 : Reviens au dossier parent.**

```bash
cd ..
```

**Étape 7 : Vérifie que le dossier est bien là.**

```bash
ls
```

Repère `af-shell-practice` dans la liste.

## 4. Si quelque chose ne fonctionne pas

Ne relance pas des commandes au hasard. Reviens à une vérification simple :

| Ce que tu vois                                | Ce que tu vérifies                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| « Le dossier n'existe pas » ou `PathNotFound` | Affiche le dossier courant (`pwd` ou `Get-Location`), liste son contenu, puis vérifie l'orthographe du nom.                     |
| « Accès refusé »                              | Vérifie que tu travailles dans ton dossier personnel. Ne relance pas le terminal en administrateur pour contourner le problème. |
| La commande n'est pas reconnue                | Vérifie que tu as choisi le bon parcours : Bash/zsh ou PowerShell. Les syntaxes ne sont pas interchangeables.                   |
| Tu ne sais plus où tu es                      | Exécute uniquement `pwd` ou `Get-Location`. Cette commande ne modifie rien : elle affiche ta position.                          |

Si tu as un nom de dossier avec des espaces, utilise les guillemets indiqués plus haut. Si le problème continue, arrête-toi et demande de l'aide avec le message d'erreur exact.

## 5. Les règles de sécurité à garder

- Vérifie ton dossier courant avant de créer, modifier ou lancer un fichier.
- Pratique dans `af-shell-practice`, pas dans le dossier du curriculum ni dans un projet important.
- N'ouvre pas le terminal en administrateur pour un exercice de navigation.
- Aucune commande de suppression n'est nécessaire ici : n'utilise pas `rm`, `Remove-Item`, `del` ou `rmdir` pour « nettoyer » ton espace de pratique.
- Ne lance pas une commande trouvée en ligne si tu ne sais pas ce qu'elle modifie. Lis-la et vérifie son contexte avant de l'exécuter.

**Pourquoi cette prudence ?** Une commande lancée depuis le mauvais dossier peut créer ou modifier un fichier au mauvais endroit. Dans un vrai projet, cela peut écraser une configuration, toucher un mauvais environnement ou compliquer un diagnostic. Vérifier son emplacement est un réflexe simple qui évite des dégâts très bêtes.

## 6. Ancrage terrain : Kintana

Imagine qu'un membre de l'équipe reprend le travail sur Kintana après un incident. Avant d'ouvrir un fichier de configuration ou de lancer un script, il doit vérifier le dossier courant et identifier le bon répertoire du projet. Sinon, il risque de lire une configuration différente ou d'exécuter une commande au mauvais endroit.

Ici, Kintana sert uniquement de contexte pour comprendre pourquoi la navigation compte. **Tu ne dois pas cloner Kintana, installer quoi que ce soit, ouvrir un `SETUP.md` supposé exister ni produire un livrable séparé.** La pratique demandée reste le petit espace local `af-shell-practice`.

## 7. Vérifie que tu as acquis le geste

Tu as terminé cette leçon lorsque tu peux montrer, dans ton terminal :

1. le chemin affiché dans ton dossier personnel ;
2. le dossier `af-shell-practice` visible dans la liste ;
3. le chemin qui se termine par `af-shell-practice` après y être entré ;
4. le retour au dossier parent avec `..` ;
5. une explication simple de la différence entre terminal et shell.

Tu n'as pas besoin d'une capture d'écran, d'un rapport, d'un commit Git ou d'une mission Kintana. Cette vérification confirme le geste de base ; elle n'ajoute pas de gate cachée au parcours.

## Ce qu'on garde pour plus tard

| Notion                                                       | Priorité proposée                | Pourquoi elle attend                                                                                                                |
| ------------------------------------------------------------ | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Reconnaître `grep` ou `Select-String` dans une documentation | P3 : à comprendre et reconnaître | La recherche dans les fichiers sera utile lorsqu'une activité demandera d'inspecter un projet ou des logs.                          |
| Recherche récursive, pipes et redirections                   | P4 : complémentaire ou différé   | Ces commandes combinent plusieurs opérations ; elles seront plus claires avec un besoin concret et des règles de sécurité adaptées. |
| Copier, déplacer ou supprimer des fichiers depuis le shell   | P4 : complémentaire ou différé   | Ces opérations peuvent modifier ou détruire des données ; elles méritent une pratique dédiée dans un contexte contrôlé.             |
| Scripts shell et automatisation                              | P4 : complémentaire ou différé   | Il faut d'abord être à l'aise avec les commandes simples et leurs effets.                                                           |

Tu n'as pas à mémoriser ces commandes pour continuer. Garde simplement en tête qu'elles existent ; AF les reprendra au moment utile.

<!-- AF-DIAGRAM:setup -->

## Repère visuel : retrouver son chemin

```text
Ouvrir une application de terminal
              |
              v
       Le shell est prêt
              |
              v
       Afficher le dossier courant
              |
              v
          Lister le contenu
              |
              v
        Entrer dans un dossier
              |
              v
       Vérifier le nouveau chemin
              |
              v
        Revenir au dossier parent
```

<!-- AF-LESSON-PROFILE: setup -->

## Le mécanisme, sans magie

1. Tu écris une commande dans le terminal.
2. Le shell interprète cette commande (il comprend sa syntaxe et détermine l'action à effectuer).
3. La commande lit ou modifie le contexte de travail selon son rôle.
4. Le résultat ou le message d'erreur apparaît dans le terminal.

Le terminal n'est pas une boîte magique : il affiche le résultat réel de ce que le shell et les programmes ont fait. Si tu ne sais plus où tu es, commence par afficher le dossier courant au lieu de deviner.

## Prochaine étape

Poursuis avec [`02-install.md`](02-install.md), puis [`03-day_one.md`](03-day_one.md), dans l'ordre indiqué par [`README.md`](README.md). Le but de cette leçon est atteint : tu sais vérifier ton emplacement, lister le contenu et naviguer vers un dossier sans toucher à un projet au hasard.

## Références techniques

- Microsoft Learn : [`Get-Location`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location), [`Set-Location`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location), [`Get-ChildItem`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem) et [`New-Item`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item).
- GNU Coreutils : [`pwd`](https://www.gnu.org/software/coreutils/manual/html_node/pwd-invocation.html), [`ls`](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html) et [`mkdir`](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html).

Les références décrivent les commandes citées. Le parcours Bash/zsh a été exécuté dans un environnement Bash de contrôle ; PowerShell n'était pas disponible pour une exécution locale pendant cette révision. La syntaxe PowerShell a été confrontée à la documentation Microsoft, sans prétendre à un test sur chaque version de Windows ou chaque configuration utilisateur.
