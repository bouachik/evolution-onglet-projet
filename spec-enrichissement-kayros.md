# SPEC PRODUIT — Enrichissement fonctionnel Kayros

**Version** : 1.0  
**Date** : 10 mars 2026  
**Auteur** : Product Manager  
**Destinataire** : Équipe technique Kayros  
**Démo interactive** : `projets.html` (à ouvrir en local pour visualiser chaque fonctionnalité décrite)

---

## Contexte

L'objectif est d'enrichir l'expérience conseiller dans Kayros en ajoutant des fonctionnalités d'action directe depuis la fiche prospect, un système d'emailing intégré, l'intégration des appels Aircall dans le parcours, et un système de notifications temps réel.

Les éléments **existants** sur lesquels on s'appuie :
- Page Projets avec liste et filtres
- Drawer fiche contact (adhérent, conjoint, enfant)
- Qualification prospect dans le drawer
- Onglet Activités (statuts + qualifications uniquement aujourd'hui)
- Page Notifications (affichage basique d'un rappel texte issu du calendrier)
- Système de tâches (liste, détail, clôture)

La spec ci-dessous couvre **uniquement les éléments nouveaux ou à enrichir**.

---

## MODULE 1 — Barre d'actions rapides (CTA Bar)

### 1.1 Description

Ajouter une barre d'icônes d'actions rapides dans le drawer fiche contact, positionnée entre les informations d'identité du prospect et les onglets (Informations, Projets, Activités, Notes).

### 1.2 Fonctionnement

| Icône | Action au clic | Détail |
|-------|---------------|--------|
| Créer une tâche | Ouvre le modal de création de tâche (cf. Module 2) | — |
| Appeler | Déclenche un appel via Aircall (cf. Module 4) | — |
| Envoyer un email | Ouvre le composeur email (cf. Module 3) | — |

> D'autres actions (notes, édition de fiche) pourront être ajoutées ultérieurement grâce au design scalable de la barre.

### 1.3 Règles UX

- Chaque icône affiche un **tooltip au survol** indiquant l'action (ex : "Créer une tâche").
- Le design doit être **scalable** : l'ajout d'une nouvelle icône ne doit pas casser le layout. Utiliser un conteneur flex avec espacement automatique.
- Les icônes sont des boutons carrés avec bordure, au survol : changement de couleur + léger effet de surélévation.

### 1.4 Règles métier

- La barre est visible **uniquement quand le drawer est ouvert**.
- Toutes les actions sont contextuelles au prospect affiché dans le drawer.
- Si le prospect n'a pas d'email renseigné, l'icône email doit être **désactivée** (grisée, non cliquable) avec un tooltip "Aucun email renseigné".
- Si le prospect n'a pas de téléphone renseigné, l'icône appeler doit être **désactivée** avec un tooltip "Aucun téléphone renseigné".

---

## MODULE 2 — Création de tâche depuis la fiche prospect

### 2.1 Description

Permettre au conseiller de créer une tâche directement depuis le drawer fiche contact, via un modal. La tâche créée apparaît dans le système de tâches existant.

### 2.2 Déclenchement

Clic sur l'icône "Créer une tâche" dans la CTA Bar (Module 1).

### 2.3 Champs du formulaire

| Champ | Type | Obligatoire | Pré-remplissage |
|-------|------|-------------|-----------------|
| Type de tâche | Select | Non | "Tâche manuelle" par défaut |
| Titre | Texte | **Oui** | Vide |
| Champ associé (contact) | Affichage avec avatar | **Oui** | Pré-rempli avec le prospect du drawer (non modifiable) |
| Propriétaire | Select avec avatar | Non | Pré-rempli avec le conseiller connecté |
| Priorité | Select | Non | "Aucun" par défaut |
| Date et heure d'échéance | Datetime picker | **Oui** | Pré-rempli avec la date/heure courante |
| Instruction | Textarea | Non | Vide |

**Options du champ "Type de tâche"** : Tâche manuelle, Appel, Email, Relance.

**Options du champ "Priorité"** : Aucun, Basse, Moyenne, Haute.

### 2.4 Règles métier

- Le **champ associé** est automatiquement lié au prospect affiché dans le drawer. Le conseiller ne peut pas le modifier depuis ce contexte.
- À la soumission, la tâche est créée avec le statut **"À faire"**.
- La tâche apparaît immédiatement dans la **liste des tâches** (onglet Tâches).
- Une **confirmation visuelle** (toast) s'affiche : `Tâche "{titre}" créée pour {Prénom Nom}`.

### 2.5 Validation et erreurs

| Cas | Comportement |
|-----|-------------|
| Titre vide | Focus sur le champ + bordure rouge. Pas de soumission. |
| Date d'échéance vide | Focus sur le champ + bordure rouge. Pas de soumission. |
| Soumission réussie | Fermeture du modal + toast de confirmation |

### 2.6 Format du modal

- Le modal s'affiche **par-dessus** le drawer (overlay sombre).
- Layout en **deux colonnes** : champs du formulaire à gauche, instruction (textarea) à droite.
- Boutons en pied : "Annuler" (texte, ferme le modal) et "Créer une tâche" (bouton principal).
- Fermeture possible par : bouton X, bouton Annuler, clic sur l'overlay, touche Échap.

### 2.7 Workflow

```mermaid
flowchart TD
    A[Conseiller ouvre le drawer fiche prospect] --> B[Clic sur icône 'Créer une tâche']
    B --> C[Ouverture du modal par-dessus le drawer]
    C --> D[Pré-remplissage automatique :\n- Contact = prospect du drawer\n- Propriétaire = conseiller connecté\n- Échéance = date/heure courante\n- Type = Tâche manuelle\n- Priorité = Aucun]
    D --> E[Conseiller remplit le formulaire]
    E --> F[Clic 'Créer une tâche']
    F --> G{Titre renseigné ?}
    G -- Non --> H[Bordure rouge sur Titre\nFocus sur le champ]
    H --> E
    G -- Oui --> I{Date d'échéance renseignée ?}
    I -- Non --> J[Bordure rouge sur Échéance\nFocus sur le champ]
    J --> E
    I -- Oui --> K[Création de la tâche\nStatut = 'À faire']
    K --> L[Fermeture du modal]
    L --> M[Toast : 'Tâche créée pour Prénom Nom']
    L --> N[La tâche apparaît dans l'onglet Tâches]
    L --> O[Si échéance atteinte → notification Module 6]

    E --> P[Clic Annuler / X / Overlay / Échap]
    P --> Q[Fermeture du modal\nAucune donnée sauvegardée]
```

---

## MODULE 3 — Composeur email & Modèles

### 3.1 Description

Intégrer un composeur email dans le drawer permettant au conseiller d'envoyer un email au prospect. Le conseiller peut rédiger un email libre ou utiliser un modèle prédéfini.

### 3.2 Déclenchement

Clic sur l'icône "Envoyer un email" dans la CTA Bar (Module 1).

### 3.3 Interface du composeur

Le composeur apparaît comme un **panneau ancré en bas du drawer** (même largeur que le drawer), remontant depuis le bas de l'écran. Il occupe toute la hauteur disponible.

**Éléments du composeur :**

| Zone | Contenu |
|------|---------|
| En-tête | "Nouveau message" + bouton minimiser + bouton fermer |
| Champ "De" | Conseiller connecté (nom + email), non modifiable |
| Champ "À" | Pré-rempli avec le prospect (avatar + nom + email), non modifiable dans ce contexte. Lien "Ajouter Cc" |
| Champ "Objet" | Texte libre. Pré-rempli si un modèle est sélectionné |
| Zone de rédaction | Textarea libre. Bouton "Modèles" en haut pour accéder aux modèles |
| Signature | Toujours affichée en bas de la zone de rédaction (non modifiable par le conseiller) |
| Barre d'outils | Gras, Italique, Lien, Pièce jointe |
| Pied | Boutons "Annuler" et "Envoyer" |

### 3.4 Système de modèles

Au clic sur le bouton **"Modèles"**, un dropdown s'affiche avec la liste des modèles disponibles. Chaque modèle affiche :
- Un nom
- Une description courte
- Une icône distinctive

Au clic sur un modèle :
- Le champ **Objet** est automatiquement rempli avec l'objet du modèle.
- La **zone de rédaction** est automatiquement remplie avec le corps du modèle.
- Les **variables dynamiques** sont remplacées par les données du prospect.

**Variables dynamiques supportées :**

| Variable | Remplacée par |
|----------|--------------|
| `{PRENOM}` | Prénom du prospect |
| `{NOM}` | Nom du prospect |
| `{CIVILITE}` | Civilité du prospect (M., Mme) |
| `{TELEPHONE_CONSEILLER}` | Téléphone du conseiller |
| `{EMAIL_CONSEILLER}` | Email du conseiller |
| `{PRENOM_CONSEILLER}` | Prénom du conseiller |
| `{NOM_CONSEILLER}` | Nom du conseiller |

**Les modèles sont gérés côté back-office.** L'équipe doit prévoir une interface d'administration (CRUD) pour créer/modifier/supprimer des modèles. Chaque modèle contient :
- Libellé
- Type d'envoi (Conseiller, Système)
- Objectif (description interne)
- Objet de l'email
- Corps de l'email (avec variables)

### 3.5 Signature

La signature du conseiller est **systématiquement ajoutée** en bas de chaque email, qu'il soit libre ou basé sur un modèle. Elle n'est pas éditable par le conseiller dans le composeur.

Format de la signature :
```
Votre conseiller MILIS
{PRENOM_CONSEILLER} {NOM_CONSEILLER}
{TELEPHONE_CONSEILLER}
```

### 3.6 Règles métier

- L'email est envoyé à l'adresse email du prospect affichée dans la fiche contact.
- L'envoi d'un email **crée automatiquement une entrée dans l'onglet Activités** du prospect (cf. Module 5) avec : date, objet, destinataire, et nom du modèle utilisé (le cas échéant).
- Le conseiller peut modifier le contenu d'un modèle après sélection (le modèle pré-remplit, mais le texte reste éditable).
- Après envoi, le composeur se ferme et un toast de confirmation s'affiche : `Email envoyé à {Prénom Nom}`.

### 3.7 Minimisation

Le composeur peut être **minimisé** (réduit à sa barre de titre) pour permettre au conseiller de consulter la fiche prospect sans fermer le brouillon. Clic sur la barre de titre pour le ré-ouvrir.

### 3.8 Validation et erreurs

| Cas | Comportement |
|-----|-------------|
| Objet vide | Le champ Objet se met en surbrillance rouge. Pas d'envoi. |
| Corps vide | L'envoi est autorisé (email avec signature seule) |
| Prospect sans email | Le composeur ne doit pas pouvoir s'ouvrir (cf. Module 1, icône désactivée) |

### 3.9 Workflow

```mermaid
flowchart TD
    A[Clic sur icône 'Email' dans CTA Bar] --> B{Prospect a un email ?}
    B -- Non --> B1[Icône désactivée\nTooltip : 'Aucun email renseigné']
    B -- Oui --> C[Ouverture du composeur\nen bas du drawer]
    C --> D[Pré-remplissage :\n- De = conseiller connecté\n- À = prospect\n- Signature = auto-ajoutée]
    D --> E{Choix du conseiller}

    E --> F[Rédaction libre]
    F --> G[Saisie objet + corps]

    E --> H[Clic 'Modèles']
    H --> I[Affichage dropdown des modèles]
    I --> J[Sélection d'un modèle]
    J --> K[Remplissage automatique :\n- Objet du modèle\n- Corps du modèle\n- Variables remplacées]
    K --> L[Conseiller peut modifier\nle contenu pré-rempli]

    G --> M[Clic 'Envoyer']
    L --> M

    M --> N{Objet renseigné ?}
    N -- Non --> O[Bordure rouge sur Objet\nPas d'envoi]
    O --> G
    N -- Oui --> P[Envoi de l'email]
    P --> Q[Fermeture du composeur]
    Q --> R[Toast : 'Email envoyé à Prénom Nom']
    Q --> S[Activité email ajoutée\ndans timeline Module 5]

    E --> T[Clic 'Minimiser']
    T --> U[Composeur réduit à la barre de titre\nBrouillon conservé]
    U --> V[Clic sur la barre]
    V --> C

    E --> W[Clic 'Fermer' / Annuler]
    W --> X[Fermeture du composeur\nBrouillon perdu]
```

---

## MODULE 4 — Intégration Aircall dans le parcours conseiller

### 4.1 Description

Intégrer les données d'appels Aircall dans le parcours conseiller : déclencher un appel depuis la fiche contact et afficher l'historique des appels dans les activités.

### 4.2 Déclenchement d'un appel

Clic sur l'icône **"Appeler"** dans la CTA Bar (Module 1).

**Comportement attendu :**
- Le clic déclenche un appel sortant via le widget/SDK Aircall vers le numéro de téléphone principal du prospect.
- Aircall gère l'appel (sonnerie, décrochage, raccrochage).
- Les données de l'appel sont récupérées via **webhook Aircall** à la fin de l'appel.

### 4.3 Données récupérées via webhook Aircall

Pour chaque appel, les données suivantes doivent être récupérées et stockées :

| Donnée | Description |
|--------|------------|
| ID Aircall | Identifiant unique de l'appel côté Aircall |
| Direction | Entrant (`inbound`) ou Sortant (`outbound`) |
| Statut | Répondu (`answered`), Manqué (`missed`), Messagerie (`voicemail`) |
| Durée | Durée en secondes |
| Numéro | Numéro appelé ou appelant |
| Utilisateur | Conseiller ayant passé/reçu l'appel |
| Date/heure | Timestamp de l'appel |
| Enregistrement | URL de l'enregistrement (si disponible) |

### 4.4 Affichage dans les activités

Chaque appel Aircall apparaît dans l'onglet **Activités** du prospect concerné (cf. Module 5) avec :
- Icône colorée selon le statut : vert (répondu), rouge (manqué), orange (messagerie)
- Badge **"Aircall"** pour identifier la source
- Direction (Entrant / Sortant)
- Numéro, durée formatée
- Lien **"Écouter"** si un enregistrement est disponible (appels répondus > 1 min, messageries)
- ID Aircall affiché en métadonnée

### 4.5 Appels entrants manqués

Lorsqu'un appel entrant est manqué (le prospect tente de rappeler le conseiller) :
1. Le numéro entrant est **matché** avec les prospects en base.
2. Si un prospect est identifié, une **notification temps réel** est déclenchée (cf. Module 6).
3. L'appel est tracé dans les activités du prospect.

### 4.6 Règles métier

- Un appel (entrant ou sortant) est **automatiquement rattaché** au prospect dont le numéro de téléphone correspond.
- Si aucun prospect ne correspond au numéro, l'appel est tracé dans un journal global mais n'apparaît dans aucune fiche prospect.
- Les données Aircall sont en **lecture seule** : le conseiller ne peut pas modifier ou supprimer un appel.

### 4.7 Workflow — Appel sortant (conseiller appelle)

```mermaid
flowchart TD
    A[Clic sur icône 'Appeler' dans CTA Bar] --> B{Prospect a un téléphone ?}
    B -- Non --> B1[Icône désactivée\nTooltip : 'Aucun téléphone renseigné']
    B -- Oui --> C[Déclenchement appel sortant\nvia SDK Aircall]
    C --> D[Aircall gère l'appel :\nsonnerie → conversation → raccrochage]
    D --> E[Webhook Aircall reçu\nen fin d'appel]
    E --> F{Statut de l'appel}
    F --> G[Répondu]
    F --> H[Non répondu]
    F --> I[Messagerie]
    G --> J[Activité créée dans timeline\nIcône verte · badge 'Aircall'\nDurée + enregistrement si > 1min]
    H --> J2[Activité créée dans timeline\nIcône rouge · badge 'Aircall'\nDurée = 0]
    I --> J3[Activité créée dans timeline\nIcône orange · badge 'Aircall'\nEnregistrement disponible]
```

### 4.8 Workflow — Appel entrant (prospect rappelle)

```mermaid
flowchart TD
    A[Appel entrant reçu\nvia webhook Aircall] --> B[Extraction du numéro appelant]
    B --> C{Matching avec un prospect\nen base de données ?}
    C -- Non --> D[Appel tracé dans le journal global\nAucune fiche prospect associée]
    C -- Oui --> E[Prospect identifié]
    E --> F{Statut de l'appel}
    F --> G[Répondu]
    F --> H[Manqué]
    F --> I[Messagerie]
    G --> J[Activité 'Appel entrant répondu'\najoutée dans timeline du prospect]
    H --> K[Activité 'Appel entrant manqué'\najoutée dans timeline du prospect]
    K --> L[🔴 Notification temps réel\n'Le prospect a rappelé !'\ncf. Module 6]
    I --> M[Activité 'Messagerie vocale'\najoutée dans timeline du prospect]
```

---

## MODULE 5 — Enrichissement de l'onglet Activités

### 5.1 Description

L'onglet Activités dans le drawer fiche contact existe déjà et affiche les changements de statut et les qualifications. Il doit être enrichi pour afficher également les emails envoyés et les appels Aircall.

### 5.2 Types d'activités affichées

| Type | Source | Icône | Couleur | Badge |
|------|--------|-------|---------|-------|
| Changement de statut | Automatique (système) | Flèches swap | Teal | "Statut" |
| Qualification | Manuel (conseiller) | Label | Orange | "Qualif." |
| **Email envoyé** | Manuel (conseiller) — **NOUVEAU** | Enveloppe | Bleu | "Email" |
| **Appel répondu** | Aircall webhook — **NOUVEAU** | Téléphone | Vert | "Aircall" |
| **Appel manqué** | Aircall webhook — **NOUVEAU** | Téléphone barré | Rouge | "Aircall" |
| **Messagerie vocale** | Aircall webhook — **NOUVEAU** | Messagerie | Orange | "Aircall" |

### 5.3 Détail d'une activité email

- **Objet** de l'email
- **Destinataire** (email du prospect)
- **Modèle utilisé** (nom du modèle, ou rien si email libre)
- **Conseiller** ayant envoyé l'email

### 5.4 Détail d'une activité appel

- **Direction** : Entrant / Sortant
- **Numéro**
- **Durée** formatée (ex : "3min 07s")
- **Conseiller** ayant passé/reçu l'appel
- **Lien "Écouter"** si enregistrement disponible
- **ID Aircall**

### 5.5 Filtrage

Ajouter des boutons de filtre en haut de l'onglet Activités :

| Filtre | Affiche |
|--------|---------|
| Tout | Toutes les activités |
| Emails | Uniquement les emails envoyés |
| Appels | Uniquement les appels Aircall |
| Qualifications | Uniquement les qualifications |
| Statuts | Uniquement les changements de statut |

Le filtre actif est visuellement distingué (bouton plein).

### 5.6 Présentation

- Les activités sont affichées en **timeline chronologique** (plus récente en haut).
- Chaque activité est une **carte** avec : icône à gauche (point coloré sur la timeline), en-tête (type + badge + date relative), détail, métadonnées.
- La timeline a une **ligne verticale continue** reliant les points.

### 5.7 Compteur dans l'onglet

L'onglet "Activités" affiche le **nombre total d'activités** entre parenthèses : `Activités (12)`. Ce compteur se met à jour en temps réel.

---

## MODULE 6 — Notifications temps réel & Page Notifications enrichie

### 6.1 Description

Mettre en place un système de notifications pour alerter le conseiller de manière visible sur deux événements critiques :
1. **Rappel de tâche** arrivée à échéance
2. **Appel entrant manqué** d'un prospect identifié

### 6.2 Notifications push (banners temps réel)

Lorsqu'un événement déclencheur survient, une **notification banner** apparaît en haut à droite de l'écran.

**Caractéristiques du banner :**

| Élément | Détail |
|---------|--------|
| Position | Fixe, haut à droite |
| Animation | Glisse depuis la droite |
| Durée | Visible 8 secondes puis disparaît automatiquement |
| Barre de progression | Barre en bas du banner indiquant le temps restant |
| Empilement | Les banners se stackent verticalement si plusieurs arrivent |
| Bordure gauche | Colorée selon le type (orange = tâche, vert = appel) |
| Icône | Adaptée au type |
| Contenu | Titre, message détaillé (nom du prospect, tâche, numéro), date |
| Actions | Bouton principal ("Ouvrir la fiche" / "Rappeler") + bouton "Ignorer" |
| Fermeture | Croix au survol, bouton "Ignorer", ou expiration automatique |

### 6.3 Événements déclencheurs

**6.3.1 Rappel de tâche**

- **Déclencheur** : une tâche atteint sa date d'échéance et son statut est "À faire".
- **Titre** : "Rappel de tâche"
- **Contenu** : Nom de la tâche, nom du prospect, date d'échéance
- **Action principale** : "Voir la tâche" → ouvre le drawer du prospect concerné et redirige vers la tâche dans l'onglet Tâches
- **Badge** : "Tâche" (orange)

**6.3.2 Appel entrant manqué (prospect rappelle)**

- **Déclencheur** : webhook Aircall signale un appel entrant manqué dont le numéro correspond à un prospect.
- **Titre** : "Le prospect a rappelé !"
- **Contenu** : Nom du prospect, numéro de téléphone, mention "Appel entrant manqué"
- **Action principale** : "Ouvrir la fiche" → ouvre le drawer du prospect concerné
- **Badge** : "Aircall" (vert)

> **Point d'attention** : la notification d'appel entrant manqué est **critique** pour l'activité commerciale. Le prospect qui rappelle est un signal d'intérêt fort. Cette notification doit être la plus visible possible.

### 6.4 Badge sidebar

L'item **"Notifications"** dans la sidebar affiche un **badge numérique rouge** indiquant le nombre de notifications non lues. Le badge disparaît quand toutes les notifications sont lues.

### 6.5 Page Notifications (enrichissement)

La page Notifications existante doit être enrichie pour devenir un **centre de notifications complet**.

**En-tête :**
- Titre "Notifications"
- Bouton "Tout marquer comme lu"

**Filtres :**

| Filtre | Affiche |
|--------|---------|
| Toutes | Toutes les notifications |
| Tâches | Uniquement les rappels de tâches |
| Appels manqués | Uniquement les appels entrants manqués |
| Non lues | Uniquement les notifications non lues |

**Liste :**

Chaque notification est une ligne avec :
- Icône colorée (orange tâche, vert appel)
- Titre + message détaillé
- Date relative (ex : "Il y a 2h", "09/03/2026 17:45")
- **Indicateur non lu** : point bleu à droite + barre colorée à gauche + fond légèrement bleuté
- Bouton d'action ("Voir la tâche" ou "Ouvrir la fiche")

**Interactions :**
- Cliquer sur une notification la **marque comme lue** (supprime l'indicateur visuel).
- Cliquer sur le bouton d'action **navigue vers la page Projets** et ouvre le drawer du prospect concerné.
- "Tout marquer comme lu" marque toutes les notifications comme lues et remet le badge sidebar à zéro.

### 6.6 Règles métier

- Les notifications sont **persistantes** : elles restent dans la page même après lecture.
- Les notifications sont triées par **date décroissante** (plus récente en haut).
- Le badge sidebar reflète le nombre de notifications **non lues** en temps réel.
- Une notification doit contenir suffisamment d'information pour que le conseiller puisse **décider de l'action sans avoir à cliquer** (nom du prospect, nature de l'événement, date).

### 6.7 Workflow — Cycle de vie d'une notification

```mermaid
flowchart TD
    A{Événement déclencheur} --> A1[Tâche atteint sa date d'échéance\nStatut = 'À faire']
    A --> A2[Webhook Aircall :\nappel entrant manqué\nprospect identifié]

    A1 --> B[Création de la notification\nStatut = non lue]
    A2 --> B

    B --> C[Banner temps réel\nglisse en haut à droite]
    B --> D[Badge sidebar\nincrémenté +1]
    B --> E[Notification ajoutée\nen page Notifications]

    C --> F[Visible 8 secondes\nBarre de progression]
    F --> G{Action du conseiller}
    G --> H[Clic 'Ouvrir la fiche']
    G --> I[Clic 'Ignorer']
    G --> J[Expiration automatique]
    G --> K[Clic fermer ✕]

    H --> L[Navigation vers page Projets\nOuverture du drawer prospect]
    H --> M[Notification marquée comme lue]
    I --> N[Banner disparaît\nNotification reste non lue]
    J --> N
    K --> N

    M --> O[Badge sidebar décrémenté]
    M --> P[Indicateur visuel retiré\nen page Notifications]
```

### 6.8 Workflow — Page Notifications

```mermaid
flowchart TD
    A[Conseiller accède à\nla page Notifications] --> B[Affichage de toutes\nles notifications]
    B --> C{Filtrage}
    C --> D[Toutes]
    C --> E[Tâches uniquement]
    C --> F[Appels manqués uniquement]
    C --> G[Non lues uniquement]

    B --> H{Action sur une notification}
    H --> I[Clic sur la ligne]
    I --> J[Notification marquée comme lue\nIndicateur visuel retiré\nBadge sidebar mis à jour]

    H --> K[Clic sur bouton d'action\n'Voir la tâche' / 'Ouvrir la fiche']
    K --> L[Navigation vers page Projets\nOuverture du drawer prospect]
    K --> J

    B --> M[Clic 'Tout marquer comme lu']
    M --> N[Toutes les notifications\npassent en statut lu]
    N --> O[Badge sidebar = 0]
    N --> P[Tous les indicateurs\nvisuels retirés]
```

---

## Synthèse des dépendances entre modules

```
Module 1 (CTA Bar)
  ├── Module 2 (Création de tâche) — déclenché par icône "tâche"
  ├── Module 3 (Email & Modèles) — déclenché par icône "email"
  └── Module 4 (Aircall) — déclenché par icône "appeler"

Module 4 (Aircall)
  ├── Module 5 (Activités enrichies) — les appels alimentent la timeline
  └── Module 6 (Notifications) — les appels manqués déclenchent des notifications

Module 3 (Email)
  └── Module 5 (Activités enrichies) — les emails envoyés alimentent la timeline

Module 2 (Création de tâche)
  └── Module 6 (Notifications) — les tâches à échéance déclenchent des notifications
```

**Ordre de livraison recommandé :**

1. **Module 1** (CTA Bar) — prérequis pour les modules 2, 3, 4
2. **Module 5** (Activités enrichies) — prépare la structure pour recevoir les données
3. **Module 2** (Création de tâche) + **Module 3** (Email & Modèles) — peuvent être développés en parallèle
4. **Module 4** (Aircall) — nécessite l'intégration webhook
5. **Module 6** (Notifications) — dernier car dépend de tous les autres comme sources d'événements

---

## Référence démo

Toutes les fonctionnalités décrites dans cette spec sont **démontrables** dans le fichier `projets.html`. L'équipe tech peut l'ouvrir dans un navigateur pour :
- Visualiser le rendu visuel attendu
- Tester les interactions (clic, hover, transitions)
- Comprendre les flux utilisateur de bout en bout

La barre de simulation en bas de la démo permet de déclencher des notifications pour tester le comportement temps réel.
