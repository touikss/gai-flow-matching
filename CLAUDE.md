# CLAUDE.md — Projet 10, cours Generative AI (EPITA ING3)

Projet de groupe (5 étudiants) pour la séance 8 : soutenance de **10 min + 5 min de questions**.
Le projet compte pour **30 % de la note finale** (note commune au groupe).
Langue de travail : **français** (notebook, transparents, commentaires).

---

## 1. Sujet : « 10 — Flow matching : chemins linéaires ou chemins courbes ? »

- **Point d'entrée :** chapitres 6 et 7 du cours (`slides-6.pdf`, `slides-7.pdf`, `cours_modeles_generatifs.pdf`) · TP commun de Flow Matching.
- **Article :** Lipman et al. (2023) — *Flow Matching for Generative Modeling* → **`2210.02747v2.pdf`** (arXiv 2210.02747).

### Repères dans l'article (2210.02747v2.pdf)
- Éq. (5) : objectif FM $\mathcal{L}_{FM} = \mathbb{E}_{t,p_t(x)}\|v_t(x) - u_t(x)\|^2$ — intractable car $u_t$ marginal inconnu.
- §3.1, éq. (6)–(8) : chemin marginal $p_t(x) = \int p_t(x|x_1)q(x_1)dx_1$ et champ marginal $u_t(x) = \int u_t(x|x_1)\frac{p_t(x|x_1)q(x_1)}{p_t(x)}dx_1$ (moyenne a posteriori des vitesses conditionnelles). **Théorème 1** : ce champ marginal engendre le chemin marginal (équation de continuité).
- §3.2, éq. (9) : objectif CFM $\mathcal{L}_{CFM} = \mathbb{E}_{t,q(x_1),p_t(x|x_1)}\|v_t(x) - u_t(x|x_1)\|^2$. **Théorème 2** : $\nabla_\theta\mathcal{L}_{FM} = \nabla_\theta\mathcal{L}_{CFM}$ (égaux à une constante près, hypothèse $p_t(x) > 0$).
- §4, éq. (11)–(14) : flot conditionnel $\psi_t(x_0)$, $u_t(\psi_t(x_0)|x_1) = \frac{d}{dt}\psi_t(x_0)$, perte $\mathbb{E}\|v_t(\psi_t(x_0)) - \frac{d}{dt}\psi_t(x_0)\|^2$ — c'est exactement la forme utilisée ici.
- §4, remarque utile pour la prédiction : une infinité de champs engendrent le même chemin de probabilité (ajout de composantes à divergence nulle, p. ex. rotationnelles), ce qui coûte du calcul inutile ; le papier choisit le plus simple. Éq. (20)–(21) : chemin OT (ligne droite) $\mu_t = t x_1$, $\sigma_t = 1-(1-\sigma_{min})t$.
- **Écart avec notre cadre** : le papier conditionne sur $x_1$ seul avec un chemin gaussien ($\sigma_{min} > 0$) ; nous conditionnons sur la paire $z = (x_0, x_1)$ avec un chemin déterministe ($\sigma_{min} = 0$). Ce conditionnement sur la paire est la généralisation de Tong et al. (`2302.00482v4.pdf`, I-CFM) — citer comme source secondaire. Les théorèmes 1–2 s'appliquent en remplaçant $x_1$ par $z$. Le terme $c\sin(\pi t)J(x_1-x_0)$ ne change pas les extrémités mais **change a priori le chemin marginal intermédiaire** $p_t$ (ce n'est pas une simple composante à divergence nulle qui laisserait $p_t$ invariant) — hypothèse à vérifier numériquement (comparer les nuages $x_{t=0.5}$ pour c = 0 et c = 0,4).
- **Lecture ciblée :** sections 3.1–3.2 : vitesses conditionnelles et objectif de régression (CFM).
  La famille de chemins courbes ci-dessous est une **extension pédagogique** du cadre général, **pas un algorithme du papier** — le dire explicitement à l'oral.
- **Question :** Changer les chemins entre les mêmes lois initiale et finale rend-il le champ plus facile à apprendre et à intégrer ?

### Formule à expliquer

$$x_t = (1-t)\,x_0 + t\,x_1 + c\,\sin(\pi t)\,J(x_1 - x_0), \qquad u_t = x_1 - x_0 + c\,\pi\cos(\pi t)\,J(x_1 - x_0)$$

avec $J(a,b) = (-b, a)$ (rotation de +90° en 2D). Les paires $(x_0, x_1)$ sont **indépendantes** ; **c = 0 donne les segments** (FM / rectified flow standard).

