# Générateur de PowerPoint Paroissial

Application Streamlit pour générer des présentations PowerPoint pour la messe, en combinant les textes liturgiques de l'API AELF et une bibliothèque locale de chants.

## Installation

```bash
pip install -r requirements.txt
```

## Lancement

```bash
streamlit run app.py
```

Depuis la racine du projet `powerpoint-paroissial/`.

## Fonctionnalités

- **Générer une messe** : Sélection de la date, récupération des lectures via l'API AELF, ajout de chants, prévisualisation et génération du PPTX
- **Bibliothèque de chants** : CRUD (créer, rechercher, modifier, supprimer) pour les chants paroissiaux

## Design

- Fond bleu nuit (#0a1628)
- Texte blanc, police Calibri 28
- Découpage intelligent (pas de coupure de mot, priorité à la ponctuation)
