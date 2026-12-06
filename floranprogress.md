# Progression de l'état de l'art — Floran

Ce tableau recense les documents du corpus analysé dans `Floran/analyse/` ainsi que G-SITM (graphe cible).
La colonne **Présenté** indique si le document a déjà été présenté dans l'état de l'art du rapport (`Rapport-PRED/rapport.tex`).

- ☑ : déjà présenté dans l'état de l'art
- ☐ : reste à présenter

| # | Document | Auteurs | Présenté | Section du rapport |
|---|----------|---------|:--------:|--------------------|
| 01 | Analyse de trajectoires sémantiques dans un musée | Berrada | ☑ | Trajectoires sémantiques et modèle G-SITM › Analyse de trajectoires dans un musée |
| 02 | A Survey of Semantic Trajectory Models | Siouane et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › Modèles de trajectoires sémantiques |
| 03 | Dynamic Museum Knowledge Graphs | — | ☐ | — |
| 04 | CausalPOI | Zhang et Cai | ☑ | Trajectoires sémantiques et modèle G-SITM › CausalPOI |
| 05 | GDPW (Global Graph Disentanglement) | Li et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › GDPW |
| 06 | LSCNP (Language-Guided Spatio-Temporal Context) | Liu et Fu | ☑ | Trajectoires sémantiques et modèle G-SITM › LSCNP |
| 07 | MRHL (Multi-Relational Hypergraph) | Zhao et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › MRHL |
| 08 | MSAHG (Scenario-Aware Hypergraph) | Lin et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › MSAHG |
| 09 | PLSPR-RG (POI services package) | Shang et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › PLSPR-RG |
| 10 | LLM-MGCL (LLM-Augmented Multi-Graph) | — | ☐ | — |
| 11 | GraphCL (niveau nœud) | Hafidi et al. | ☑ | Apprentissage contrastif sur graphes › GraphCL (Hafidi et al., 2020) |
| 12 | GraphCL (augmentations, niveau graphe) | You et al. | ☐ | — |
| 13 | STKG-PLM (Next-POI Recommendation) | Chen et al. | ☑ | Apprentissage contrastif sur graphes › STKG-CL dans STKG-PLM |
| 14 | G-SITM (graphe cible) | Siouane et al. | ☑ | Trajectoires sémantiques et modèle G-SITM › G-SITM |

## Bilan

- **Présentés : 11 / 14** (Survey, GraphCL/Hafidi, STKG-PLM, PLSPR-RG, Analyse de trajectoires, GDPW, MRHL, MSAHG, LSCNP, CausalPOI, G-SITM).
- **Restent à présenter : 3 / 14** (fiches 03, 10, 12).

## Regroupements par méthode d'apprentissage contrastif

### Groupe 1 — Augmentation aléatoire d'un graphe (vues par perturbation / échantillonnage)
Les deux vues viennent du même graphe, perturbé aléatoirement (arêtes/nœuds, dropout d'attributs, échantillonnage de voisins), puis alignées par InfoNCE/NT-Xent.
- ☑ **GraphCL (Hafidi)** — niveau nœud : sous-graphe L-hop, edge dropout + dropout de features ; NT-Xent.
- ☐ **GraphCL (You)** — niveau graphe entier : node dropping, edge perturbation, attribute masking, sous-graphe par marche aléatoire ; NT-Xent.
- ☑ **STKG-PLM** — deux sous-STKG par trajectoire via échantillonnage aléatoire de voisins (z couches, m voisins) ; KGAT + InfoNCE.
- ☑ **PLSPR-RG** — EBGNN-CL : edge dropout + injection de bruit sur graphe biparti signé, + négatifs géo-aware durs.
- ☑ **Analyse de trajectoires (musée)** — deux passages stochastiques (edge dropout 0,1 + dropout 0,2) ; InfoNCE à deux niveaux (séquence et œuvre).

### Groupe 2 — Contraste multi-vues de graphes distincts (fusion / désenchevêtrement)
Pas de perturbation aléatoire : chaque « vue » est un graphe ou une dimension différente, que le contraste aligne ou désenchevêtre.
- ☑ **GDPW** — graphe catégorie vs graphe catégorie-temps ; contraste type BPR pour désenchevêtrer.
- ☑ **MRHL** — trois hypergraphes (fréquence, décroissance temporelle, proximité géo) ; InfoNCE sur les paires de vues.
- ☑ **MSAHG** — huit sous-hypergraphes issus de quatre vues de scénarios ; InfoNCE entre vues.
- ☐ **LLM-MGCL** — trois graphes (collaboratif, sémantique LLM, géographique) ; InfoNCE bidirectionnelle.
- ☑ **LSCNP** — vues géographique + trajectoire + contexte textuel BERT ; contraste BPR (alignement cross-modal texte/graphe).

### Groupe 3 — Contraste sémantique au niveau des catégories (sans vues de graphe)
- ☑ **CausalPOI** — pré-entraînement contrastif d'embeddings de catégories de POI (descriptions BERT) ; InfoNCE avec positifs « compétitifs » et négatifs « complémentaires » pour pondérer les arêtes fonctionnelles.

### Groupe 4 — Sans apprentissage contrastif (modèles de représentation / de données)
- ☑ **A Survey of Semantic Trajectory Models** — revue comparative, pas de modèle entraîné.
- ☐ **Dynamic Museum Knowledge Graphs** — représentation des connaissances, pas d'entraînement.
- ☑ **G-SITM** — modèle de données de graphe (graphe cible), sans apprentissage de représentations.
