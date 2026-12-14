# Gestionnaire-d-l-ves-
Application web moderne pour enregistrer les élèves du primaire en RDC, calculer automatiquement les points, mentions et palmarès de proclamation, et imprimer les bulletins.
# Proclamation RDC — Gestion Scolaire & Proclamation Automatique (Primaire)

Application web moderne, légère et accessible conçue pour aider les écoles primaires de la République Démocratique du Congo (RDC) à enregistrer leurs élèves, saisir leurs cotes et calculer automatiquement les résultats de proclamation, le classement par ordre de mérite et les bulletins.

---

## Aperçu & Objectifs

La saisie manuelle des points et la préparation des résultats de proclamation (périodes, examens, pondérations, pourcentages, mentions et palmarès) demandent du temps et restent exposées aux erreurs de calcul. **Proclamation RDC** simplifie ce flux de travail dans une interface épurée, lisible et reposante pour les yeux, utilisable aussi bien sur ordinateur que sur smartphone.

### Palette & Ergonomie
* **Couleurs apaisantes :** Bleu ardoise profond (`#1E293B`), vert sauge (`#2D6A4F` / `#3A7D5C`) et fond gris perle (`#F8FAFC`) avec cartes blanches pour réduire la fatigue visuelle lors des longues sessions d'encodage.
* **Mise en forme moderne :** Navigation claire, tableaux structurés, badges de mentions lisibles et vue d'impression dédiée aux documents scolaires.

---

## Fonctionnalités principales

* **Gestion des élèves par classe :** Enregistrement, modification et organisation des élèves sur les **6 années d'études primaires** (1ère à 6ème Année Primaire).
* **Saisie structurée des cotes :** Encodage par branche scolaire sur les **4 périodes** et les **2 examens** avec calcul automatique des totaux et moyennes/pourcentages.
* **Proclamation automatique (système primaire RDC) :**
  * Calcul automatique des points obtenus sur le maximum prévu.
  * Attribution automatique des mentions (*Grande Distinction*, *Distinction*, *Satisfaction*, *Ajourné* selon les seuils configurés dans l'application).
  * Génération du **palmarès** par ordre de mérite avec prise en compte des ex-aequo.
* **Bulletins & Palmarès imprimables :** Mise en page adaptée à l'impression directe depuis le navigateur (PDF ou papier).
* **Sauvegarde locale & Exportation :** Persistance automatique dans le navigateur (`localStorage`) accompagnée d'options d'export/import (JSON / CSV) pour archiver ou transférer les données.
* **Déploiement sans complication :** Fonctionne en version fichier unique (`index.html`) ou projet React (`src/App.jsx`), prêt pour **Vercel**, **Netlify** et **GitHub**.

---

## Structure du dépôt

```text
proclamation-rdc/
├── index.html          # Version autonome tout-en-un (déploiement rapide)
├── src/
│   └── App.jsx         # Composant principal (version projet React)
└── README.md           # Documentation du projet
