---
perennite: evolutif
stability: evolutif
duree_de_vie_estimee: "2-3 ans pour les principes ; détails d’outillage à vérifier à chaque mise à jour"
raison: "Les principes de diagnostic restent utiles, mais les outils et leurs versions évoluent."
acte: comprendre
cognitive_level: L1
perturbation_modes: [consigne_simple, premiere_execution]
anti_recipe_key: consigne_simple+premiere_execution
transfer_distance: low
assessment_role: instructional_checkpoint
freshness_status: "not_verified"
source_verified_on: null
source_type: "internal"
canonical_resource: "00-SOCLE/01-GETTING-STARTED/01-START_HERE.md"
source_url: null
source_scope: "Rôle pédagogique de Getting Started et cohérence avec les ressources internes du module. Les versions d’outils sont définies dans 02-install.md et doivent être vérifiées séparément."
provenance_note: "Ce fichier explique pourquoi le module existe. Il ne certifie pas les versions des outils, leur sécurité, ni l’exécution des installations sur chaque système."
---

> **Briefing Crazydevs :** avant de chercher pourquoi un programme tombe, vérifie d’abord que l’outil chargé de le lancer est bien présent. Sinon, tu risques de réparer le mauvais problème.

# Pourquoi Getting Started ?

Temps de lecture indicatif : 3 minutes.

## Le vrai problème

Tu écris ton premier fichier JavaScript. Tu lances une commande. Rien ne démarre.

Est-ce que ton code est faux ? Est-ce que Node.js manque ? Est-ce que le terminal ne trouve pas la commande ? À ce stade, ces problèmes peuvent se ressembler, mais ils n'ont pas la même cause.

C'est précisément pour éviter cette confusion que le parcours commence par **Getting Started** : avant d'apprendre à construire un logiciel, tu apprends à vérifier que ta machine peut exécuter le premier exercice.

## Ce que tu prépares

Ton environnement de travail est l'ensemble des éléments nécessaires pour réaliser une activité : ton système, ton terminal, ton éditeur et les outils demandés.

Quelques mots à connaître :

- **Terminal** : l'application dans laquelle tu écris des commandes.
- **Shell** : le programme qui interprète ces commandes, par exemple PowerShell, Bash ou zsh.
- **Runtime** : le programme qui exécute un langage. Ici, Node.js exécute le JavaScript en dehors du navigateur.
- **Version de référence** : la version choisie par AF pour que les exercices d'une même édition utilisent le même point de départ.
- **Environnement reproductible** : environnement dont les outils et les étapes sont assez précisément définis pour réduire les différences entre deux exécutions. Cela ne garantit pas, à lui seul, que deux machines sont identiques.

Tu n'as pas besoin de mémoriser ces définitions maintenant. Tu dois surtout comprendre quel élément fait quoi.

## Pourquoi ne pas commencer directement par JavaScript ?

Parce qu'il faut pouvoir distinguer deux familles de problèmes.

| Ce que tu observes | Où chercher d'abord |
|---|---|
| La commande `node` est introuvable. | Installation ou configuration de l'environnement. |
| Node démarre, mais signale une erreur de syntaxe. | Le fichier JavaScript et la ligne indiquée. |
| Le programme s'exécute, mais le résultat est inattendu. | Le comportement du code et les données utilisées. |

Cette séparation évite de modifier ton code quand le problème vient de l'installation, ou de réinstaller Node alors que l'erreur se trouve dans le fichier.

## Le parcours du premier lancement

```text
Ton fichier .js
      |
      v
La commande node fichier.js
      |
      v
Node.js lit et exécute le fichier
      |
      v
Le terminal affiche le résultat ou une erreur
```

Ce schéma représente un premier cycle d'exécution. Il ne décrit ni la livraison d'une application, ni son déploiement en production.

## Ce que contient ce dossier

- [`04-shell_survival.md`](04-shell_survival.md) : apprendre à te repérer dans le terminal et à te déplacer entre les dossiers.
- [`02-install.md`](02-install.md) : installer la version Node.js retenue pour cette édition d'AF et vérifier que la commande fonctionne. La version de référence est définie dans ce guide et dans les fichiers de configuration concernés. Ne la change pas seul pour suivre un numéro plus récent.
- [`03-day_one.md`](03-day_one.md) : créer et exécuter ton premier fichier, observer une erreur simple, la corriger et vérifier le résultat.
- [`01-START_HERE.md`](01-START_HERE.md) : suivre l'ordre du parcours et retrouver les critères de sortie du noyau.

Git, les gestionnaires de paquets, Docker, les dépendances d'un projet et le déploiement ne sont pas nécessaires pour ce premier lancement. Tu les apprendras lorsque la progression en aura besoin. Installer des outils « au cas où » ajoute des causes possibles de panne sans t'aider à réaliser le premier exercice.

## Ce que cette étape prouve, et ce qu'elle ne prouve pas

Lorsque `node -v` affiche une version, cela confirme que la commande Node.js répond dans le terminal utilisé et indique la version sélectionnée. Cela ne prouve pas que Git fonctionne, que les dépendances d'un projet sont installées, que ton code est correct ou qu'une application peut être déployée.

La vérification de `node -v` est expliquée et réalisée dans [`02-install.md`](02-install.md). Elle constitue un contrôle de l'environnement, pas une preuve de maîtrise de JavaScript.

## Repère Kintana

[Kintana](../../06-ANNEXES-TRANSVERSES/77-FIL-ROUGE-KINTANA/README.md) est un cas d'étude fictif utilisé dans plusieurs parties d'AF (un même système sert de contexte pour observer différents problèmes d'ingénierie).

À cette étape, Kintana sert uniquement de repère. Tu n'as pas à cloner son dépôt, installer ses dépendances ou développer une fonctionnalité pour terminer Getting Started.

## Ta sortie de module

Ce fichier explique la raison du départ. **Il ne crée pas une gate supplémentaire** (une condition de passage en plus).

Les critères de sortie sont ceux de [`01-START_HERE.md`](01-START_HERE.md) : savoir te déplacer dans le terminal, vérifier Node.js, créer et exécuter un fichier `.js`, repérer une erreur de syntaxe simple, la corriger et vérifier que le programme fonctionne ensuite.

Si l'installation bloque, retourne à [`02-install.md`](02-install.md). Si le premier fichier ne fonctionne pas, reprends [`03-day_one.md`](03-day_one.md) et observe le message exact avant de changer quoi que ce soit.

**L'objectif n'est pas d'installer dix outils. C'est de retirer les obstacles inutiles pour que ton premier vrai problème soit un problème de programmation, pas une chasse au terminal.**
