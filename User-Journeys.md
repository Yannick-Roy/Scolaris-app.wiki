# Parcours utilisateurs (User Journeys) — Scolaris

Ce document cartographie les parcours utilisateurs majeurs de l'application Scolaris. Chaque parcours analyse l'expérience vécue à travers les phases d'actions, les émotions, les points de friction (*pain points*) et les opportunités de conception.

---

## Parcours 1 : Le rush du matin (morning rush)

* **Acteur principal** : Antony (Parent) et Henri (Élève)
* **Objectif** : Vérifier le passage du bus et quel est le premier cours de la journée est la première action de la journée entre 6h30 et 7h35.
* **Contexte physique & émotionnel** : Stress élevé, contrainte de temps.

[ 1. Réveil ] ➔ [ 2. Ouverture App ] ➔ [ 3. Lecture Bus/Cours ] ➔ [ 4. Départ ]

| Phase | Actions de l'utilisateur | Pense & Ressent | Points de friction (Pain Points) | Opportunités UX & Solutions Scolaris |
| :--- | :--- | :--- | :--- | :--- |
| **1. Réveil & Routine** | Se lève, prépare les effets scolaires. | *« Quel jour de cycle sommes-nous ? Le bus est-il à l'heure ? »* | Incertitude sur les changements de cycle après un congé ou un jour férié. | Affichage automatique du jour de cycle exact selon le calendrier officiel de l'école. |
| **2. Consultation Rapide** | Ouvre Scolaris d'un seul tap sur son téléphone. | *« Je veux l'information essentielle tout de suite, sans chercher dans des menus. »* | Applications lentes, publicités, demandes de connexion avec mot de passe. | **Zéro connexion** : Ouverture instantanée sur le tableau de bord avec données en cache local. |
| **3. Prise de Décision** | Lit le temps restant avant le bus (`4 min`) et le premier cours (`Maths - Local 216`). | *« Alexis a encore 5 minutes avant de sortir. Son sac est prêt pour les Maths. »* | Interfaces surchargées, petits caractères difficiles à lire de loin ou sous le soleil. | **Design conforme aux maquettes** : Grand badge bleu pour la ligne 20, décompte lisible en 48px et état `À l'arrêt`. |
| **4. Départ de la maison** | L'élève quitte la maison pour l'arrêt de bus. | *« Tout est sous contrôle, pas besoin de courir. »* | Stress des retards imprévus du bus. | Rafraîchissement automatique des données GPS en arrière-plan sans action requise. |

---

## Parcours 2 : Signalement d'absence ou de retard en 1 clic

* **Acteur principal** : Yannick (Parent)
* **Objectif** : Informer le secrétariat de l'école de l'absence ou du retard d'Alexis en moins de 30 secondes depuis son téléphone.
* **Contexte physique & émotionnel** : Imprévu du matin (enfant malade, rendez-vous médical urgence), frustration d'avoir à rédiger un courriel formel sur un clavier virtuel.

[ 1. Constat Imprévu ] ➔ [ 2. Tap "Signaler Absence" ] ➔ [ 3. Sélection Motif ] ➔ [ 4. Envoi Sécurisé ]

| Phase | Actions de l'utilisateur | Pense & Ressent | Points de friction (Pain Points) | Opportunités UX & Solutions Scolaris |
| :--- | :--- | :--- | :--- | :--- |
| **1. Constat** | L'enfant est malade au réveil. | *« Il faut que je prévienne l'école rapidement avant qu'ils ne m'appellent. »* | Recherche de l'adresse courriel exacte du secrétariat dans ses contacts. | Adresse du secrétariat pré-enregistrée en local lors de la configuration initiale. |
| **2. Rédaction** | Clique sur le bouton `🚨 Signaler une absence` dans Scolaris. | *« J'espère que le formulaire est court. »* | Saisie manuelle longue des formules de politesse et des détails sur smartphone. | Formulaire pré-rempli : Choix par puces (Absence/Retard/Départ), sélection de date et motif. |
| **3. Génération** | Valide le formulaire dans l'application. | *« Est-ce que le message est formel et complet ? »* | Risque de fumer ou de bloquer le serveur en envoyant un courriel automatisé. | L'application pré-rédige un courriel parfait et ouvre l'application de messagerie native du parent (Gmail/Mail). |
| **4. Envoi officiel** | Appuie sur "Envoyer" dans son client de courriel personnel. | *« Parfait, l'école est prévenue depuis mon adresse personnelle. »* | Doutes sur la réception ou le blocage anti-spam des envois par serveurs tiers. | **Garantie 100% délivrabilité** : Le courriel part directement du compte réel du parent. |

---

## Parcours 3 : Configuration parent ➔ Synchronisation élève par QR code

* **Acteur principal** : Yannick (Parent) et Alexis (Élève)
* **Objectif** : Transférer l'emploi du temps, les locaux et les profs du téléphone du parent vers celui de l'enfant sans ressaisie et sans compte cloud.
* **Contexte physique & environnemental** : Début d'année scolaire, volonté de protéger la vie privée de l'enfant (moins de 16 ans) tout en lui offrant l'accès à son horaire.

[ Parent: Saisie 1-fois ] ➔ [ Parent: Génère QR ] ➔ [ Élève: Scan QR ] ➔ [ Élève: Mode Lecture ]

| Phase | Actions de l'utilisateur | Pense & Ressent | Points de friction (Pain Points) | Opportunités UX & Solutions Scolaris |
| :--- | :--- | :--- | :--- | :--- |
| **1. Configuration Parent** | Le parent entre les matières, profs et locaux une seule fois. | *« Je fais ça proprement pour toute l'année. »* | Répétition fastidieuse des mêmes saisies sur plusieurs appareils. | Interface de configuration simple enregistrée en local (`localStorage` / SQLite). |
| **2. Partage sécurisé** | Le parent appuie sur `📲 Partager à l'élève`. | *« Je ne veux pas créer de compte ni héberger les données de mon fils en ligne. »* | Inquiétudes liées à la vie privée (Loi 25 / PIPEDA) et à la création de profil mineur. | **Zéro-Serveur** : L'application encode l'ensemble de la configuration dans un QR Code local. |
| **3. Scan par l'Élève** | Alexis ouvre Scolaris sur son téléphone et scanne le QR Code du parent. | *« C'est génial, tout mon horaire s'affiche en une seconde ! »* | Fautes de frappe dans les adresses courriel ou les numéros de locaux par l'élève. | **Transfert instantané** : 100 % de l'horaire est répliqué sans aucune erreur de saisie. |
| **4. Verrouillage Élève** | L'application d'Alexis bascule en **Mode Consultation (Lecture seule)**. | *« Mon fils a son horaire mais ne peut pas envoyer de courriel au prof par erreur. »* | Envoi accidentel de messages ou modification involontaire de la grille par l'enfant. | **Contrôle Parental** : Les fonctions d'édition et de contact exigent le code PIN du parent pour s'ouvrir. |

---

## Alignement avec les principes d'accessibilité et d'inclusivité

1. **Usage à une main en mobilité** : Boutons d'action (*pills*) placés à portée de pouce et grands éléments tactiles pour les interactions rapides du matin [7].
2. **Accessibilité visuelle** : Contrastes forts (Fond `#F4F6F8`, cartes blanches `#FFFFFF`, texte sombre `#0F172A`) et hiérarchie typographique marquée [8, 9].
3. **Pannes réseau & Hors-ligne** : L'emploi du temps du jour et les coordonnées re