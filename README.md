<div align="center">

# Gestionnaire Finance

**Tes finances personnelles, claires et 100 % sur ton ordinateur.**

Budget et reste à vivre · Prévisions jusqu'à la paie · Patrimoine · Assistant IA local

[![Dernière version](https://img.shields.io/github/v/release/Nalro-ia/gestionnaire-finance-releases?label=version&color=3dd68c&style=flat-square)](https://github.com/Nalro-ia/gestionnaire-finance-releases/releases/latest)
![Windows 10 et 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0f1728?style=flat-square)
![Données chiffrées](https://img.shields.io/badge/donn%C3%A9es-chiffr%C3%A9es%20AES--256-0f1728?style=flat-square)
![Hors ligne](https://img.shields.io/badge/compte%20en%20ligne-aucun-0f1728?style=flat-square)

[**Télécharger pour Windows**](https://github.com/Nalro-ia/gestionnaire-finance-releases/releases/latest) · [Voir la vidéo](https://github.com/Nalro-ia/gestionnaire-finance-releases/raw/main/assets/demo.mp4)

<br>

<a href="https://github.com/Nalro-ia/gestionnaire-finance-releases/raw/main/assets/demo.mp4"><img src="assets/apercu.gif" alt="Démonstration de Gestionnaire Finance" width="900"></a>

<sub>Démonstration en accéléré : l'assistant remplit le salaire et les prélèvements depuis des fiches de paie et des relevés, import d'un tableau Excel, patrimoine, budget, prévisions, passage au thème clair. Toutes les données et tous les documents sont fictifs.</sub>

</div>

---

## Pourquoi Gestionnaire Finance

La plupart des applications de budget demandent un compte en ligne et l'accès à ta banque. Gestionnaire Finance fait l'inverse : **tout reste sur ton PC**, dans une base chiffrée que seul ton mot de passe ouvre. Pas d'abonnement à un agrégateur, pas de publicité, pas de revente de données.

Et il répond à la vraie question du quotidien : **combien puis-je encore dépenser d'ici la prochaine paie ?**

<div align="center">
<img src="assets/banniere.png" alt="Tableau de bord, thème sombre et thème clair" width="900">
<br><sub>Le tableau de bord, en thème sombre et en thème clair.</sub>
</div>

## Nouveautés

- **Imports plus sûrs et plus rapides** (1.0.15) : un relevé est enregistré en entier ou pas du tout, même si une erreur survient au milieu. Les très gros relevés OFX se lisent bien plus vite.
- **Verrouillage renforcé** (1.0.15) : après une heure sans utilisation, la base se referme vraiment et le mot de passe est redemandé.
- **Copie avant chaque changement de la base** (1.0.15) : si une nouvelle version doit modifier la structure de tes données, une copie vérifiée est faite d'abord.
- **Copies de secours complètes** (1.0.14) : elles se restaurent sur un autre PC, avec ton mot de passe ou ta clé de récupération.
- **Import de tableaux Excel** (1.0.13) : onglets et colonnes reconnus automatiquement.
- **Remplir automatiquement** (1.0.11) : salaire et prélèvements retrouvés dans tes fiches de paie et tes relevés.

[Toutes les versions](https://github.com/Nalro-ia/gestionnaire-finance-releases/releases)

## Ce qu'il fait

| | |
|---|---|
| 🚀 **Démarrage en quelques minutes** | Au premier lancement, dépose tes dernières fiches de paie et tes derniers relevés : le logiciel remplit ton salaire, tes prélèvements et tes revenus réguliers. Tu vérifies tout avant l'ajout. |
| 🧭 **Tableau de bord** | Solde, budget par jour jusqu'à la paie, avancement de la période, reste à vivre, ce qui sort encore avant la paie, répartition des dépenses. |
| 💶 **Salaire** | Fiches de paie en PDF lues automatiquement, plusieurs à la fois : salaire de base et jour de paie déduits. Acompte, primes, 13e mois. Le jour de paie suit les week-ends et jours fériés. |
| 🔁 **Prélèvements et revenus récurrents** | Retrouvés automatiquement dans tes relevés, puis inscrits tout seuls au bon jour ouvré (calendrier bancaire français), montant ajustable mois par mois. |
| 🧾 **Opérations** | Saisie express d'une dépense (`Ctrl+D`), regroupement par jour, export CSV pour Excel. |
| 📥 **Import de relevés et de tableaux Excel** | Fichiers OFX, CSV ou relevés mensuels en PDF de ta banque, et tes anciens tableaux Excel (onglets et colonnes reconnus automatiquement). Doublons écartés, catégories proposées automatiquement. |
| 👛 **Budget et enveloppes** | Ce que le salaire couvre, ce qui reste, l'argent mis de côté pour les projets. |
| 🎯 **Épargne** | Livrets, fonds d'urgence et objectifs avec date cible et progression. |
| 📈 **Investissements et patrimoine** | Répartition de tes placements, évolution du patrimoine total relevée chaque jour. |
| 🌍 **Marchés** | Grands indices et cryptos avec graphiques, équivalent en euros au taux de la BCE. |
| 🔮 **Prévisions** | Le solde mois par mois sur 3 mois à 2 ans. |
| 🤖 **Argos, assistant IA local** | Répond sur tes chiffres en langage clair, avec un modèle qui tourne sur ton PC (Ollama). Rien ne part sur Internet. Argos explique, il ne conseille pas : ce n'est pas un conseiller en investissement. |
| 💾 **Copies de secours** | Une copie chiffrée par jour, à l'ouverture. Recopie possible sur une clé USB, un disque externe ou un dossier synchronisé, pour tout retrouver sur un autre PC. |
| 🌗 **Thème sombre ou clair** | Ou celui de Windows, au choix dans les paramètres. |

## Pas besoin de tout saisir

Tu n'as pas à recopier tes comptes à la main. Donne au logiciel les documents que tu as déjà, il fait le travail, et **tu vérifies tout avant que quoi que ce soit soit ajouté**. Les fichiers sont lus sur ton PC : rien n'est envoyé sur Internet.

- **Fiches de paie en PDF** : dépose les dernières, plusieurs d'un coup. Le salaire de base, le net versé et ton jour de paie sont déduits.
- **Relevés de compte** (OFX, CSV ou relevé mensuel en PDF) : les prélèvements et les revenus qui reviennent chaque mois (loyer, électricité, abonnements, allocations…) sont repérés tout seuls.
- **Tes tableaux Excel** (`.xlsx`) : tu tenais tes comptes dans Excel ? Les onglets et les colonnes (date, libellé, montant ou dépenses/recettes, catégorie) sont reconnus automatiquement ; tu corriges si besoin, les lignes de total sont écartées. Ton fichier n'est jamais modifié.

L'assistant **Remplir automatiquement** te guide au premier lancement, et reste disponible ensuite dans les Paramètres.

<table>
<tr>
<td width="50%"><img src="assets/remplir-auto-dark.png" alt="Assistant Remplir automatiquement"><br><sub><b>Remplir automatiquement</b> : salaire et prélèvements trouvés dans tes documents</sub></td>
<td width="50%"><img src="assets/import-excel-dark.png" alt="Import d'un tableau Excel"><br><sub><b>Import Excel</b> : onglets et colonnes reconnus, aperçu avant l'ajout</sub></td>
</tr>
</table>

## Aperçu

<table>
<tr>
<td width="50%"><img src="assets/patrimoine-dark.png" alt="Patrimoine"><br><sub><b>Patrimoine</b> : répartition et évolution</sub></td>
<td width="50%"><img src="assets/budget-light.png" alt="Budget"><br><sub><b>Budget</b> : ce que couvre le salaire, ce qui reste</sub></td>
</tr>
<tr>
<td><img src="assets/operations-dark.png" alt="Opérations"><br><sub><b>Opérations</b> : jour par jour, catégories, export CSV</sub></td>
<td><img src="assets/previsions-light.png" alt="Prévisions"><br><sub><b>Prévisions</b> : le solde des prochains mois</sub></td>
</tr>
<tr>
<td><img src="assets/assistant-dark.png" alt="Argos"><br><sub><b>Argos</b> : le point sur le mois, calculé sur tes chiffres</sub></td>
<td><img src="assets/epargne-light.png" alt="Épargne"><br><sub><b>Épargne</b> : objectifs et progression</sub></td>
</tr>
<tr>
<td><img src="assets/marches-dark.png" alt="Marchés"><br><sub><b>Marchés</b> : indices, cryptos, équivalent en euros</sub></td>
<td><img src="assets/investissements-dark.png" alt="Investissements"><br><sub><b>Investissements</b> : répartition par support</sub></td>
</tr>
<tr>
<td><img src="assets/prelevements-dark.png" alt="Prélèvements"><br><sub><b>Prélèvements</b> : le mois en un coup d'œil, prochaines échéances</sub></td>
<td><img src="assets/accueil-light.png" alt="Tableau de bord, thème clair"><br><sub><b>Thème clair</b> : au choix, ou celui de Windows</sub></td>
</tr>
</table>

## Tes données restent à toi

<div align="center">
<img src="assets/connexion-dark.png" alt="Écran de connexion" width="900">
<br><sub>L'écran de connexion : ton mot de passe ouvre la base chiffrée, rien ne part sur Internet.</sub>
</div>

### Ton accès

- **Base chiffrée** (SQLCipher, AES-256) : sans ton mot de passe ou ta clé de récupération, le fichier est illisible, même copié sur un autre ordinateur.
- **Mot de passe jamais enregistré en clair.** Il est demandé à chaque ouverture du logiciel.
- **Verrouillage automatique** après une heure sans utilisation : la base est refermée, pas seulement cachée.
- **Clé de récupération** donnée à la création de l'accès, en cas d'oubli du mot de passe.

> [!IMPORTANT]
> Note ta clé de récupération et garde-la en lieu sûr. Si tu perds à la fois ton mot de passe et cette clé, **personne ne peut rouvrir tes données**, pas même l'auteur.

### Tes copies de secours

- **Automatiques** : une par jour à l'ouverture, les 30 dernières sont gardées. Tu peux aussi en créer une quand tu veux.
- **Chiffrées et vérifiées** : chaque copie est relue en entier avant d'être gardée.
- **Hors de ton PC, si tu le choisis** : clé USB, disque externe ou dossier synchronisé, à régler dans les Paramètres. C'est ce qui te protège d'une panne de disque.
- **Restaurables sur un autre PC**, avec ton mot de passe ou ta clé de récupération : au premier lancement, choisis « J'ai déjà une copie de secours ». Chaque copie est faite de deux fichiers (`.db` et `.keys.json`) : garde bien les deux.

### Des enregistrements protégés

- **Imports tout ou rien** : si l'enregistrement d'un relevé échoue, rien n'est ajouté à moitié. Tu recommences, sans doublon ni tri à faire.
- **Copie avant changement** : quand une nouvelle version modifie la structure de la base, une copie vérifiée est faite avant. Sans cette copie, la base n'est pas touchée.

### Des mises à jour vérifiées

- Chaque mise à jour est **signée**, et le logiciel contrôle la signature et le numéro de version avant de l'installer. Un fichier modifié est refusé.

### Une IA qui reste chez toi

- Argos n'utilise que des modèles installés sur ton PC. Les modèles « cloud » d'Ollama, qui enverraient tes questions sur Internet, sont **refusés**.

**Aucun compte en ligne, aucun traceur.** Les seules connexions servent aux marchés (cours, actualité, taux de change), aux mises à jour et, si tu l'actives, à l'installation de l'IA. Elles n'envoient aucun de tes chiffres (détail ci-dessous).

## Confidentialité

**L'auteur ne reçoit aucune donnée.** Pas de statistiques d'utilisation, pas de rapport de plantage, pas de compte : tes opérations, soldes, salaires et conversations avec Argos restent sur ton PC.

Le logiciel contacte seulement les services ci-dessous. C'est ton ordinateur qui les appelle directement. Comme pour toute visite d'un site web, ils voient ton adresse IP, mais **aucune de tes données financières ne leur est envoyée**.

| Service | Pourquoi | Ce qui est envoyé |
|---|---|---|
| [GitHub](https://github.com) | Rechercher et télécharger les mises à jour | Rien d'autre que la demande du fichier de version |
| [Yahoo Finance](https://finance.yahoo.com) | Cours des indices et cryptos de l'onglet Marchés | Une liste fixe d'indices, identique pour tout le monde, **jamais tes placements** |
| [Google News](https://news.google.com) | Titres de l'actualité économique pour le point marchés | Une recherche fixe, identique pour tout le monde |
| [Frankfurter](https://frankfurter.dev) | Taux de change de la BCE | La liste des devises |
| [Ollama](https://ollama.com) | Installer l'IA locale et ses modèles, si tu choisis d'activer Argos | Rien d'autre que le téléchargement |

Ces services appliquent leurs propres règles de confidentialité. Si tu n'ouvres pas l'onglet Marchés et n'installes pas Argos, seule la recherche de mise à jour a lieu.

## Essayer avant de saisir tes chiffres

<div align="center">
<img src="assets/premier-lancement-dark.png" alt="Premier lancement avec le bouton Découvrir avec des données fictives" width="900">
<br><sub>Dès le premier lancement : crée ton accès, ou découvre d'abord le logiciel avec des données fictives.</sub>
</div>

Pas envie de tout remplir pour voir à quoi ça ressemble ? Clique sur **Découvrir avec des données fictives** sur l'écran d'accueil.

- La démonstration s'ouvre **dans une fenêtre à part**, avec un salaire, des prélèvements, une épargne et des placements inventés.
- Les dates suivent **le mois en cours**, donc tout est vivant : avancement de la période, prochaines échéances, jour de paie.
- **Tes propres données ne sont jamais ouvertes.** Un bandeau rappelle que tout est fictif, et **Quitter la démonstration** referme la fenêtre.

## Installer

1. Télécharge `Gestionnaire-Finance_<version>_x64-setup.exe` dans la [**dernière version**](https://github.com/Nalro-ia/gestionnaire-finance-releases/releases/latest).
2. Lance-le. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**. L'installeur n'a pas encore de certificat de signature payant.
3. Choisis ton identifiant et ton mot de passe, puis note la clé de récupération. Tu peux aussi commencer par **Découvrir avec des données fictives**.

Les **mises à jour sont ensuite proposées** à l'ouverture du logiciel, avec une signature vérifiée. Tes données sont conservées.

**Configuration :** Windows 10 ou 11, 64 bits. Argos est facultatif : au premier lancement, le logiciel propose d'installer l'IA locale et choisit un modèle adapté à ton PC.

## Un avis, un problème ?

Écris-le dans les [**Issues**](https://github.com/Nalro-ia/gestionnaire-finance-releases/issues/new/choose) de ce dépôt (un compte GitHub gratuit suffit). Toute idée d'amélioration est la bienvenue.

> [!WARNING]
> Les Issues sont **publiques** : tout le monde peut les lire. N'y mets **jamais de vrais montants, relevés, noms ou numéros de compte**, ni de capture de tes vraies données. Pour montrer un problème en image, masque d'abord les chiffres et les noms.

---

<div align="center">
<sub>Captures et vidéo réalisées avec le mode démonstration du logiciel : toutes les données affichées sont fictives.<br>
Utilisation soumise à la licence acceptée à l'installation : usage personnel et familial, redistribution interdite sans l'accord de l'auteur.<br>
© 2026 Nalro-ia. Tous droits réservés.</sub>
</div>
