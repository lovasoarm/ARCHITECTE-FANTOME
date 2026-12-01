---
perishability_id: PER-0001
stability: perissable
acte: comprendre
cognitive_level: L1
perturbation_modes: [consigne_simple, premiere_execution]
anti_recipe_key: consigne_simple+premiere_execution
transfer_distance: low
assessment_role: instructional_checkpoint
source_verified_on: "2026-12-01"
freshness_status: "verified_current"
source_type: primary
source_url: "https://nodejs.org/en/download/archive/v22.23.5"
review_interval: "1 mois"
review_due: "2027-01-01"
source_scope: "Publication officielle de Node.js 22.23.5, archive de ses installateurs et binaires, calendrier officiel des branches Node.js 22.x, 24.x et 26.x. La revue confirme les versions et statuts cités ; elle ne prétend pas avoir exécuté les installateurs sur chaque système d'exploitation."
provenance_note: "V6.5, 2026-12-01 : vérification ciblée des sources primaires. La version 22.23.5 est le correctif de sécurité publié pour la branche 22 le 11 novembre 2026. Cette vérification ne vaut ni test d'installation sur tous les OS, ni validation de compatibilité de tous les projets AF. Revoir avant l'échéance en cas de nouvelle publication de sécurité, de modification du calendrier officiel ou de changement du runtime de référence."
canonical_resource: null
source_access_status: "OFFICIAL_NODE_22_23_5_ARCHIVE_AND_RELEASE_SCHEDULE_RETRIEVED_2026-12-01"
claim_alignment_status: "NODE_22_23_5_SECURITY_RELEASE_AND_BRANCH_STATUS_CONFIRMED_2026-12-01"
source_review_status: "SCOPED_CURRENT_REFERENCE_REVIEW_COMPLETE_2026-12-01"
claim_reviewed_on: "2026-12-01"
---

# Installer Node.js et préparer son éditeur

> **Briefing Crazydevs :** avant de programmer, prépare les deux outils dont tu as réellement besoin : un éditeur pour écrire ton fichier et Node.js pour l'exécuter. Le reste attendra son utilité.

Temps indicatif : 5 à 10 minutes, hors téléchargement.

**Priorité maintenant :** installer Node.js et disposer d'un éditeur capable d'enregistrer un fichier `.js`.

## 1. Les deux outils nécessaires

### Node.js : exécuter ton code

Node.js est un **runtime JavaScript** (le programme qui lit et exécute du JavaScript en dehors du navigateur). Sans lui, ton terminal ne sait pas exécuter la commande `node`.

### Visual Studio Code : écrire ton code

Un **éditeur de code** est un outil qui permet d'écrire, modifier et enregistrer des fichiers de programmation. **Visual Studio Code (VS Code)** est l'éditeur recommandé par AF ; il reste léger et suffit pour les premières activités.

