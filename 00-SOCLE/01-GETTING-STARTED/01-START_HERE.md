---
stability: stable
cognitive_level: L1
perturbation_modes: [consigne_simple, premiere_execution]
anti_recipe_key: consigne_simple+premiere_execution
transfer_distance: low
assessment_role: instructional_checkpoint
---

> **BRIEFING CRAZYDEVS :** avant d'envoyer un système sur le terrain, on vérifie qu'il démarre, qu'on comprend son comportement et qu'on sait réagir à un premier problème. Ici, même principe : pas besoin de maîtriser toute l'ingénierie pour écrire et exécuter ton premier fichier.

# START HERE : ton premier départ

Bienvenue dans **ARCHITECTE-FANTOME**.

Tu commences au niveau zéro ? Parfait. Tu peux démarrer sans avoir déjà programmé, utilisé Git, ouvert un terminal ou étudié l'architecture logicielle.

Tu vas simplement préparer ton environnement, apprendre à te déplacer dans ton ordinateur et exécuter ton premier fichier JavaScript.

Le dépôt AF contient beaucoup de ressources. Certaines sont destinées aux ingénieurs expérimentés, aux systèmes distribués, au Cloud et à l'IA. **Tu n'as absolument pas besoin de les ouvrir maintenant.**

On avance dans l'ordre. Une étape, une pratique, une preuve.

## 1. Ton premier parcours : le noyau obligatoire

Suis ces quatre étapes dans cet ordre.

### Étape 1 : comprendre pourquoi tu commences ici

Lis [`01A-00-why-getting-started.md`](01A-00-why-getting-started.md).

Tu découvriras pourquoi un environnement de travail doit être préparé avant de commencer à construire un logiciel.

Tu n'as pas besoin de mémoriser le vocabulaire technique. Comprends simplement le problème que cette étape cherche à éviter.

### Étape 2 : apprendre à te repérer dans le terminal

Ouvre ton application de terminal et suis [`04-shell_survival.md`](04-shell_survival.md).

Le terminal est l'application dans laquelle tu écris des commandes. Le shell est le programme qui interprète ces commandes (par exemple PowerShell, Bash ou zsh).

Ton objectif :

- savoir dans quel dossier tu te trouves ;
- afficher le contenu d'un dossier ;
- entrer dans un autre dossier ;
- revenir au dossier précédent.

Tu n'as pas à apprendre des dizaines de commandes. Ces quatre gestes suffisent pour commencer.

### Étape 3 : préparer ton environnement

Suis [`02-install.md`](02-install.md).

Tu vas préparer :

- Node.js (le runtime, c'est-à-dire le programme qui exécute ton JavaScript en dehors du navigateur) ;
- ton éditeur de code ;
- les commandes nécessaires pour vérifier que ton installation fonctionne.

**Important :** respecte la version de Node.js indiquée dans le guide d'installation et dans les fichiers de configuration AF. Ne remplace pas toi-même la version de référence par une autre simplement parce qu'elle est plus récente. Une migration de version doit être vérifiée, pas improvisée.

### Étape 4 : ton premier fichier JavaScript

Ouvre [`03-day_one.md`](03-day_one.md).

Tu vas réaliser ton premier cycle de travail :

1. créer un fichier JavaScript ;
2. écrire quelques instructions ;
3. exécuter le fichier avec Node.js ;
4. observer une erreur de syntaxe (une instruction que JavaScript ne parvient pas à analyser) ;
5. comprendre le problème et corriger le fichier ;
6. relancer le programme et vérifier le résultat.

C'est ton premier contact avec le debugging (la recherche et la correction d'un problème dans un programme).

**Voilà.** Tu viens de construire ta première boucle de travail logiciel : écrire, exécuter, observer, corriger.

Tu n'as pas besoin de Git, GitHub, Docker ou d'un gestionnaire de paquets pour réaliser ce premier exercice.

## 2. Savoir ce qui est important maintenant

Toutes les ressources d'AF n'ont pas la même importance, et toutes les compétences ne doivent pas être maîtrisées au même moment.

Une compétence peut être fondamentale pour ton futur métier sans être nécessaire aujourd'hui.

### Comprendre les priorités Crazydev

| Priorité | Signification | Ce que tu dois faire |
|---|---|---|
| P1 | Fondamental à maîtriser | Comprendre, pratiquer, expliquer et produire la preuve attendue. |
| P2 | Important à savoir appliquer | Savoir pourquoi et quand l'utiliser, puis pratiquer dans un contexte réaliste. |
| P3 | À comprendre et reconnaître | Comprendre l'idée, reconnaître les situations concernées et connaître les limites principales. |
| P4 | Complémentaire, différé ou facultatif | Le reporter sans culpabiliser jusqu'à ce qu'il devienne utile. |
| P5 | Référence et culture technique | Savoir retrouver l'information au besoin, sans la mémoriser. |