Points à savoir expliquer :
- Extrémités préservées : $\sin(0)=\sin(\pi)=0$ ⇒ $x_{t=0}=x_0$, $x_{t=1}=x_1$ pour tout c. Les lois marginales en t=0 et t=1 sont donc identiques entre familles.
- $u_t = \frac{d}{dt}x_t$ (vitesse conditionnelle) ; vérifiable par différences finies.
- Perte CFM : $\mathcal{L}(\theta) = \mathbb{E}_{t, x_0, x_1}\,\|v_\theta(x_t, t) - u_t(x_0, x_1)\|^2$ ; son minimiseur est le champ marginal $v^*(x,t) = \mathbb{E}[u_t \mid x_t = x]$.
- Le réseau reçoit **seulement (x_t, t)** ; la cible $u_t$ est calculée à partir des extrémités pendant l'apprentissage.
- Échantillonnage : intégrer $\dot x = v_\theta(x,t)$ de t=0 à t=1 par Euler (10 et 40 pas) depuis $x_0 \sim \mathcal{N}(0, I)$.
- Dimensions : $x_0, x_1, x_t, u_t \in \mathbb{R}^2$ ; entrée réseau $\in \mathbb{R}^3$ ; sortie $\in \mathbb{R}^2$.
- Message attendu : les trajectoires du **champ marginal** ne reproduisent généralement **pas** chaque chemin conditionnel dessiné (moyennage des vitesses qui se croisent) ; une famille courbe **n'est pas nécessairement meilleure**.

### Expériences minimales

1. Base gaussienne 2D, cible **bimodale 2D**. Comparer **c = 0 et c = 0,4** avec exactement le même couplage indépendant, les mêmes tirages de paires et de temps. Vérifier les extrémités et la dérivée des chemins par différences finies.
2. Apprendre un champ pour chaque famille avec la **même architecture, même initialisation, même nombre de mises à jour**. Entrée réseau = (x_t, t) uniquement.
3. Comparer champs, trajectoires de l'ODE et échantillons finaux à **10 et 40 pas d'Euler** ; relever **occupation des modes, MMD et temps**. Répéter avec une **seconde graine**.

**Résultat à présenter :** relier la géométrie des chemins conditionnels à l'apprentissage et au coût numérique.
**Approfondissement vs TP :** changer *uniquement* le chemin conditionnel (extrémités et couplage identiques), puis **séparer erreur d'apprentissage et effet du solveur** (p. ex. comparer 10 vs 40 pas vs un solveur fin à pas très petit, et/ou évaluer la perte CFM sur des données test).

### Budget maximal (plafonds, pas objectifs)

- CPU uniquement ; 256 points par nuage pour les paires ; réseau **2 couches cachées × 64** ; lots ≤ 128.
- **2 familles × 2 graines = 4 entraînements de 1 500 mises à jour au plus.**
- **1 000 tirages par condition** ; **MMD sur 500 points**.
- Toujours faire d'abord un essai de **100 mises à jour** et relever sa durée. Sur machine lente, réduire et documenter.
- Réutiliser chaque réseau entraîné pour toutes les comparaisons d'échantillonnage. Pas de grande recherche d'hyperparamètres.

---

## 2. Notebook de démarrage

Le notebook à la racine `Projet10_flow_matching_couplage_demarrage.ipynb` est la **bonne version** du sujet (chemins courbes, Lipman), malgré « couplage » dans son nom. Il fournit `limite`, `consigner`, `mlp`, `apprendre` (compteur `NB_ENTRAINEMENTS`, arrêt à 120 s), `melange`, `occupation`, `mmd2`, `nuage`, `chemin_conditionnel(x0, x1, t, courbure)`, `perte_fm`, `euler_fm`.

L'ancienne version dans `Projets — 15 notebooks de démarrage (CPU)-20261021/` (et `2302.00482v4.pdf`, Tong et al.) traite une autre variante du sujet 10 (couplage indépendant vs OT) : ne pas l'utiliser, sauf Tong et al. comme source secondaire pour le conditionnement sur la paire.

---

## 2 bis. Dépôt git

- Remote : `git@github.com:touikss/gai-flow-matching.git`, branche `main`.
- Garder le dépôt propre : pas de PDF de cours, pas de TP, pas du dossier des 15 notebooks (voir `.gitignore`).
- **Commits :** messages **en anglais** ; pas de ligne `Co-Authored-By` ; titres courts contenant uniquement des lettres, des espaces, `:` et `,` (pas de chiffres, tirets, points, accents ni autres symboles).

---

## 3. Cadre commun et règles de calcul

- Réutiliser les bibliothèques et, si pertinent, le code des TP. **Distinguer clairement** code repris, modifications du groupe et sources consultées.
- Données **synthétiques 1D/2D** uniquement. Aucun grand jeu de données, modèle préentraîné ou service payant.
- Graine fixe au départ ; ne répéter que les comparaisons finales. **Séparer données d'apprentissage et de test** dès qu'un réseau est appris (tirages frais de la cible pour MMD).
- Changer **un seul facteur à la fois** ; fixer les mesures à l'avance ; sauvegarder graines, paramètres, nombre effectif de mises à jour et durées.
- Environnement : `uv` (Python ≥ 3.13, torch, numpy, scipy, matplotlib — voir `pyproject.toml`). Exécuter avec `uv run ...`. Original : `pip install -r requirements_projets.txt`.

