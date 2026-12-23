# Canasta • Hand and Foot — Feuille de pointage

**Version** : `V1.02` (`Build 20261223.01`)  
**Date** : `23/12/2026`  
**Auteurs** : Gilles Therreault & Johanne Boudreault  
**Studio** : JG Interactive Gaming — Rimouski, Québec

Application web autonome (hors ligne) de feuille de pointage, gestion de tournois, classements et rapports partageables pour **Canasta — Hand and Foot**.

---

## Fonctionnalités principales

- **Écran d’accueil (Splash Screen) & En-tête**
  - Page de lancement plein écran présentant le logo **JG Interactive Gaming** avec bouton **Continuer** (clic sur le logo ou le bouton).
  - En-tête principal avec le logo **Canasta Hand and Foot**, les métadonnées de version/date et les crédits.
- **Feuille de pointage interactive (`Partie`)**
  - **5 manches complètes** (`Manche 1` à `Manche 5`) avec verrouillage individuel par manche et sous-totaux cumulatifs intermédiaires.
  - **Objectif 10 000 pts** avec calcul automatique des seuils de descente (`50`, `90`, `120`, `150`, `190 pts`).
  - Sélecteurs **Canasta Pure (`×500`)** et **Impure (`×300`)** jusqu’à **15 canastas** par manche.
  - Mode **Classique** (`1 500 Pure + 900 Impure + 100 Sortie = 2 500 pts`, exclusif à une équipe par manche) et case **Sortie (+100)**.
  - **Bonus individuel par joueur** (`+100 pts / joueur`, jusqu’à 3 joueurs par équipe).
  - Saisie directe des **Cartes (`+/-`)** avec calculateur intégré (`3's`, `Jokers`, `2's`, `As`, `Valeur 10`, `Valeur 5`).
  - Champ **Ville / Lieu** vierge par défaut avec bouton `📍` ouvrant un sélecteur de géolocalisation GPS (OpenStreetMap Nominatim) et de lieux récents.
  - Protection anti-doublon : le bouton **Enregistrer la Partie** est automatiquement désactivé lorsqu’une partie existante a été rechargée via **Charger**.
- **Gestion (`Gestion`)**
  - Ajout, édition et suppression de **Tournois**, **Équipes** (jusqu’à 3 joueurs) et **Joueurs** (tri alphabétique français et prévention des doublons).
- **Tournois, Classements & Rapports (`Tournoi`)**
  - Filtre par tournoi ou vue globale (`Tous les tournois`).
  - **Classement des équipes** (`P`, `V`, `D`, `%V`, `Cumul`, `Moy.`) et **Statistiques détaillées des joueurs** par combinaison joueur/équipe (`Bonus`, `Pure`, `Impure`, `Cartes`, `Sortie`, `Total`).
  - **Historique des parties** avec cartes de manches (compatible 4 et 5 manches), rechargement (`Charger`) et suppression.
  - **Export PNG haute résolution (2× Retina)** et **Export TXT / Facebook** pour chaque partie ainsi que pour le rapport complet des classements et statistiques.
- **Outils d’administration (`Admin`)**
  - **Feuille vierge imprimable & PDF 1 page (US Letter)** couvrant les 5 manches + barème de référence et zone de notes/signatures.
  - Exportation/importation **JSON**, exportation **HTML autonome (`index.html`)** avec état embarqué, jeu de démonstration et outils de réinitialisation.

---

## Architecture & fichiers du projet

```text
/
├── index.html                        # Application autonome complète (HTML, CSS, JS, Canvas PNG, PDF)
├── metadata.json                     # Métadonnées AI Studio et permissions (geolocation)
├── README.md                         # Documentation principale du projet
├── CHANGELOG.md                      # Journal des versions et modifications
├── STATS_INTEGRATION_SUMMARY.md      # Spécification complète des données, formules et exports
└── public/assets/aistudio/
    ├── 95441706-B788-43AC-B7D7-7BB880AD11EB_e6114af4.png                 # Logo JG Interactive Gaming (Splash)
    └── att.7Jf96e9LU_kw27GQAXZoGKRoLWmBxDM0n5hZ95-Vy84_ec97fde9.jpeg     # Logo Canasta Hand and Foot (En-tête)
```

---

## Persistance & compatibilité

- **Stockage local** : `localStorage` sous la clé `canasta_hand_and_foot_v1_00` (avec repli sur `#embeddedStatePayload` pour les exports HTML autonomes).
- **Rétrocompatibilité** : Les anciennes sauvegardes et parties à **4 manches** sont chargées et affichées sans perte de données ; lors du chargement dans l’éditeur actif, la 5e manche est ajoutée automatiquement à zéro.

---

## Documentation complémentaire

- Consultez `CHANGELOG.md` pour l’historique détaillé des changements.
- Consultez `STATS_INTEGRATION_SUMMARY.md` pour le schéma complet des données, les formules de statistiques, les formats d’export et la palette de couleurs.
