---
stability: evolutif
acte: navigation
route: survie
cognitive_level: L3
assessment_role: instructional_support
---

# MODE SURVIE : choisir les preuves utiles sans casser la route canonique

> **SCÈNE CRAZYDEVS :** tu prépares une équipe pour une mission urgente. Tu sélectionnes les compétences qui doivent être solides maintenant, mais tu ne retires pas les portes de sécurité du parcours. Accélérer la préparation ne signifie pas désactiver les contrôles.

## 1. La promesse, sans vendre du rêve

Le Mode Survie est une **vue courte et facultative de certaines preuves déjà présentes dans AF**. Il aide à concentrer l'effort sur les fondations, le cadrage, la construction, les API et les premières pratiques d'exploitation.

Son objectif est de produire plus tôt des preuves utiles dans une conversation professionnelle ou un premier portfolio : un problème compris, un petit système construit, des tests, des décisions expliquées et des limites connues.

**« Employabilité avant maîtrise » ne veut pas dire emploi garanti ni ingénieur autonome sur n'importe quel système.** Une simulation AF reste une simulation. Elle peut montrer un raisonnement et un savoir-faire pratiqué ; elle ne prouve pas à elle seule une expérience en production.

Le Mode Survie :

- réutilise les modules, prérequis, challenges, Boss et preuves déjà présents dans le parcours canonique ;
- donne la priorité à une sélection de ressources déclarées `route: survie` ou marquées « Mode Survie » dans les README de bloc ;
- conserve l'ordre de la [Route 58](../../06-ANNEXES-TRANSVERSES/58-ROUTE-APPRENANT-COHERENTE.md) et les contrôles locaux ;
- permet de différer de la profondeur complémentaire lorsque le README l'autorise.

Il ne crée **ni deuxième curriculum, ni nouveau niveau, ni gate, ni certification parallèle**. Il ne dispense pas automatiquement des validations officielles des paliers.

## 2. Quelle source décide quoi ?

Ne laisse pas cette page devenir une deuxième Route 58. Chaque document garde son rôle :

| Question | Source à suivre |
|---|---|
| Dans quel ordre avancer et quels prérequis respecter ? | [58 : Route apprenant cohérente](../../06-ANNEXES-TRANSVERSES/58-ROUTE-APPRENANT-COHERENTE.md) |
| Quels blocs et paliers existent, et quelles rétrospectives les ferment ? | [`PROGRESSION.md`](../../PROGRESSION.md) et README du bloc concerné |
| Quelles ressources sont prioritaires en Mode Survie ? | Tableau « Mode Survie » du README de bloc ou métadonnée `route: survie` du module |
| Quelle pratique, quel challenge, quel Boss (épreuve de validation locale) ou quelle preuve produire ? | README et consignes du module ou du projet concerné |
| Comment noter la progression déjà démontrée ? | [`PROGRESSION.md`](../../PROGRESSION.md), avec le lien vers la preuve réelle |

**Règle anti-surcharge :** dans un module, suis uniquement sa « première passe » et les pratiques/gates qu'il déclare nécessaires. Les grimoire, approfondissements, transferts et annexes marqués facultatifs ou différés ne deviennent pas automatiquement des devoirs à rattraper.

## 3. La carte du Mode Survie

Les listes ci-dessous montrent les domaines à prioriser. Elles ne remplacent pas l'ordre opérationnel de la Route 58. Quand une dépendance ou une étape antérieure est indiquée par la Route 58 ou par le README local, elle reste à faire, même si son module n'est pas marqué « Survie ».

### Étape A : Socle : savoir travailler sans se précipiter

**Priorité de parcours :**

1. [Getting Started](README.md) : termine uniquement le noyau obligatoire indiqué dans son README : terminal, installation, premier fichier JavaScript, exécution et correction d'une erreur simple.
2. [Prologue](../02-PROLOGUE/README.md) : prends connaissance des règles du parcours et de la manière de progresser par preuve.
3. [Référentiel](../03-REFERENTIEL/README.md) : fais sa première passe dans l'ordre canonique ; une note locale suffit à la sortie demandée.
4. [Fundamentals](../04-FUNDAMENTALS/README.md) : suis sa route canonique et ses critères de sortie. Dans Web Basics, le [minimum accessibilité première interface](../04-FUNDAMENTALS/05_web_basics/46-accessibility-first-pass.md) fait partie du repère de la Route 58.
5. [Problem Solving](../05-PROBLEM-SOLVING/README.md) : termine la première passe et son challenge ; le module est un prérequis immédiat de Mindset.
6. [Mindset](../06-MINDSET/README.md) : termine sa première passe et son challenge. Il n'est pas marqué « Mode Survie » dans le tableau du Socle, mais il est un **prérequis explicite de Problem Hunt**. Son `96-boss-fight.md` est indiqué facultatif après le challenge : ne le transforme pas en deuxième gate.

