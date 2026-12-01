---
stability: reference
type: optional_practice_template
---

# 98 - FUNDAMENTAL FIELD PRACTICE

> **Statut : ressource complémentaire facultative.** Ce document est une trame de pratique, pas une gate de Getting Started. La première activité ci-dessous est guidée et vérifiable. Les sections HTTP et SQL sont des cadres à compléter lorsqu'un module aura fourni le runtime et les outils nécessaires ; leur lecture seule ne constitue pas une preuve d'acquisition.

## Pourquoi cette trame existe

Un exercice devient utile quand tu sais ce que tu cherches à vérifier, dans quelles conditions, avec quel résultat attendu et quelle preuve tu vas conserver. L'objectif n'est pas de transformer chaque notion en gros projet : on isole un comportement, on le perturbe, puis on observe ce qui change.

## Méthode courte

```text
CONTEXTE RÉEL
    |
    v
COMPORTEMENT ATTENDU
    |
    v
TEST MINIMAL
    |
    v
PERTURBATION CONTRÔLÉE
    |
    v
OBSERVATION
    |
    v
EXPLICATION ET LIMITE
```

Avant de commencer, écris quatre éléments : le contexte, l'hypothèse, le résultat attendu et la preuve observable. Ne mesure pas ce que tu n'as pas défini.

## Exercice guidé : totaliser une file d'événements

### Situation

Le worker Kintana reçoit deux lots indépendants. Le premier contient 6 événements en attente, le second 7. Le tableau de bord doit afficher le nombre total d'événements en attente. Une valeur négative ou non entière indique une donnée invalide : elle ne doit pas être ajoutée silencieusement.

### Procédure

1. Dans un dossier de pratique, crée `field-practice.js`.
2. Écris la fonction `totalPending` ci-dessous, puis exécute le fichier avec `node field-practice.js`.
3. Vérifie le résultat valide.
4. Remplace temporairement la valeur `7` par `-1`, relance et observe l'erreur. Remets ensuite `7`.

```js
function totalPending(batches) {
  if (!Array.isArray(batches)) {
    throw new TypeError('batches doit être un tableau');
  }

  return batches.reduce((total, batch) => {
    if (!Number.isInteger(batch.pending) || batch.pending < 0) {
      throw new RangeError('pending doit être un entier positif ou nul');
    }

    return total + batch.pending;
  }, 0);
}

const batches = [
  { source: 'mobile', pending: 6 },
  { source: 'web', pending: 7 },
];

console.log(`pending=${totalPending(batches)}`);
```

### Résultat attendu et preuve

Avec les valeurs initiales, la sortie attendue est :

```text
pending=13
```

Avec `pending: -1`, le programme doit s'arrêter avec une `RangeError`. Après le test, restaure `7` et vérifie de nouveau `pending=13`.

Ta preuve tient en trois éléments :

- la commande exécutée et la sortie `pending=13` ;
- l'observation de la `RangeError` sur la donnée invalide ;
- une phrase expliquant pourquoi on valide chaque compteur avant de l'ajouter.

Cette pratique montre un contrôle de données local. Elle ne prouve ni la fiabilité d'une file distribuée, ni l'absence de doublons, ni la cohérence d'un traitement concurrent en production.

## Cadres à compléter plus tard

Les deux cadres suivants donnent une direction, pas une procédure exécutable autonome. Complète-les uniquement lorsque les outils correspondants auront été installés et présentés dans le parcours.

### HTTP : diagnostiquer une dépendance lente

**Contexte :** le worker Kintana appelle un service interne de validation. Certaines réponses arrivent après le délai autorisé.

- **Hypothèse à tester :** le délai vient-il du service distant, du réseau ou du client ?
- **Perturbation :** simuler une réponse lente ou un délai d'attente dépassé dans un environnement de test isolé.
- **À observer :** code HTTP, durée mesurée, type d'erreur et nombre de tentatives.
- **Décision à expliquer :** nouvelle tentative bornée, abandon ou remontée d'une erreur ? Pourquoi ?
- **Preuve à conserver :** chronologie de l'appel et résultat observé, sans secret ni donnée réelle.

Ne lance pas de test de charge sur un service réel et ne crée pas de boucle de retry sans limite.

### SQL : repérer les livraisons qui échouent

**Contexte :** une table de suivi contient l'identifiant d'un événement, son statut et sa date de traitement.

- **Hypothèse à tester :** les événements en échec sont-ils identifiables sans parcourir manuellement toute la table ?
- **Données de test :** quelques lignes fictives avec les statuts `delivered`, `pending` et `failed`.
- **À observer :** nombre de lignes retournées, colonnes affichées et comportement lorsque la table est vide.
- **Décision à expliquer :** quel filtre permet de cibler les échecs sans inclure les événements en attente ?
- **Preuve à conserver :** requête, petit jeu de données fictif et résultat attendu.

Le schéma, le moteur SQL et la procédure d'exécution seront fournis par le module de base de données concerné. N'invente pas de commande d'installation à partir de cette trame.

## Quand considérer la pratique terminée

Tu as terminé une pratique seulement lorsque tu peux nommer le comportement vérifié, montrer le résultat observé, expliquer une limite et reproduire le test. Lire un exemple ou recopier sa correction ne suffit pas.