Ces priorités sont des repères pédagogiques. Elles ne remplacent pas les statuts officiels du curriculum et ne créent aucune nouvelle gate (condition supplémentaire de validation).

### Les priorités de Getting Started

| Ressource / compétence | Importance pour le GOD OBJECTIF | Priorité maintenant | Profondeur attendue |
|---|---|---|---|
| Navigation dans le terminal | P1 | P1 | Appliquer avec guide, puis refaire seul les quatre gestes essentiels. |
| Node.js et environnement | P3 | P1 | Installer avec le guide, vérifier la version et comprendre le rôle du runtime. |
| Premier cycle de debugging | P1 | P1 | Exécuter, observer une erreur, la corriger et expliquer le résultat. |
| Git | P1 | P4 | Apprendre le cycle local avant une activité qui l'exige. |
| Gestionnaires de paquets | P1 | P4 | Comprendre leur rôle et savoir installer les dépendances d'un projet lorsqu'il le demande. |
| Sécurité personnelle | P1 | P4 | Étudier avant de manipuler des comptes professionnels, des clés ou des secrets réels. |
| `package.json` | P3 | P4 | Comprendre les principaux champs lorsqu'un projet utilise ce fichier. |
| Challenge 95 | P4 | P4 | Auto-vérification facultative après le premier passage. |
| Checkpoint Pack 97 | P4 | P4 | Vérification complémentaire différée, sans gate supplémentaire. |
| Grimoire 90 | P5 | P5 | Retrouver une information au besoin. |
| Mode Survie 09 | P4 | P4 | Consulter comme parcours accéléré facultatif, sans remplacer la route CORE. |

**Comment lire ce tableau :**

- « Importance pour le GOD OBJECTIF » indique la valeur de la compétence dans ta trajectoire professionnelle à long terme.
- « Priorité maintenant » indique ce qui mérite réellement ton attention à l'étape actuelle.
- « Profondeur attendue » indique jusqu'où tu dois apprendre la notion.

**Pourquoi ces deux colonnes diffèrent :** le terminal, Git, la gestion des dépendances et la sécurité sont des capacités fondamentales à long terme (P1 pour le GOD OBJECTIF), mais Git, les gestionnaires de paquets et la sécurité restent différés dans ce premier passage (P4 maintenant), car ils ne sont pas nécessaires pour exécuter le premier fichier JavaScript. Node.js est P1 maintenant parce que ce parcours l'utilise ; le choix de Node comme runtime précis reste P3 à long terme, car d'autres projets utilisent d'autres environnements d'exécution.

Exemple : Git est fondamental dans le travail logiciel (P1 pour le GOD OBJECTIF), mais il ne bloque pas l'exécution de ton premier fichier JavaScript (P4 maintenant). Tu l'apprendras avant la première activité qui en a réellement besoin, pas avant ce premier exercice.

Une ressource différée n'est pas abandonnée. Elle attend simplement le bon moment dans la progression.

## 3. Ta sortie du noyau : ce que tu dois réellement savoir faire

Tu peux terminer Getting Started lorsque tu es capable de :

- [ ] Ouvrir un terminal et te déplacer dans les dossiers.
- [ ] Exécuter `node -v` et reconnaître la version de Node.js installée.
- [ ] Créer un fichier `.js` et l'exécuter avec Node.js.
- [ ] Repérer une erreur de syntaxe simple.
- [ ] Corriger cette erreur et vérifier que le programme fonctionne ensuite.

Il ne s'agit pas de connaître toutes les commandes ni de réciter une définition. Tu dois avoir réalisé ces opérations et comprendre globalement ce qui s'est passé.

### Ta première preuve

Garde une trace courte de ton travail dans un fichier texte local ou dans ton journal personnel.

Tu peux utiliser cette structure :

```text
PREMIER CYCLE : GETTING STARTED

Date :
Système utilisé :
Terminal / shell :
Version Node.js :

Commande exécutée :
Résultat observé :

Erreur rencontrée :
Cause identifiée :
Correction effectuée :

Ce que j'ai compris :
Ce qui me reste à éclaircir :
```

Une note honnête suffit.

**Aucun compte GitHub, dépôt distant, commit, capture d'écran ou portfolio n'est nécessaire.**

Ne fabrique jamais une preuve pour cocher une case. Si une opération n'a pas été réalisée, indique simplement qu'elle reste à faire.

Cette trace est une preuve pédagogique locale, pas une expérience professionnelle en production.

## 4. Ce qui vient après

Une fois le noyau de démarrage terminé, suis la progression officielle :

**Getting Started → Prologue → Référentiel → Fundamentals**

### Première destination : le Prologue