**À garder en tête :** le [Prologue](../02-PROLOGUE/README.md) et le [Référentiel](../03-REFERENTIEL/README.md) ne sont pas marqués « oui » dans le tableau Mode Survie du Socle, mais la Route 58 les place dans l'entrée canonique. Mindset n'est pas non plus marqué « oui » ; il est néanmoins indispensable avant Problem Hunt. Ce sont des étapes ou dépendances, pas des options que cette page peut supprimer.

### Étape B : Cadrage : choisir le bon problème avant de construire

Le README de `01-CADRAGE` marque les cinq modules ci-dessous « oui » en Mode Survie. Suis cet ordre :

1. [Problem Hunt](../../01-CADRAGE/01-PROBLEM-HUNT/README.md) : qualifier le besoin, les acteurs, les contraintes et les non-objectifs. Prérequis : Prologue et Mindset terminés.
2. [Async](../../01-CADRAGE/02-ASYNC/README.md) : comprendre l'attente et l'exécution asynchrone. À cette étape, consulte le [pont différé de Problem Solving](../05-PROBLEM-SOLVING/99A-PONT.md), prévu ici après Mindset.
3. [Debugging](../../01-CADRAGE/03-DEBUGGING/README.md) : reproduire et diagnostiquer avant de corriger.
4. [Error Handling](../../01-CADRAGE/04-ERROR-HANDLING/README.md) : traiter les erreurs comme des résultats et des contrats explicites.
5. [MVP Split](../../01-CADRAGE/05-MVP-SPLIT/README.md) : choisir le MVP (plus petite version capable de tester une hypothèse importante), sans construire tout le système d'un coup.

Pour chaque module, suis son README : contrôle d'entrée, première passe, challenge et Boss uniquement lorsqu'ils sont annoncés. Après le Boss de MVP Split, la rétrospective [`02A-RETRO-BLOC-1-CADRAGE.md`](../../01-CADRAGE/02A-RETRO-BLOC-1-CADRAGE.md) ferme le palier Cadrage. Elle n'est pas remplacée par une checklist créée ici.

La Route 58 cite aussi le [laboratoire de fondations et de raisonnement 64](../../06-ANNEXES-TRANSVERSES/64-LAB-FONDATIONS-ET-RAISONNEMENT.md). Attention : son front matter porte `route: formation-complete`, pas `route: survie`. Utilise-le comme renfort ciblé si une lacune ou une consigne locale le demande ; ne le transforme pas en devoir ou gate obligatoire du Mode Survie sans décision de maintenance.

### Étape C : Construction : produire, tester et tenir un contrat

Les déclarations de l'archive marquent les modules suivants comme prioritaires pour le Mode Survie :

- [Mini Projects](../../02-CONSTRUCTION/02-MINI-PROJECTS/README.md) ;
- [Testing](../../02-CONSTRUCTION/03-TESTING/README.md) ;
- [API Craft](../../02-CONSTRUCTION/19-API-CRAFT/README.md).

