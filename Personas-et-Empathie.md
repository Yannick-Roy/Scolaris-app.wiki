# Personas & Cartes d'Empathie — Scolaris

Ce document rassemble la recherche utilisateur, les personas fictifs représentatifs et les cartes d'empathie établis lors de la phase d'**Empathie** et de **Définition** du projet Scolaris (framework Design Thinking).


## Objectifs de la recherche utilisateur

La recherche vise à comprendre le contexte physique, émotionnel et logistique des familles confrontées à la routine scolaire du matin (*Morning Rush*) et aux imprévus de transport :
* **Découvrir les points de friction** liés à la gestion du transport scolaire et aux horaires de cours cycliques (Jours 1 à 5).
* **Identifier les besoins d'accessibilité** (handicaps permanents, temporaires ou situationnels comme le stress, préparation des affaires ou l'usage à une main en mobilité).
* **Valider les contraintes de confidentialité** (Loi 25 / PIPEDA) et la protection des mineurs.



## Persona 1 : Antony (Le Parent Organisé)

![Type de profil](https://img.shields.io/badge/Profil-Parent_Actif-blue) ![Appareil](https://img.shields.io/badge/Appareil-iOS_/_Android-green)

* **Âge** : 42 ans
* **Occupation** : Professionnel en gestion
* **Famille** : Père de deux enfants (11 et 14 ans)
* **Contexte** : Gère les horaires de la maison, les transports, les absences scolaires et les rendez-vous médicaux.

### Carte d'Empathie : Yannick

| Cadran | Observations & Verbatims |
| :--- | :--- |
| **Dit** | *« Je veux savoir dasn combien de temps le bus arrive pour dire au enfants qu'il est temps d'y aller. »*<br>*« Retrouver l'email du secrétariat et rédiger un message d'Absence le matin prend beaucoup trop de temps en plus de tout ce que j'ai d'autre à préparer, c'est fastidieux. »* |
| **Pense** | *Espère que l'école est prévenue à temps pour éviter un appel d'assiduité.<br>S'inquiète de la sécurité des données personnelles de ses enfants sur Internet.* |
| **Fait** | *Consulte l'application de transport au réveil.<br>Configure l'application une fois en début d'année avec les coordonnées des profs et du secrétariat.* |
| **Ressent** | *Stressé par la course contre la montre du matin.<br>Rassuré lorsqu'il a une confirmation claire de l'heure du bus.* |

### 📖 User Story
> **En tant que** parent occupé, **je veux** recevoir les alerte de bus et préparer les avis d'absence en 1 clic **afin de** sécuriser le trajet de mon enfant et gagner du temps le matin.

### 🎯 Problem Statement (5 Ws)
* **Qui** : Antony, parent de deux enfants, un en élémenaire et un au secondaire.
* **Quoi** : A besoin d'un outil rapide et fiable pour suivre le bus et contacter l'école.
* **Où** : À la maison ou en déplacement le matin entre 6 h 30 et 8 h 30.
* **Pourquoi** : Éviter les retards, le stress du matin et les erreurs dans les coordonnées de l'école.
* **Énoncé** : *Antony est un parent actif qui a besoin d'un système centralisé et rapide pour gérer les transports et l'emploi du temps et les absences de ses enfants, car le manque de temps le matin rend toute manipulation complexe stressante.*

---

## Persona 2 : Henri (L'Élève Autonome)

![Type de profil](https://img.shields.io/badge/Profil-%C3%89l%C3%A8ve_Secondaire-orange) ![Rôle](https://img.shields.io/badge/Mode-Lecture_Seule-lightgrey)

* **Âge** : 13 ans
* **Statut** : Élève en 8e année
* **Contexte** : Utilise le réseau de bus de la ville pour se rendre à l'école et doit suivre un emploi du temps sur un cycle de 5 jours.

### Carte d'Empathie : Alexis

| Cadran | Observations & Verbatims |
| :--- | :--- |
| **Dit** | *« C'est quel jour de cycle aujourd'hui ? J'ai éducation physique ou sciences ? »*<br>*« Mon bus arrive dans combien de minutes à l'arrêt ? »* |
| **Pense** | *Ne veut pas manquer son bus ni se tromper de local de cours.<br>Veut une interface simple sans menus compliqués.* |
| **Fait** | *Regarde son téléphone rapidement avant d'ouvrir la porte de la maison.<br>Scanne le QR Code généré par son parent pour configurer son app sans rien saisir.* |
| **Ressent** | *Légèrement anxieux à l'idée de rater le bus le matin.<br>Incertain face aux changements de cycle après une journée pédagogique.* |

### 📖 User Story
> **En tant qu'** élève au secondaire, **je veux** consulter mon prochain bus et mon horaire du jour d'un seul coup d'œil **afin de** préparer mon sac et me rendre en classe sans stress.

### 🎯 Problem Statement (5 Ws)
* **Qui** : Henri, élève de 13 ans.
* **Quoi** : A besoin de connaître instantanément son prochain bus et son premier cours.
* **Où** : Dans sa chambre ou au coin de la rue à l'arrêt de bus.
* **Pourquoi** : Les téléphones sont souvent restreints en classe et les horaires sur cycle sont durs à mémoriser.
* **Énoncé** : *Alexis est un élève du secondaire qui a besoin d'un affichage clair et immédiat de sa journée de cours et de son bus, car il doit rester autonome sans passer du temps à configurer une application complexe ou sortir une feuille de son sac pour consulter son horaire.*



## ♿ Prise en compte de l'Accessibilité & Handicaps Situationnels

Conformément aux principes de conception universelle (W3C / Inclusive Design) :
1. **Handicap situationnel (Le rush du matin)** : Utilisation d'une seule main possible, boutons de grande taille (*pills*), lisibilité forte sous la lumière du soleil à l'arrêt de bus.
2. **Accessibilité visuelle** : Typographies contrastées, grands chiffres pour le décompte des minutes (`48 px`), masquage du chiffre au profit du texte clair `À l'arrêt` lorsque le bus est présent.
3. **Contrôle Parental & Sécurité** : Verrouillage en mode lecture seule sur le téléphone de l'élève (protection des moins de 16 ans contre l'envoi de courriels accidentels).
