# Ontology-Based Symptom Diagnosis Chatbot (Children's Health)

A rule-based, explainable diagnosis assistant that matches a set of reported symptoms against a disease ontology and suggests the most likely condition(s) and treatments, with an interactive Gradio interface.

## Overview

Rather than a black-box ML classifier, this project builds an **ontology** (using `owlready2`, based on the Disease Ontology / DOID) where diseases are linked to their symptoms and treatments via explicit object properties (`hasSymptom`, `hasTreatment`). Diagnosis is done by symptom-overlap scoring against the ontology, making every suggestion traceable back to the exact matched symptoms — important for a health-adjacent tool aimed at non-experts.

## What's Inside

- **Ontology construction**: loads a base disease ontology and extends it with `hasSymptom` / `hasTreatment` relations for each disease
- **Diagnosis logic**: given a set of reported symptoms, scores each disease in the ontology by symptom overlap and returns the best match(es) with the matched symptoms shown for transparency
- **Arabic text normalization**: handles common Arabic spelling variants (e.g. ة/ه, ى/ي) so symptom input is more robust
- **Interactive UI**: a Gradio app for entering symptoms and viewing suggested diagnoses in real time

## Tech Stack

owlready2 (ontology reasoning), Gradio (UI)

## Project Structure

```
├── notebooks/
│   └── ontology_symptom_diagnosis_chatbot.ipynb
├── requirements.txt
└── README.md
```

## Getting Started

```bash
pip install -r requirements.txt
```

The notebook expects a disease ontology file (`.owl`) — see the first cells for the expected path. Point it at your own ontology file, or a DOID export, then run the notebook to launch the Gradio interface.

## Disclaimer

This is an educational prototype for symptom-matching, **not** a medical diagnostic tool. It does not replace professional medical advice.

## Author

Nourhan — AI undergraduate, New Mansoura University.
