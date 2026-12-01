---
stability: perissable
perishability_id: PER-0120
acte: sécuriser
cognitive_level: L2
perturbation_modes: [fausse_piste, preuve_partielle]
anti_recipe_key: fausse_piste+preuve_partielle
transfer_distance: low
assessment_role: instructional_checkpoint
source_verified_on: "2026-12-01"
freshness_status: "scoped_primary_review"
source_type: primary
source_url: "https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa"
review_interval: "3 mois"
review_due: "2027-03-01"
source_scope: "Principes de sécurité personnelle, authentification GitHub, clés SSH, règles Git ignore et réponse initiale à une fuite de secret. Les réglages et disponibilités propres aux fournisseurs doivent être revérifiés au moment de leur utilisation."
provenance_note: "V1.1, 2026-12-01 : attribution d'un identifiant de maintenance unique dans le module et sécurisation du laboratoire Bash pour éviter l'écrasement et la fermeture du shell interactif. Cette revue confirme les principes et procédures cités dans les liens de référence ; elle ne certifie pas les réglages d'un compte personnel, la sécurité d'un poste ni l'exécution de services distants."
canonical_resource: null
source_access_status: "PRIMARY_DOCUMENTATION_RETRIEVED_2026-12-01"
claim_alignment_status: "SCOPED_CLAIMS_CHECKED_AGAINST_PRIMARY_SOURCES_2026-12-01"
source_review_status: "SCOPED_REVIEW_COMPLETE_NOT_AN_EXTERNAL_SECURITY_AUDIT"
claim_reviewed_on: "2026-12-01"
---

> **SCÈNE CRAZYDEVS : Konoha sous siège.** Une porte bien fermée ne sert à rien si les clés traînent devant. La sécurité personnelle commence par savoir quels accès tu possèdes, où ils se trouvent et quoi faire lorsqu'un accès est exposé.

# 06 : Sécurité personnelle du développeur : protège tes accès et tes secrets

Temps de lecture indicatif : 8 à 10 min.

Ton poste de développement contient parfois bien plus que du code : comptes de forge, sessions de navigateur, clés SSH, jetons d'accès, fichiers `.env` et données de projet. Une seule fuite peut donner accès à un dépôt, à une API ou à un service qui coûte de l'argent.

Le but de cette leçon n'est pas de te transformer en spécialiste cybersécurité. C'est de t'apprendre les réflexes qui empêchent les erreurs personnelles les plus coûteuses.

> **Périmètre :** cette ressource est une référence à ouvrir avant de manipuler des clés, des comptes distants ou des données sensibles. Elle ne fait pas partie du premier cycle obligatoire `écrire → exécuter → observer → corriger` de Getting Started. Aucun compte GitHub, dépôt distant, vraie clé API ou achat n'est nécessaire pour terminer son laboratoire local.

## 1. Ce que tu protèges

| Élément | Ce qu'il permet | Ce qu'il faut protéger |
|---|---|---|
| Compte e-mail principal | Récupérer d'autres comptes | Mot de passe, MFA et moyens de récupération |
| Compte de forge (service qui héberge le code, comme GitHub ou GitLab) | Lire ou modifier des dépôts | Mot de passe, passkey, MFA et jetons |
| Clé SSH privée | S'authentifier auprès d'un serveur ou d'une forge | Le fichier privé et sa passphrase |
| Secret applicatif | Accéder à une API, une base ou un service | Sa valeur, ses permissions et sa durée de vie |
| Donnée privée | Décrire un client, un utilisateur ou une activité interne | Son accès, son partage et sa conservation |

Un **secret** est une information qui donne un accès ou un pouvoir : mot de passe, jeton (chaîne de caractères qui autorise un accès), clé privée, clé API, cookie de session ou code de récupération. Si quelqu'un d'autre peut l'utiliser à ta place, traite-le comme un secret.

## 2. Protège d'abord tes comptes

