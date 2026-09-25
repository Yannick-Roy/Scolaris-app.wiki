# Scolaris — Application Mobile d'Organisation Scolaire Familiale

Ce dépôt documente l'ensemble de la démarche de conception **UX (Design Thinking)**, l'architecture technique *Privacy-First* et les spécifications produit.



## En bref

* **Problème résolu** : Le stress et l'incertitude des familles lors du *Morning Rush* (suivi des bus en temps réel, gestion des cycles de cours J1–J9 et signalement d'absence).
* **Positionnement** : Application mobile **100 % Privacy-First** (stockage local sur le téléphone, zéro compte utilisateur, synchronisation Parent ➔ Élève par QR Code).
* **Stack visée** : React Native / Expo / TypeScript / SQLite / RevenueCat.



## Navigation Rapide dans la Documentation

### 01. UX & Recherche Utilisateur
* Personas & Cartes d'Empathie](Personas-et-Empathie) : Analyse des profils de Yannick (Parent) et Alexis (Élève).
* User Journeys](User-Journeys) : Cartographie du *Morning Rush*, du signalement d'absence et de la synchronisation par QR Code.

### 🛠️ 02. Architecture & Technique
* [ech Stack & Choix Techniques](Tech-Stack) : Raisons du choix de React Native et de SQLite local.
* [Modèle de Données](Modele-Donnees) : Structures des objets JSON/SQLite (Cours, Bus, Profs).
* [Sécurité & Conformité Loi 25](Securite-et-Loi25) : Garanties de confidentialité et protection des mineurs.

### 03. Spécifications & Produit
* [Liste des Fonctionnalités](Fonctionnalites) : Décompte GTFS-RT, fiches matières, envoi d'absence 1-clic.
* [Synchronisation Parent/Enfant](Controle-Parental-QR) : Protocole de transfert par QR Code et mode lecture seule.

---

## 📊 Statut du Projet

| Phase | Statut | Livrables |
| :--- | :---: | :--- |
| **1. Recherche UX & Empathie** | ✅ Terminé | Personas, Cartes d'empathie, User Stories |
| **2. Spécifications & Architecture** | ⏳ En cours | Cahier des charges, Schémas de données |
| **3. Prototypage React Native** | 📅 À venir | Application mobile iOS / Android |
| **4. Lancement Bêta (Année 1)** | 📅 À venir | Publication Stores & Tests utilisateurs |

---
