# Changelog — Canasta • Hand and Foot

Toutes les évolutions notables de la feuille de pointage sont documentées ici.

---

## [V1.02 — Build 20261223.01] — 2026-12-23

### Ajouté
- **5e manche (`Manche 5`)** ajoutée à la feuille de pointage active, à l’historique des parties, aux rapports PNG/TXT et à la feuille vierge imprimable / PDF 1 page (grille 2×3 avec barème et notes).
- **Écran d’accueil (Splash Screen)** au lancement mettant en valeur le logo **JG Interactive Gaming** avec bouton **Continuer** (et clic sur le logo).
- **Nouvel en-tête principal** intégrant le logo **Canasta Hand and Foot**, la mise en page centrée verticalement (`Feuille de pointage`, `V1.02`, `Date: 23/12/2026`, `Créé avec Google AI Studio`, `Par : Gilles Therreault / Johanne Boudreault`) et la signature centrée sur une seule ligne (`Une création de JG Interactive Gaming — Rimouski, Québec`).
- **Rapports PNG (Canvas 2× Retina) & TXT / Facebook** pour les résultats de parties individuelles ainsi que les classements d’équipes et statistiques individuelles de joueurs.
- **Sélecteur de lieu (`📍`)** dans le champ `Ville / Lieu` (vierge par défaut) avec détection GPS (OpenStreetMap Nominatim) et liste des lieux récents.
- **Protection contre les doublons** : désactivation automatique du bouton `Enregistrer la Partie` lorsqu’une partie enregistrée est rechargée via `Charger`.
- **Documentation complète** : `README.md`, `CHANGELOG.md` et `STATS_INTEGRATION_SUMMARY.md`.

### Modifié
- Augmentation du menu déroulant de quantité des canastas **Pure (`×500`)** et **Impure (`×300`)** de `0–6` à **`0–15`** par manche.
- Hauteur dynamique du générateur **PNG de résultat de partie** afin d’afficher proprement les parties à 4 ou 5 manches sans coupure.
- Normalisation rétrocompatible (`sanitizeAndDedupeEntities`) permettant de charger les anciennes parties à 4 manches sans perte de données.

---

## [V1.01] — Version initiale importée

- Feuille de pointage à 4 manches (objectif 10 000 pts), seuils de descente dynamiques, calculateur de cartes, mode Classique, bonus par joueur, gestion des tournois/équipes/joueurs, classements, historique, feuille vierge imprimable/PDF et sauvegarde locale/JSON/HTML.