Ouvre [`02-PROLOGUE`](../02-PROLOGUE/README.md).

Tu vas découvrir la logique du parcours, ses objectifs et commencer à identifier un domaine candidat (un sujet que tu pourrais étudier et développer progressivement).

Tu n'as pas besoin de savoir concevoir un système ou de choisir définitivement ton fil rouge.

### Deuxième destination : le Référentiel

Après le Prologue, ouvre [`03-REFERENTIEL`](../03-REFERENTIEL/README.md).

Tu apprendras à comprendre les compétences, suivre ta progression et reconnaître ce que tu sais réellement faire ou ce qu'il te reste à apprendre.

### Troisième destination : Fundamentals

Ensuite, ouvre [`04-FUNDAMENTALS`](../04-FUNDAMENTALS/README.md).

C'est là que commence la construction progressive de tes fondations en JavaScript et en raisonnement logiciel.

Suis son ordre canonique. Ne commence pas Problem Solving avant d'avoir terminé le parcours Fundamentals prévu pour cette étape.

**Ne saute pas les étapes intermédiaires simplement parce que tu as envie de coder directement.** Elles servent à construire des repères qui te seront utiles pendant tout le reste d'AF.

## 5. Si tu bloques

Un problème d'installation ou une commande qui échoue ne signifie pas que tu n'es pas fait pour le développement.

Un ingénieur ne résout pas un incident en recommençant tout son système au hasard.

Procède ainsi :

1. Relis la consigne exacte de l'étape où tu bloques.
2. Relève la commande exécutée et le message d'erreur.
3. Consulte le dépannage de [`02-install.md`](02-install.md) ou de [`04-shell_survival.md`](04-shell_survival.md), selon le problème.
4. Note ce que tu observes et reprends uniquement l'étape concernée.

Pour une difficulté qui dépasse ce module, consulte [Où chercher de l'aide](../../06-ANNEXES-TRANSVERSES/02-OU-CHERCHER-DE-L-AIDE.md).

Ne publie jamais de mot de passe, de clé privée, de token ou de donnée sensible pour demander de l'aide.

Tu n'as pas à recommencer tout le parcours pour une seule erreur.

## 6. Quelques ressources que tu retrouveras plus tard

Le dossier contient d'autres ressources utiles. Voici leur rôle, pour que tu saches qu'elles existent sans te sentir obligé de les ouvrir :

- [`00-PREREQUIS.md`](00-PREREQUIS.md) : auto-test d'entrée. Aucun acquis préalable n'est attendu.
- [`05-git_101.md`](05-git_101.md) : apprendre à suivre et enregistrer les modifications de ton code.
- [`06-package_managers.md`](06-package_managers.md) : comprendre comment un projet utilise des bibliothèques et des dépendances.
- [`07-devsec_perso.md`](07-devsec_perso.md) : protéger tes comptes, tes clés et tes secrets.
- [`08-PACKAGE_JSON_README.md`](08-PACKAGE_JSON_README.md) : apprendre à lire la configuration d'un projet Node.js.
- [`09-ROUTE-SURVIE.md`](09-ROUTE-SURVIE.md) : parcours accéléré facultatif orienté employabilité.
- [`95-challenge.md`](95-challenge.md) : vérification facultative après ton premier passage.
- [`97-CHECKPOINT-PACK`](97-CHECKPOINT-PACK/README.md) : ressources complémentaires de vérification, différées et non bloquantes.
- [`90-grimoire.md`](90-grimoire.md) : mémo à consulter lorsque tu recherches une information.

Tu n'as pas besoin de les terminer pour sortir du noyau obligatoire.

### Et Kintana ?

[Kintana](../../06-ANNEXES-TRANSVERSES/77-FIL-ROUGE-KINTANA/README.md) est un cas d'étude pédagogique commun utilisé progressivement dans AF.

Dans ce module, il sert uniquement de contexte illustratif. Tu n'as pas à installer Kintana, cloner un dépôt, développer un produit ou réaliser une mission métier pour terminer Getting Started.

Ses activités pratiques viendront lorsque les prérequis correspondants seront acquis.

## La règle du départ

**N'essaie pas de devenir ingénieur avant d'avoir écrit et exécuté ton premier fichier.**

Avance par séance. Travaille la ressource de l'étape actuelle, pratique ce qu'elle enseigne et garde une trace de ce que tu as réellement appris.

Tu peux prendre plusieurs jours ou plusieurs semaines pour cette première étape. Il n'existe aucune obligation de terminer le module en sept jours.

Le but n'est pas d'avancer vite pour remplir des cases. Le but est de construire des fondations qui tiennent quand les problèmes deviennent sérieux.

**Un premier fichier exécuté vaut mieux que quinze dossiers ouverts sans rien comprendre.**

Bienvenue dans AF. Le terrain commence ici.
