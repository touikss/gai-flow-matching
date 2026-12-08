# Flow matching : chemins linéaires ou chemins courbes ?

Projet 10 du cours *Generative AI* (EPITA ING3).
Groupe : Tom Angles, Artus Cescon, Esteban Brouillard, Théodore Deguest, Aymeric Hiegel.

**Question :** changer les chemins conditionnels entre les mêmes lois initiale et finale rend-il le champ plus facile à apprendre et à intégrer ?

Article : Lipman et al. (2023), [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747), sections 3.1–3.2.

$$x_t = (1-t)\,x_0 + t\,x_1 + c\,\sin(\pi t)\,J(x_1 - x_0), \qquad J(a,b) = (-b, a)$$

On compare les segments (c = 0) et les arcs (c = 0,4), avec le même couplage indépendant entre une gaussienne 2D et une cible bimodale.

## Résultat principal

- La prédiction principale (les arcs rendent l'ODE apprise plus difficile à intégrer) est **réfutée** : erreur d'Euler identique pour les deux familles, qualité comparable aux variations entre graines près.
- Le réseau apprend le champ **marginal**, qui ne reproduit pas les arcs : ils deviennent une rotation globale horaire d'environ 63°. Le chemin courbe change **quel point de départ va dans quel mode**, pas la difficulté.

## Lancer

```bash
uv sync
uv run --with notebook jupyter notebook Projet10_flow_matching_couplage_demarrage.ipynb
```

Puis « Restart & Run All » : environ 15 s sur CPU, données synthétiques générées dans le notebook.

## Contenu

- `Projet10_flow_matching_couplage_demarrage.ipynb` : notebook de l'étude, exécuté (les cellules « (groupe) » sont les ajouts du groupe)
- `resultats_projet_10/mesures.json` : toutes les mesures, paramètres et versions
- `resultats_projet_10/figures/` : figures A à D
- `soutenance/soutenance_projet10.pptx` : transparents de la soutenance (11 slides, notes d’orateur minutées)