**Mini Projects ne signifie pas « terminer les 19 projets ».** Le [contrôle d'entrée Mini Projects](../../02-CONSTRUCTION/02-MINI-PROJECTS/00-PREREQUIS.md) définit un socle commun, puis un contrôle `READY / NOT READY` propre à chaque projet. Choisis un projet dont les prérequis réels sont acquis ; si le verdict est `NOT READY`, travaille seulement la remédiation indiquée. N'invente pas un projet obligatoire pour cette route et ne saute pas sa Security Gate, ses tests ou son Postmortem lorsqu'ils sont exigés par le projet choisi.

**Ne saute pas les étapes canoniques entre Cadrage et les modules sélectionnés.** La Route 58 donne l'ordre détaillé. Les modules ci-dessous ne sont pas tous marqués `route: survie` : certains sont des étapes de soutien ou des dépendances du parcours complet. Leur présence ici ne crée pas une deuxième sélection ni une nouvelle gate ; elle rappelle ce que l'ordre canonique exige avant les preuves aval.

1. **Pensée algorithmique : étape 2 de la Route 58 :** [Maths de base](../../02-CONSTRUCTION/04-MATH-BASICS/README.md) → [Performance/mémoire](../../02-CONSTRUCTION/05-MEMORY-PERFORMANCE/README.md), avec au minimum [Big-O Basics](../../02-CONSTRUCTION/05-MEMORY-PERFORMANCE/03_complexity/02-big_o_basics.md) avant les structures de données → [Structures de données](../../02-CONSTRUCTION/06-DATA-STRUCTURES/README.md) → [Algorithmes](../../02-CONSTRUCTION/07-ALGORITHMS/README.md). L'objectif est de comparer deux solutions plausibles, d'expliquer un invariant et de comprendre le coût ; pas de mémoriser toutes les structures.
2. **Tests et changement sûr : étape 3 :** [Testing](../../02-CONSTRUCTION/03-TESTING/README.md) → [laboratoire 63](../../06-ANNEXES-TRANSVERSES/63-LAB-TESTING-ENGINEERING.md) → [Refactoring](../../02-CONSTRUCTION/11-REFACTORING/README.md) → [TypeScript](../../02-CONSTRUCTION/12-TYPESCRIPT/README.md). Dans [la gate 67](../../06-ANNEXES-TRANSVERSES/67-GATE-MAITRISE-ET-CAPSTONE.md), utilise seulement le repère minimal du début (invariant, résultat attendu/observé, verdict et limite) à cette étape. **N'ouvre pas** le dossier complet de section 2, le barème de section 3 ni le capstone F0–F6 maintenant.
3. **Design et interfaces : étape 4 :** [Architecture Patterns](../../02-CONSTRUCTION/14-ARCHITECTURE-PATTERNS/README.md) → [Archi-Lab](../../02-CONSTRUCTION/15-ARCHI-LAB/README.md) → [DDD/Contracts](../../02-CONSTRUCTION/16-DDD-CONTRATS/README.md) (Domain-Driven Design : conception guidée par le domaine et ses contrats) → [Web Concepts](../../02-CONSTRUCTION/18-WEB-CONCEPTS/README.md) → [API Craft](../../02-CONSTRUCTION/19-API-CRAFT/README.md) → [API Dojo](../../02-CONSTRUCTION/20-API-DOJO/README.md). Une API (interface de programmation qui permet à deux composants de communiquer) expose un contrat à d'autres composants ou clients. Le contrôle d'entrée d'[API Craft](../../02-CONSTRUCTION/19-API-CRAFT/00-PREREQUIS.md) porte explicitement sur Web Concepts : ce module doit donc être étudié avant API Craft, même s'il n'est pas marqué « Mode Survie ». Pour une interface utilisateur significative, Web Inclusive est un approfondissement séparé, après Web Basics et selon ses propres prérequis.
4. **Persistance et cohérence - étape 5 :** termine [Databases](../../05-MAITRISE/01-DATABASES/README.md), puis réalise le [laboratoire 65 sur les données, API et transactions](../../06-ANNEXES-TRANSVERSES/65-LAB-DONNEES-API-ET-TRANSACTIONS.md). Ses trois prérequis déclarés sont API Craft, Databases et Testing. Cette étape précède la Sécurité dans la Route 58. Databases se trouve dans `05-MAITRISE`, mais sa position dans la Route 58 reste avant l'étape Security : ne confonds pas l'ordre d'apprentissage avec les numéros de dossiers.

Le parcours de Construction ne s'arrête pas à ces étapes de soutien ni aux trois modules sélectionnés. Ses niveaux et leurs clôtures restent ceux du README de bloc :

- le niveau 2 se ferme avec [`03A-c-RETRO-BLOC-2-BUILD-CONFIRME.md`](../../02-CONSTRUCTION/03A-c-RETRO-BLOC-2-BUILD-CONFIRME.md), après les modules 01 à 13 et le Boss de palier 13b ;
- le niveau 2bis se ferme avec [`04A-RETRO-BLOC-2BIS-ARCHI.md`](../../02-CONSTRUCTION/04A-RETRO-BLOC-2BIS-ARCHI.md), après les modules 14 à 21 et les Boss locaux annoncés par ces modules, dont le [Boss de 21-CLIENT-SYSTEMS-FLUTTER](../../02-CONSTRUCTION/21-CLIENT-SYSTEMS-FLUTTER/96-boss-fight.md). Ne réduis pas cette clôture au seul Boss 20b.

La sélection Survie aide à choisir où concentrer la profondeur ; elle **n'autorise pas à sauter ces paliers** pour prétendre entrer officiellement dans Pilotage.

### Étape D : Pilotage : commencer à raisonner sur un système exploité

Le README de `03-PILOTAGE` marque trois modules « oui » en Mode Survie :

1. [Security](../../03-PILOTAGE/04-SECURITY/README.md) : comprendre les actifs, les frontières de confiance (zones où les permissions et les hypothèses changent), les menaces et les contrôles vérifiables. Ses prérequis nommés sont API Craft **et** Web Concepts.
2. [Observability](../../03-PILOTAGE/05-OBSERVABILITY/README.md) : relier les logs (événements enregistrés), métriques (mesures suivies dans le temps) et traces (chemin d'une opération entre composants) à une question de diagnostic. Son contrôle d'entrée renvoie notamment aux bases du Web, à Error Handling et aux bases des métriques indiquées par le module.
3. [Fiabilité et SLO](../../03-PILOTAGE/06-FIABILITE-SLO/README.md) : définir un SLO (objectif de niveau de service), mesurer le service et raisonner sur son budget d'erreur. Son prérequis immédiat est Observability.

La Route 58 place ensuite ces notions dans l'étape 7 « Exploitabilité et DevOps » (pratiques qui relient la livraison du logiciel à son exploitation) : consulte la [Gate Incident Commander 50](../../06-ANNEXES-TRANSVERSES/50-INCIDENT-COMMANDER-GATE.md) et son [pack d'injections T0 Kintana](../../06-ANNEXES-TRANSVERSES/75-LAB-PLATFORM-OPERATIONS/T0-KINTANA/INCIDENT-INJECTS.md), puis le [laboratoire du cycle de vie DevOps 59](../../06-ANNEXES-TRANSVERSES/59-LAB-DEVOPS-LIFECYCLE.md). La Gate 50 demande au moins **16/20 sans échec éliminatoire** ; ses critères locaux font foi. Le [Platform Operations Lab 75](../../06-ANNEXES-TRANSVERSES/75-LAB-PLATFORM-OPERATIONS/README.md) sert à approfondir selon l'environnement. Les tâches Docker/Cloud peuvent rester `NON TESTÉES` sans bloquer le niveau T0 lorsque les critères de la Route 58 le permettent. Ne remplace pas des mesures réelles par les chiffres d'exemple.

#### Attention : sélectionner trois modules ne ferme pas tout le palier 03

La rétrospective officielle [`02A-RETRO-BLOC-3-CONDUITE.md`](../../03-PILOTAGE/02A-RETRO-BLOC-3-CONDUITE.md) se présente comme le Boss de palier. Ses critères exigent aussi des livrables provenant de modules non marqués « Mode Survie » :

- [Roadmap Run](../../03-PILOTAGE/01-ROADMAP-RUN/README.md) : registre de risques ;
- [Quality Shield](../../03-PILOTAGE/03-QUALITY-SHIELD/README.md) : stratégie de tests ;
- [Team Quest](../../03-PILOTAGE/09-TEAM-QUEST/README.md) : working agreement ;
- [Fiabilité/SLO](../../03-PILOTAGE/06-FIABILITE-SLO/README.md) : `SLO.md` et injection de panne ;
- [Cloud Foundations](../../03-PILOTAGE/07-CLOUD-FOUNDATIONS/README.md) : budget cloud à trois paliers ;
- [Produit / Coût / ROI](../../03-PILOTAGE/08-PRODUIT-COUT-ROI/README.md) : décision d'arbitrage ;
- [Leadership / Mentorat](../../03-PILOTAGE/11-LEADERSHIP-MENTORAT/README.md) : passe aussi son Boss local `96-boss-fight.md` avant la rétrospective ; prépare la revue, la note direction et les éléments de mentorat demandés. `STANDARDS-AGENTS.md` ne s'ajoute que si le fil rouge emploie réellement des agents ou automatisations autonomes.

Le README de Pilotage annonce aussi `EVALUATION-IA.md` pour le contrôle transversal G8 : suis les critères de ce contrôle et documente le non-usage si le fil rouge ne fait pas appel à l'IA. Ce fichier ne justifie pas d'ajouter artificiellement un modèle ou des agents ; `STANDARDS-AGENTS.md` reste conditionnel à leur usage réel.

La même rétrospective impose aussi ses passes et sa lecture d'un dépôt tiers de 45 minutes. Lis-la avant d'arriver à la sortie du palier afin de préparer les artefacts dans le bon ordre.

**Conséquence :** les trois modules marqués Survie sont une sélection de priorités, pas une preuve suffisante de clôture de Pilotage. Pour fermer officiellement ce palier, réalise tous les éléments exigés par la rétrospective existante. Cette page ne crée pas une gate supplémentaire et ne réduit pas la gate existante.

## 4. Priorité et profondeur : quoi apprendre, jusqu'où ?

Les priorités ci-dessous décrivent l'effort à concentrer dans cette vue ; elles ne remplacent ni les marqueurs du dépôt, ni les statuts `différé` / `facultatif`, ni les gates locales.

| Priorité | Ce que cela signifie dans cette vue | Profondeur attendue |
|---|---|---|
| **P1 - Fondamental à maîtriser** | Module sélectionné ou prérequis direct exigé par l'étape et ses gates. | Comprendre le mécanisme, pratiquer, expliquer, traiter les cas limites utiles et produire la preuve demandée. Ne pas avancer en faisant semblant de maîtriser. |
| **P2 - Important à savoir appliquer** | Compétence de soutien récurrente, nécessaire dans un contexte réaliste lorsque ses prérequis sont acquis. | Comprendre pourquoi et quand l'utiliser, réaliser une pratique crédible et expliquer les principaux risques et limites. |
| **P3 - À comprendre et reconnaître** | Notion utile pour lire une architecture, une documentation ou une décision, sans maîtrise immédiate exigée. | Expliquer l'idée générale, reconnaître les cas d'usage et limites majeures, savoir où approfondir. |
| **P4 - Complémentaire, différé ou facultatif** | Contenu non bloquant pour l'étape actuelle lorsque le curriculum le classe ainsi. | Le reporter sans culpabilité. Y revenir lorsque la Route, un projet, un prérequis ou un besoin réel le demande. |
| **P5 - Référence / culture technique** | Informations à consulter ponctuellement, sans mémorisation ni étude intégrale. | Savoir que la ressource existe et retrouver l'information au moment utile. |

**Pour le GOD OBJECTIF :** les fondations de raisonnement, la construction logicielle, les tests, les API, la sécurité et l'exploitabilité sont des capacités structurantes pour l'architecture logicielle et systèmes. Cette vue ne couvre toutefois pas à elle seule l'ensemble de la trajectoire visée : profondeur cloud, systèmes distribués, Data Engineering, ML, AI Engineering, leadership avancé et influence réelle restent à travailler dans leurs étapes respectives.

**Pour maintenant :** P1 concerne les modules sélectionnés et les prérequis directs qui bloquent une étape ; P2 concerne les soutiens que l'ordre canonique ou un contrôle local rend nécessaires ; P3 se comprend sans chercher à tout maîtriser ; P4 se reporte si le curriculum le permet ; P5 se consulte au besoin. Un sujet peut être essentiel au GOD OBJECTIF sans être prioritaire aujourd'hui. Le Mode Survie choisit le bon effort au bon moment ; il ne prétend pas rendre toutes les autres compétences inutiles.

## 5. Les preuves à conserver

Garde les preuves déjà produites par les modules. Un dossier local suffit au début ; un dépôt distant ou un projet personnel n'est requis que lorsqu'une activité le demande explicitement.

| Étape | Exemples de preuves réutilisables | Ce que la preuve démontre et ne démontre pas |
|---|---|---|
| Socle | petits programmes, tests, notes de raisonnement, résultat du challenge | Tu peux comprendre un comportement et vérifier une exécution simple. Cela ne prouve pas une expérience professionnelle. |
| Cadrage | problème qualifié, acteurs, contraintes, non-objectifs, métrique, MVP (plus petite version vérifiable) et rétro signée | Tu sais expliquer pourquoi construire, quoi reporter et comment vérifier l'hypothèse. |
| Construction | projet choisi avec sa gate (contrôle de passage), code, tests, journal TDD (test d'abord, code ensuite, puis refactorisation), ADR (note de décision d'architecture), Security Gate (contrôle de sécurité du projet) et Postmortem (analyse après incident) selon son README | Tu sais construire et faire évoluer une tranche démontrable. Un squelette AF n'est pas une production client. |
| Pilotage | tests négatifs, revue de sécurité, logs/métriques/traces, SLI (indicateur de niveau de service) et SLO (objectif de niveau de service), injection et récupération mesurées | Tu sais raisonner sur les risques et les signaux d'un système. Une simulation ne prouve pas que tu as déjà exploité un service réel. |

### Étiqueter honnêtement l'origine de la preuve

`PROGRESSION.md` distingue la maturation terrain :

| Niveau | Origine de la preuve |
|---|---|
| `T0` | simulation AF ;
| `T1` | projet personnel vivant ;
| `T2` | petit groupe, association ou pair ;
| `T3` | open source, mission ou client ;
| `T4` | production suivie avec responsabilité dans la durée. |

N'élève pas une preuve `T0` au rang `T3` parce que le scénario ressemble à une entreprise. Le contexte peut être réaliste sans être une expérience réelle.

## 6. Comment l'utiliser séance après séance

1. Ouvre la prochaine étape de la [Route 58](../../06-ANNEXES-TRANSVERSES/58-ROUTE-APPRENANT-COHERENTE.md), pas le prochain dossier par simple ordre numérique.
2. Lis le prérequis ou diagnostic du module. Si le résultat est `NOT READY`, remonte vers la remédiation indiquée ; ne force pas l'entrée.
3. Suis la première passe du README local et réalise la pratique demandée.
4. Passe le challenge, le Boss ou la gate uniquement lorsque le module le prévoit. Une ressource facultative reste facultative.
5. Archive le résultat observable, les limites et les questions restantes dans ton journal/progression.
6. Reprends au dernier module et à la dernière preuve réellement validés ; ne refais pas ce qui est déjà démontré.

Le [Prologue](../02-PROLOGUE/04-rules-of-the-game.md) résume la règle : lire donne une idée, produire donne une compétence. Le tableau de progression ne remplace jamais la preuve.

## 7. Ce que le Mode Survie ne promet pas

- Il ne garantit ni embauche, ni salaire, ni délai universel.
- Il ne certifie pas un niveau Junior/Senior/Staff à lui seul.
- Il ne remplace pas les paliers complets, les Boss, les rétrospectives ou les dépendances du parcours canonique.
- Il ne remplace pas l'expérience réelle, la revue indépendante ou la responsabilité en production lorsqu'elles sont requises.
- Il ne demande pas de terminer les 19 mini-projets, d'apprendre Python pour la route JavaScript, ni d'ouvrir un dépôt personnel dès le Socle.
- Il ne transforme pas Kintana, cas d'étude fictif, en projet personnel obligatoire. Un laboratoire peut toutefois utiliser son pack T0 (simulation locale d'incident) lorsque la Route 58 le demande ; cela ne t'oblige pas à choisir Kintana comme fil rouge personnel.

La référence de planification `08-ROADMAP-rythmes.md` présente le Mode Survie comme une vue accélérée d'environ six semaines. C'est un repère d'organisation, pas une durée garantie et jamais une raison de contourner un prérequis ou un critère de réussite.

## 8. Reprendre le parcours complet

Quand ton rythme ou ton objectif change, reviens à [`PROGRESSION.md`](../../PROGRESSION.md) et à la [Route 58](../../06-ANNEXES-TRANSVERSES/58-ROUTE-APPRENANT-COHERENTE.md). Reprends à la dernière preuve et au dernier palier réellement validés. Les preuves utiles sont conservées et réutilisées ; elles ne sont pas automatiquement converties en validations pour des gates qu'elles ne couvrent pas.

> Le Mode Survie réduit le bruit et concentre l'effort. Il ne supprime ni les dépendances, ni les preuves, ni la montagne.