Un compte e-mail compromis peut servir à réinitialiser beaucoup d'autres comptes. Commence donc par l'adresse e-mail principale, puis protège les comptes qui donnent accès à tes dépôts et à tes outils.

- Utilise un mot de passe **unique** pour chaque service. Un gestionnaire de mots de passe (coffre chiffré qui génère et conserve tes mots de passe) évite de réutiliser le même.
- Active une authentification multifacteur, souvent appelée **MFA** (plusieurs preuves différentes pour confirmer ton identité).
- Quand le service le permet, privilégie une **passkey** (clé d'accès cryptographique conservée par ton appareil ou ton gestionnaire) ou une clé de sécurité FIDO/WebAuthn (standard d'authentification qui peut résister au phishing). Sinon, une application TOTP (qui génère un code temporaire) constitue une option pratique. Les codes TOTP restent saisissables sur un faux site ; ils ne sont donc pas aussi résistants au phishing qu'une passkey ou une clé FIDO. Le SMS vaut mieux que l'absence de protection, mais il est généralement moins résistant au détournement de numéro et au phishing.
- Enregistre les codes de récupération dans un endroit sûr, distinct de l'appareil qui sert habituellement à te connecter. Ne les laisse pas uniquement dans les notes du téléphone.
- Vérifie les méthodes de récupération et les sessions actives. Retire une session ou un appareil que tu ne reconnais pas.
- Verrouille ton poste quand tu t'absentes, installe les mises à jour de sécurité et évite d'exécuter un script inconnu avec les droits administrateur. Le chiffrement du disque (protection des données lorsque l'appareil est éteint ou perdu) est utile lorsqu'il est disponible ; conserve sa clé de récupération séparément.

**Attention :** une passkey, une clé de sécurité, une application TOTP et un code de récupération ne sont pas interchangeables. Lis les options proposées par le fournisseur et conserve au moins une méthode de récupération utilisable.

## 3. Clé SSH : publique d'un côté, privée de l'autre

SSH (Secure Shell, protocole qui permet notamment de s'authentifier auprès d'un serveur) utilise souvent une paire de clés :

- **Clé publique** : tu peux la transmettre au service auquel tu veux donner accès. Elle porte généralement l'extension `.pub`.
- **Clé privée** : elle reste sur ta machine. Ne l'envoie jamais, ne la colle jamais dans un ticket, un chat ou un dépôt.
- **Passphrase** : phrase secrète qui protège le fichier de clé privée lorsqu'il est stocké sur le disque. Ce n'est pas la clé publique et ce n'est pas le mot de passe de ton compte.

### Vérifier avant de créer

Ne régénère pas une clé « pour faire propre ». Tu pourrais casser un accès déjà configuré. Commence par vérifier si le dossier SSH existe et quels fichiers sont présents. La liste des noms suffit : n'affiche pas le contenu des fichiers privés.

**Bash / zsh / Git Bash :**

```bash
if [ -d "$HOME/.ssh" ]; then
  ls -la "$HOME/.ssh"
else
  echo "Aucun dossier SSH local pour le moment."
fi
```

**PowerShell :**

```powershell
if (Test-Path "$HOME\.ssh") {
    Get-ChildItem -Force "$HOME\.ssh" | Select-Object Name, Length, LastWriteTime
} else {
    Write-Output "Aucun dossier SSH local pour le moment."
}
```

Si tu vois déjà une paire de clés, ne la supprime pas et ne l'écrase pas. Vérifie d'abord à quoi elle sert. Si une activité demande une nouvelle clé, crée-la sous un nom distinct après avoir vérifié que ce nom n'existe pas.

### Créer une clé uniquement lorsqu'une activité la demande

La commande suivante est un exemple pour un accès de forge. Remplace l'adresse d'exemple par celle associée à ton compte. Elle utilise un nom distinct pour ne pas viser automatiquement la clé `id_ed25519` habituelle.

**Bash / zsh / Git Bash :**

```bash
mkdir -p "$HOME/.ssh"
if [ -e "$HOME/.ssh/id_ed25519_af" ] || [ -e "$HOME/.ssh/id_ed25519_af.pub" ]; then
  echo "Ce nom de clé existe déjà. Choisis un autre nom ; ne l'écrase pas."
else
  ssh-keygen -t ed25519 -C "adresse-associee-au-compte" -f "$HOME/.ssh/id_ed25519_af"
fi
```

**PowerShell :**

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh" | Out-Null
$keyPath = "$HOME\.ssh\id_ed25519_af"
if ((Test-Path $keyPath) -or (Test-Path "$keyPath.pub")) {
    Write-Warning "Ce nom de clé existe déjà. Choisis un autre nom ; ne l'écrase pas."
} else {
    ssh-keygen -t ed25519 -C "adresse-associee-au-compte" -f $keyPath
}
```

`ssh-keygen` demande une passphrase dans le terminal. Saisis-en une robuste et unique ; conserve-la dans ton gestionnaire de mots de passe si nécessaire. Ne la place pas directement dans la commande. Si `ssh-keygen` n'est pas disponible, arrête-toi et consulte la documentation officielle de ton système au moment où tu en as réellement besoin.

Le fichier `id_ed25519_af.pub` est la clé publique. Le fichier `id_ed25519_af` sans `.pub` est la clé privée. Ne copie jamais le second vers une forge. Si tu n'utilises pas SSH actuellement, reporte cette manipulation : la vérification et la compréhension suffisent pour cette leçon.

## 4. Secrets dans un projet : `.env` et `.gitignore`

Un fichier `.env` peut contenir des valeurs locales utilisées par un programme, par exemple un jeton d'API. Il ne doit pas être commité lorsqu'il contient de vraies valeurs sensibles.

Un fichier `.env.example` est différent : il décrit les noms des variables nécessaires avec des valeurs fictives ou des indications. Il peut être partagé si aucune vraie valeur confidentielle n'y figure.

Exemple de modèle partageable :

```dotenv
PAYMENT_API_TOKEN=replace-with-a-local-value
```

Dans le `.gitignore` du projet, une base possible pour des fichiers `.env` situés à la racine est :

```gitignore
/.env
/.env.*
!/.env.example
```

- `/.env` ignore le fichier local à la racine.
- `/.env.*` ignore ses variantes telles que `.env.local`.
- `!/.env.example` autorise le modèle d'exemple à rester partageable.

Adapte les règles à la structure réelle du projet. Ne copie pas aveuglément ce modèle dans tous les dépôts.

**Limite fondamentale : `.gitignore` n'est pas un coffre-fort.** Il empêche Git de proposer certains fichiers non suivis, mais ne protège pas un fichier déjà suivi ou commité. Il ne chiffre rien et n'empêche pas une copie manuelle, une capture d'écran ou un envoi à un assistant externe. La documentation Git le précise explicitement.

Pour contrôler une règle, utilise `git check-ignore -v chemin-du-fichier`. Si un fichier contenant un secret est déjà suivi, arrêter de le suivre dans les commits futurs ne retire pas les anciennes copies de l'historique et ne rend pas le secret à nouveau sûr.

### Règles personnelles simples

- Ne mets pas un vrai secret dans le code, un dépôt, une capture, un ticket ou un document de cours.
- Ne mets pas de secret dans `.env.example` : seulement des noms et des valeurs factices.
- N'ajoute pas automatiquement `.env.*` à ton ignore global : tu pourrais cacher des fichiers d'exemple utiles dans tous tes projets. Préfère des règles adaptées au dépôt.
- Ne traite jamais `.gitignore` comme une protection suffisante. Une revue de `git status`, du diff et des outils de détection restent nécessaires.

## 5. Un assistant IA n'est pas un coffre-fort

Avant de coller du code ou d'envoyer un fichier à un assistant IA, vérifie qu'il ne contient pas :

- mot de passe, jeton, clé privée, code de récupération ou fichier `.env` réel ;
- données personnelles ou informations de clients ;
- code propriétaire ou document interne que tu n'es pas autorisé à partager.

Remplace les valeurs sensibles par des marqueurs fictifs, par exemple `API_TOKEN=DEMO_ONLY_NOT_A_SECRET`. Vérifie aussi les fichiers joints et les captures : masquer une ligne à l'écran ne garantit pas que le fichier original est nettoyé.

Les paramètres de confidentialité d'un outil ne remplacent pas l'autorisation de partager les données. Si tu ne sais pas si un contenu peut être envoyé à un service externe, ne l'envoie pas avant d'avoir vérifié les règles applicables.

Les questions de licence du code généré ou réutilisé sont un autre sujet : consulte [Éthique et licences](../../05-MAITRISE/06-ANNEXES/08-ethics_and_licenses.md) au moment d'intégrer ou de distribuer du code.

## 6. Si un secret est exposé : l'ordre compte

Considère un vrai secret publié dans un dépôt, envoyé dans un chat ou placé dans une capture comme compromis. **Supprimer le texte n'annule pas l'accès qu'il donnait.**

1. **Révoque ou désactive le secret auprès du fournisseur** (ou demande immédiatement au responsable autorisé de le faire). Si la révocation immédiate n'est pas possible, fais émettre un remplacement et désactive l'ancien dès que possible.
2. **Remplace le secret** dans les systèmes qui en ont besoin, sans recopier l'ancien dans un nouveau fichier ou message.
3. **Vérifie les traces d'utilisation** disponibles : connexions, appels API, changements de configuration, facturation ou actions inattendues. Préviens le propriétaire du système ou l'équipe responsable si des données ou accès d'organisation sont concernés.
4. **Évalue l'historique et les copies.** Un commit de correction ne retire pas l'ancien secret des commits précédents. Une réécriture d'historique peut être nécessaire, mais elle modifie les identifiants de commits et affecte les clones, forks et collaborateurs. Ne lance pas `git-filter-repo` ni un push forcé sur un dépôt partagé sans l'accord et la coordination du responsable.
5. **Corrige la cause** : règle `.gitignore`, procédure de partage, droits, détection de secrets ou gestion des accès.

La priorité est de rendre le secret inutilisable. Le nettoyage de l'historique vient ensuite et ne garantit pas la suppression de toutes les copies déjà diffusées. Ne supprime pas le dépôt dans la panique et ne suppose pas qu'un `git commit --amend` règle l'incident.

## 7. Laboratoire local : empêcher un fichier `.env` d'entrer dans Git

Ce laboratoire utilise uniquement une valeur factice. Il ne crée aucun vrai jeton, ne se connecte à aucune forge et ne publie rien. Travaille dans un dossier de pratique, jamais dans un projet existant.

### Bash / zsh / Git Bash

Depuis un répertoire où tu peux créer des fichiers :

```bash
lab='scratch/devsec-lab'
if [ -e "$lab" ]; then
  printf '%s\n' "Le dossier '$lab' existe déjà. Choisis un autre nom pour ne rien écraser." >&2
else
  mkdir -p "$lab" &&
  cd "$lab" &&
  git init &&
  printf '%s\n' 'PAYMENT_API_TOKEN=DEMO_ONLY_NOT_A_SECRET' > .env &&
  printf '%s\n' 'PAYMENT_API_TOKEN=replace-me' > .env.example &&
  printf '%s\n' '/.env' '/.env.*' '!/.env.example' > .gitignore &&
  git check-ignore -v -- .env .env.local &&
  git status --short
fi
```

### PowerShell

Depuis un répertoire où tu peux créer des fichiers :

```powershell
$practiceRoot = Join-Path (Get-Location) 'scratch'
New-Item -ItemType Directory -Force -Path $practiceRoot | Out-Null
$labPath = Join-Path $practiceRoot 'devsec-lab'
if (Test-Path $labPath) {
    throw 'Le dossier existe déjà. Choisis un autre nom pour ne rien écraser.'
}
New-Item -ItemType Directory -Path $labPath | Out-Null
Set-Location $labPath
git init
Set-Content -NoNewline -Encoding ascii .env 'PAYMENT_API_TOKEN=DEMO_ONLY_NOT_A_SECRET'
Set-Content -NoNewline -Encoding ascii .env.example 'PAYMENT_API_TOKEN=replace-me'
@'
/.env
/.env.*
!/.env.example
'@ | Set-Content -Encoding ascii .gitignore

git check-ignore -v -- .env .env.local
git status --short
```

### Ce que tu dois observer

- `git check-ignore -v` affiche la règle qui ignore `.env` et `.env.local`.
- `git status --short` affiche `.gitignore` et `.env.example` comme fichiers non suivis, mais ne liste pas `.env`.
- `.env.example` reste visible pour être partagé comme modèle.

Ne fais pas de commit pour cet exercice. Quand tu as observé le résultat, tu peux supprimer uniquement le dossier jetable `scratch/devsec-lab`. Vérifie le chemin avant toute suppression ; ne lance pas de commande de nettoyage depuis la racine d'un autre projet.

## 8. Checkpoint : incident sous pression

Un développeur découvre qu'un vrai jeton API a été commité hier dans un dépôt distant. Il vient de supprimer la ligne du fichier et de créer un nouveau commit. Il affirme que le problème est réglé.

**Ta mission :** explique pourquoi son raisonnement est faux et donne les trois premières actions dans le bon ordre. Précise ensuite ce qui doit être coordonné avant une éventuelle réécriture de l'historique.

**Autocorrection, à lire après avoir répondu :** la suppression dans le dernier fichier ne neutralise pas le jeton et ne retire pas les anciens commits. Il faut d'abord révoquer ou remplacer le secret, examiner son utilisation et prévenir le responsable concerné. Le nettoyage de l'historique vient ensuite, avec coordination des clones et des collaborateurs.

## 9. Priorité et profondeur attendues

| Notion | Priorité pédagogique | Profondeur attendue |
|---|---|---|
| Ne jamais partager un secret | P1 | Comprendre et appliquer |
| Mot de passe unique et MFA | P1 avant compte distant | Appliquer avec guide |
| Clé publique / clé privée | P1 avant usage de SSH | Expliquer ; appliquer si requis |
| `.env` et `.gitignore` | P1 avant un projet avec secrets | Appliquer avec guide |
| Réaction à une fuite | P1 | Comprendre l'ordre et alerter correctement |
| Gestionnaire de mots de passe | P2 | Comprendre et appliquer |
| Détection automatique et push protection | P2 | Comprendre, activer si disponible |
| Réécriture d'historique | P3 | Comprendre les risques ; ne pas pratiquer seul ici |
| Coffre de secrets, rotation automatisée et réponse d'équipe | P4 à ce stade | Différer vers les modules sécurité et plateforme |

**Importance pour le GOD OBJECTIF :** fondamentale. Un ingénieur doit protéger les accès, les données et les systèmes qu'il manipule. Cette petite leçon construit des réflexes de base ; elle ne prouve pas une compétence professionnelle complète en sécurité.

**Priorité maintenant :** consulte-la avant de créer une clé, d'utiliser un jeton, d'ouvrir un dépôt distant ou de manipuler des données non publiques. Elle ne bloque pas le premier exercice JavaScript et n'ajoute aucune gate à Getting Started.

## 10. Repères de décision

- **Pourquoi :** tes accès personnels ouvrent parfois la porte à plusieurs projets et services. Une fuite peut avoir des conséquences au-delà de ton ordinateur.
- **Quand l'utiliser :** avant d'activer un compte de forge, de créer une clé, de manipuler un `.env`, de partager un fichier ou de transmettre du contenu à un outil externe.
- **Quand éviter une action :** ne crée pas une nouvelle clé sans besoin ; ne colle pas un vrai secret dans un détecteur en ligne ; ne réécris pas un historique partagé sans coordination ; ne partage pas un fichier si tu ne peux pas vérifier son contenu.
- **Limites :** MFA, `.gitignore`, scanners et push protection réduisent certains risques, mais aucun ne garantit qu'un compte ou un dépôt est sûr. Les scanners ne reconnaissent que les formats et motifs qu'ils savent détecter.

## Mécanisme : protéger, détecter, neutraliser

1. **Protéger** l'accès avant l'incident : mot de passe unique, MFA, clé privée gardée localement et permissions minimales.
2. **Détecter** les erreurs : vérifier le contenu d'un commit, utiliser les contrôles de la forge et repérer les partages inattendus.
3. **Neutraliser** l'accès exposé : révoquer ou remplacer le secret, examiner les traces, puis traiter les copies et la cause.

## Ancrage produit / terrain : Kintana

Dans [Kintana](../../06-ANNEXES-TRANSVERSES/77-FIL-ROUGE-KINTANA/README.md), imagine qu'un développeur prépare un accès local à un service de notification. Il doit distinguer le nom de variable partageable de sa vraie valeur, empêcher le fichier local d'entrer dans Git et savoir qui alerter si un jeton est exposé.

Cet ancrage est une illustration, pas une mission Kintana, un livrable ou un transfert obligatoire. N'utilise aucun secret réel de Kintana ou d'un autre système pour cette leçon.

## Pour approfondir au bon moment

- [Git 101](05-git_101.md) : comprendre ce qui entre dans un commit et vérifier le diff avant de l'enregistrer.
- [Package managers](06-package_managers.md) : risques liés au code de dépendances et à leurs scripts d'installation.
- [Secrets et rotation](../../03-PILOTAGE/04-SECURITY/11-secrets_et_rotation.md) : gestion des secrets d'un service, rotation, réponse à une fuite et preuves d'incident. Ce sujet intervient plus tard dans le parcours.
- [Protection des identifiants](../../03-PILOTAGE/12-PLATFORM-ENGINEERING/06-secrets-and-credentials.md) : identité et secrets des automatisations.
- [Éthique et licences](../../05-MAITRISE/06-ANNEXES/08-ethics_and_licenses.md) : vérifier les droits et obligations liés au code réutilisé.

## Références techniques vérifiées : 1er décembre 2026

- [GitHub : sécuriser son compte avec la double authentification](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa) : méthodes MFA et récupération.
- [GitHub : configurer la double authentification](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) : TOTP, passkeys, clés de sécurité et codes de récupération.
- [GitHub : créer une nouvelle clé SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) et [vérifier les clés existantes](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys) : contrôle avant génération et protection de la clé privée.
- [GitHub : utiliser un mot de passe fort et unique](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-strong-password) : gestionnaire de mots de passe et non-réutilisation.
- [Git : documentation de `.gitignore`](https://git-scm.com/docs/gitignore) et [`git check-ignore`](https://git-scm.com/docs/git-check-ignore) : fichiers suivis, non suivis et règles d'exclusion.
- [GitHub : remédier à un secret exposé](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) : révocation et réponse à une fuite.
- [GitHub : retirer des données sensibles de l'historique](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) : conséquences et coordination d'une réécriture.
- [GitHub : push protection en ligne de commande](https://docs.github.com/en/code-security/concepts/secret-security/command-line-push-protection) : blocage de certains secrets détectés avant leur envoi.

Les noms d'écrans, options, fonctionnalités et niveaux de disponibilité dépendent du fournisseur et peuvent évoluer. Vérifie la documentation du service réellement utilisé avant de modifier un compte ou un dépôt.
