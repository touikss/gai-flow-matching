# Flow matching : chemins linéaires ou chemins courbes ?

Projet 10 du cours *Generative AI* (EPITA ING3), groupe de 5.

**Question :** changer les chemins conditionnels entre les mêmes lois initiale et finale rend-il le champ plus facile à apprendre et à intégrer ?

Article : Lipman et al. (2023), [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747), sections 3.1–3.2.

## Lancer

```bash
uv sync
uv run --with notebook jupyter notebook Projet10_flow_matching_couplage_demarrage.ipynb
```

Tout tourne sur CPU, données synthétiques 2D générées dans le notebook.

## Contenu

- `Projet10_flow_matching_couplage_demarrage.ipynb` : notebook de l'étude