1. Ouvre le [site officiel de VS Code](https://code.visualstudio.com/Download).
2. Télécharge la version correspondant à ton système : Windows, macOS ou Linux.
3. Lance l'installation et conserve les options proposées par défaut.
4. Ouvre VS Code une fois l'installation terminée.

Si VS Code est déjà installé, ne le réinstalle pas. Un autre éditeur de texte peut aussi dépanner, mais utilise de préférence VS Code pour suivre les captures et les consignes d'AF.

**Tu n'as besoin d'aucune extension maintenant.** ESLint, Prettier, Error Lens et GitLens pourront être ajoutées lorsqu'une activité expliquera leur utilité.

## 2. Version Node.js retenue par AF

AF conserve la branche **Node.js 22** pour cette édition, mais utilise désormais son correctif **22.23.5**. Cette version a été publiée le **11 novembre 2026** dans une mise à jour de sécurité qui corrige notamment plusieurs vulnérabilités de niveau élevé. Installer un correctif antérieur laisserait donc de côté cette mise à jour de sécurité.

Au 1er décembre 2026, Node 22.x et 24.x sont en **Maintenance LTS** (ils reçoivent surtout des corrections importantes et de sécurité), tandis que Node 26.x est en **Active LTS** (il reçoit aussi des évolutions jugées compatibles). La dernière version publiée de la branche 26 est 26.13.1, publiée le 11 novembre 2026. AF ne bascule pas automatiquement sur Node 26 : changer de branche majeure peut modifier le comportement des outils et des projets, et cette compatibilité doit être testée avant d'être annoncée.

**La version à installer pour cette édition : `22.23.5`.** La branche 22 est annoncée en fin de support le **30 avril 2027** ; AF devra donc réexaminer son choix avant cette date. Consulte les [releases Node.js 22](https://nodejs.org/en/download/archive/v22.23.5), le [calendrier officiel des versions](https://github.com/nodejs/Release#release-schedule) et la [publication de sécurité du 11 novembre 2026](https://nodejs.org/en/blog/release/v22.23.5).

Choisis une seule méthode d'installation ci-dessous. Évite de mélanger un installeur classique et un gestionnaire de versions : plusieurs installations peuvent rendre difficile de savoir laquelle répond à la commande `node`.

## 3. Installer Node.js selon ton système

### Windows : méthode A : installeur officiel

C'est la méthode la plus simple si tu n'as pas besoin de changer souvent de version.

1. Ouvre l'[archive officielle Node.js 22.23.5](https://nodejs.org/en/download/archive/v22.23.5).
2. Dans **Installer Packages**, télécharge le fichier Windows `.msi` qui correspond à ton ordinateur : généralement **x64** pour un PC Windows 64 bits ; **ARM64** pour un PC Windows avec processeur ARM.
3. Lance le fichier téléchargé et conserve les options par défaut.
4. Ferme puis rouvre PowerShell.
5. Passe à la vérification de la section 4.

Avec cette méthode, n'exécute pas `nvm install` ni `nvm use` : l'installeur a déjà installé Node.js.

### Windows : méthode B : nvm-windows

`nvm-windows` est un **gestionnaire de versions** (un outil qui permet d'installer plusieurs versions de Node.js et de choisir celle à utiliser). Choisis-le seulement si tu as une vraie raison de changer de version selon les projets.

1. Suis la [documentation officielle de nvm-windows](https://github.com/coreybutler/nvm-windows#installation--upgrades).
2. Ferme puis rouvre PowerShell.
3. Exécute ces commandes une par une :

```powershell
nvm install 22.23.5
nvm use 22.23.5
```

4. Passe à la vérification de la section 4.

Avec `nvm-windows`, indique toujours la version dans la commande. Ne pars pas du principe que l'outil lit automatiquement le fichier `.nvmrc`.

### macOS / Linux : nvm

`nvm` permet d'installer et de sélectionner une version de Node.js sans remplacer manuellement les fichiers du système.

1. Suis les instructions du [dépôt officiel de nvm](https://github.com/nvm-sh/nvm#installing-and-updating) adaptées à ton terminal.
2. Ferme puis rouvre le terminal.
3. Vérifie que `nvm` répond :

```bash
nvm --version
```

4. Installe puis sélectionne la version AF :

```bash
nvm install 22.23.5
nvm use 22.23.5
```

5. Passe à la vérification de la section 4.

Si la commande `nvm` n'est pas reconnue, l'installation de nvm n'est pas terminée ou ton terminal n'a pas rechargé sa configuration. Reprends uniquement les instructions d'installation de nvm avant de continuer.

## 4. Vérifier l'installation

Ouvre PowerShell ou ton terminal habituel, puis exécute :

```text
node -v
```

La version attendue est :

```text
v22.23.5
```

Vérifie ensuite que Node.js peut exécuter une instruction :

```text
node -e "console.log('node ok')"
```

Le terminal doit afficher :

```text
node ok
```

**Les deux contrôles doivent réussir.** Le premier confirme la version sélectionnée ; le second confirme que Node.js arrive à exécuter du JavaScript.

Si `node` est introuvable, ferme et rouvre ton terminal. Si la mauvaise version s'affiche, vérifie la méthode choisie et sélectionne `22.23.5` avec cette même méthode. Ne réinstalle pas plusieurs fois au hasard.

## 5. Ce que `.nvmrc` et `engines` veulent dire

Tu peux rencontrer ces deux réglages dans les fichiers d'un projet. Tu n'as pas besoin de les mémoriser aujourd'hui ; retiens seulement qu'ils ne jouent pas exactement le même rôle.

- **`.nvmrc`** contient une version précise, par exemple `22.23.5`. Avec nvm sur macOS/Linux, `nvm use` sans numéro lit ce fichier pour choisir la version. Avec nvm-windows, indique la version explicitement.
- **`engines.node`** dans `package.json` indique une plage de versions acceptées par le projet. Par exemple, `">=22.23.5 <23"` signifie « Node 22.23.5 ou une version ultérieure de la branche 22, mais pas Node 23 ou plus ». Ce n'est donc pas un numéro exact. Selon la configuration de npm, cette indication peut produire un avertissement plutôt que bloquer l'installation.

En clair : `.nvmrc` indique la version à sélectionner ; `engines` décrit les versions que le projet déclare accepter. Si les deux fichiers se contredisent, il faut corriger la configuration du projet au lieu de deviner.

## 6. Ce qui peut attendre

Ces outils seront installés lorsqu'une activité les demandera :

- **npm** : il est livré avec Node.js. Tu l'utiliseras pour installer les dépendances d'un projet (les bibliothèques dont son code a besoin).
- **Git** : il sert à suivre les changements du code et à collaborer. Il n'est pas nécessaire pour exécuter ton premier fichier.
- **Docker** : il sert à lancer des applications dans des environnements isolés. Il n'est pas nécessaire ici.
- **Extensions VS Code** : elles ajoutent des fonctions à l'éditeur, mais aucune n'est requise pour le premier fichier.

N'installe pas ces outils « au cas où ». Chaque outil ajouté trop tôt apporte aussi ses propres réglages et ses éventuelles erreurs.

## Dépannage minimal

- **`node` n'est pas reconnu :** ferme puis rouvre le terminal. Si le problème persiste, reprends l'installation avec la méthode choisie.
- **La version affichée n'est pas `v22.23.5` :** vérifie si tu as utilisé l'installeur Windows ou un gestionnaire de versions. Sélectionne ensuite la version avec cette même méthode.
- **Plusieurs installations semblent se mélanger :** ne lance pas une nouvelle installation au hasard. Vérifie d'abord quelle méthode est active et évite de mélanger le `.msi` et nvm.
- **Une commande réclame des droits administrateur :** ne relance pas systématiquement le terminal en administrateur. Lis le message d'erreur et identifie le dossier concerné avant de modifier les permissions.
- **Sous macOS/Linux :** n'utilise pas `sudo npm install -g` pour contourner automatiquement un problème de permissions. Les premières activités ne demandent aucune installation globale npm.

## Repère Kintana

[Kintana](../../06-ANNEXES-TRANSVERSES/77-FIL-ROUGE-KINTANA/README.md) est un **cas d'étude fictif** utilisé dans plusieurs parties d'AF. Dans cette archive, ses ressources décrivent le contexte, les règles et l'architecture ; elles ne constituent pas un dépôt d'application exécutable à cloner.

Tu n'as donc rien à cloner, installer, configurer ou transférer pour Kintana pendant Getting Started. Une mission de préparation d'environnement sur un véritable projet sera proposée uniquement lorsqu'un projet exécutable et ses fichiers de configuration seront disponibles.

## Repère visuel : de l'installation au premier résultat

```text
Installer Node.js et VS Code
             |
             v
Vérifier node -v
             |
             v
Exécuter une instruction de test
             |
             v
Créer le fichier .js dans VS Code
             |
             v
Lancer node fichier.js
             |
             v
Lire le résultat dans le terminal
```

## Sortie de cette étape

Tu peux passer à [`03-day_one.md`](03-day_one.md) lorsque :

1. VS Code ou un autre éditeur est installé et peut enregistrer un fichier `.js` ;
2. `node -v` affiche `v22.23.5` ;
3. `node -e "console.log('node ok')"` affiche `node ok`.

Cela prouve que ton éditeur est prêt et que Node.js exécute une instruction. Cela ne prouve pas encore que Git fonctionne, que les dépendances d'un projet sont installées ou qu'une application complète peut être déployée. Chaque outil aura sa propre vérification lorsqu'il deviendra nécessaire.