---

## 4. Livrables

1. **Notebook Python exécutable** : instructions de lancement, graines, paramètres, budgets, durées, résultats sauvegardés (`resultats_projet_10/mesures.json`), courte conclusion. Tout résultat montré dans les slides doit être **traçable** dans le notebook.
2. **Transparents** pour la soutenance : problème, idée du papier, formule centrale, expériences, limites, contributions.
3. Environ **3 figures/tableaux lisibles**, avec légendes et unités.

### Plan conseillé des 10 minutes
- 0–1 min : question étudiée et lien avec l'article.
- 1–4 min : idée centrale, formule/algorithme, hypothèses.
- 4–8 min : protocole et principaux résultats interprétés.
- 8–10 min : limites, conclusion, contributions du groupe.

Contenu attendu : question, modèle et hypothèses, objectif d'apprentissage, échantillonnage, expériences et limites ; conclusions appuyées sur figures/chiffres ; contributions du groupe.

---

## 5. Organisation à 5 et jalons

Rôles (chacun avec une production concrète, rôles pouvant tourner) :
1. Lecture ciblée et explication de la formule.
2. Données et référence de comparaison.
3. Variante ou protocole expérimental.
4. Mesures, vérifications et reproductibilité.
5. Analyse critique, figures et intégration du notebook.

Chacun relit le travail d'un autre membre, contribue au code ou aux vérifications, et doit pouvoir expliquer les résultats communs.

Jalons :
1. **Cadrage** — question, notations, formule expliquée avec hypothèses, données, budget ; **écrire une prédiction avant les essais**.
2. **Référence fonctionnelle** — cas c = 0 qui marche, avec contrôles (dimensions, extrémités, dérivée par différences finies).
3. **Comparaison contrôlée** — un facteur à la fois, mesures fixées d'avance, graines/paramètres/durées sauvegardés.
4. **Synthèse** — ~3 figures/tableaux ; ce qui confirme/contredit la prédiction ; limites ; contributions des 5 membres.

---

## 6. Grille d'évaluation (/20)

| Critère | Pts | Attendus |
|---|---|---|
| Compréhension scientifique et lien avec le cours | 5 | Question précise, idée de l'article ; formule/algorithme, notations, hypothèses, dimensions. Explication simple et juste, pas de longue démonstration. |
| Démarche expérimentale et comparaisons | 4 | Référence fonctionnelle, prédiction annoncée, un facteur à la fois ; mesures justifiées, budgets comparables, variabilité quantifiée ; respect des limites de calcul. |
| Analyse des résultats et esprit critique | 4 | ~3 figures/tableaux lisibles (légendes, unités) ; lien à la question et à la prédiction ; écarts et limites en distinguant **erreur de modèle / approximation numérique / variabilité de simulation**. |
| Reproductibilité et travail collectif | 2 | Notebook exécutable, graines, paramètres, budgets, durées ; contributions des 5 membres et relectures croisées ; résultats traçables. |
| Clarté et respect des 10 min | 2 | Exposé structuré, messages essentiels, slides lisibles, conclure dans les 10 min. |
| Maîtrise lors des questions | 3 | Réponses précises, justifier un choix, interpréter formule/résultat ; distinguer vérifié vs incertain ; reconnaître une limite est valable. |

Barème par critère : 0 % absent · 25 % erreurs majeures · 50 % partiel · 75 % essentiel avec lacunes · 100 % précis et justifié.

**Ce qui est valorisé :** une étude modeste, correcte et bien analysée. Un **résultat négatif** ou une hypothèse non confirmée peut obtenir tous les points si la démarche est rigoureuse. Puissance de calcul, complexité du réseau ou nouveauté **ne rapportent pas de points**.

---

## 7. Consignes pour Claude

- Privilégier la simplicité et la correction plutôt que la sophistication ; rester **strictement sous les plafonds** de budget (vérifiés dans le code via `limite`/`NB_ENTRAINEMENTS`).
- Toute expérience : graine explicite, durée mesurée, résultat enregistré via `consigner(...)`.
- Figures : titres, légendes, axes avec unités, lisibles en slide.
- Toujours distinguer dans les analyses : erreur d'apprentissage (modèle), erreur du solveur (nombre de pas d'Euler), variabilité (graines / tirages).
- Ne pas présenter les chemins courbes comme une méthode de Lipman et al. : c'est une extension pédagogique.
- Hors programme d'examen mais utile au contexte : examen sur chapitres 1–7 (incluant les deux chapitres Flow Matching).
