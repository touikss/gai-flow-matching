# Plan — Projet 10 : Flow matching, chemins linéaires ou courbes ?

Principe : chaque étape a un **livrable**, des **vérifications** et un **critère de validation** avant de passer à la suite. Durées indicatives (≈ 5 h 30 au total).

Sous chaque étape, la section **Journal** est à remplir au fur et à mesure.
Statuts possibles : ⬜ à faire · 🔄 en cours · ✅ réussite · ⚠️ réussite partielle · ❌ échec.

---

## Étape 0 — Cadrage (≈ 30 min)

**But :** tout fixer avant de calculer.

- Écrire la question, les notations, les dimensions (x ∈ ℝ², entrée réseau ∈ ℝ³) et les hypothèses (paires indépendantes, chemin sans bruit, c ∈ {0 ; 0,4}).
- **Écrire la prédiction**, datée et non modifiable ensuite. Ex. : « c = 0,4 donne une erreur plus forte à 10 pas d'Euler, et un écart 10 → 40 pas plus grand qu'avec c = 0. »
- **Fixer les mesures à l'avance :** occupation des modes, MMD (500 points), temps d'entraînement et d'échantillonnage, erreur due au solveur.

**Livrable :** cellule « Cadrage » dans le notebook.
**Validé si :** les 5 membres ont relu et sont d'accord.

### Journal — Étape 0
- **Statut :** 🔄 rédigé, en attente de relecture par les 5 membres
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule « 1 bis. Cadrage du groupe » (id `groupe-cadrage`) ajoutée au notebook : question opérationnelle, tableau des notations et dimensions, lien avec l'article (éq. 5, 8, 9, 14 ; Théorèmes 1–2), hypothèses, réglages fixés, mesures fixées à l'avance, prédiction, budget.
- **Prédiction retenue (texte exact, date) :** 08/12/2026.
  - P1 : perte CFM finale plus élevée pour c = 0,4 (peu informatif).
  - P2 : à 40 pas, occupation et MMD² comparables entre c = 0 et 0,4 (écart < écart entre graines).
  - P3 (principale) : à 10 pas, erreur du solveur plus grande pour c = 0,4 ; écart 10 → 40 pas plus marqué.
  - P4 : les trajectoires apprises ne suivent pas les arcs ; rotation globale pour c = 0,4 ; même pour c = 0, pas des segments.
  - Conclusion attendue : les chemins courbes ne facilitent ni l'apprentissage ni l'intégration.
- **Observations :** calcul à la main : J∆ ⟂ ∆, donc ‖u_t‖² = ‖∆‖²(1 + (cπ cos πt)²) ; pour c = 0,4, vitesse jusqu'à 1,6 × en t = 0 et t = 1, énergie cinétique moyenne × (1 + c²π²/2) ≈ 1,8.
- **Conclusions :** la perte CFM n'est pas comparable entre familles (minimum = 𝔼‖u_t − v*(x_t, t)‖², dépend de c) → comparer sur les échantillons.
- **Problèmes rencontrés / écarts au plan :** le compteur `NB_ENTRAINEMENTS` du notebook inclut l'essai de 100 mises à jour, qui consomme donc 1 des 4 entraînements → à trancher à l'étape 1.
- **Prochaines actions :** relecture du cadrage par le groupe ; passer à l'étape 1.

---

## Étape 1 — Outils et reproductibilité (≈ 30 min)

- Reprendre les fonctions du notebook de démarrage : `mlp`, `apprendre`, `melange`, `occupation`, `mmd2`, `consigner`, `limite`.
- **Tests des outils :**
  - `mmd2(x, x) ≈ 0` ;
  - l'occupation des modes somme à 1 ;
  - MMD(gaussienne, cible) > MMD(cible, cible').
- **Seuil de bruit de la MMD :** MMD entre deux tirages indépendants de la cible, sur 10 répétitions. En dessous, un écart n'est pas significatif.
- **À vérifier dans le code :** le compteur `NB_ENTRAINEMENTS` compte-t-il l'essai de 100 mises à jour ? L'essai fait-il partie des 4 entraînements autorisés ?

**Livrable :** fonctions testées + valeur du seuil de bruit MMD.
**Validé si :** tous les tests passent ; seuil de bruit mesuré (moyenne ± écart-type).

### Journal — Étape 1
- **Statut :** ✅ réussite
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule `groupe-etape1-tests` ajoutée après la vérification des chemins (graine dédiée `SEED + 100`) ; `MAX_ENTRAINEMENTS = 1 + 4` avec commentaire ; notebook exécuté de bout en bout sans erreur (≈ 2,5 s hors figures).
- **Résultats des tests :** `mmd2(x, x) < 1e-12` ✔ ; occupation de la cible somme à 1 et proche de 0,5 / 0,5 ✔ ; MMD²(base, cible) > 5 × max MMD²(cible, cible') ✔.
- **Seuil de bruit MMD (moyenne ± écart-type) :** MMD² cible vs cible = 0,00271 ± 0,00157 (10 répétitions, 500 points) ; MMD² base vs cible = 0,188 ± 0,009. **Seuil retenu : 0,0058** (moyenne + 2 écarts-types).
- **Comptage des entraînements (réponse) :** décision du groupe : l'essai de 100 MAJ est compté à part ; plafond du compteur = 1 essai + 4 entraînements finaux. Écrit dans le code.
- **Observations :** l'essai de 100 MAJ (c = 0) prend **0,27 s** sur CPU (2 threads) → 1 500 MAJ ≈ 4 s : le budget de calcul n'est pas une contrainte. MMD² après 100 MAJ = 0,086 (non convergé, attendu ; 15 × le seuil).
- **Conclusions :** les mesures sont fiables pour distinguer des écarts de MMD² supérieurs à ≈ 0,006 ; en dessous, on parlera d'écart non significatif.
- **Problèmes rencontrés / écarts au plan :** aucun. Le seuil n'est mesuré qu'avec 10 répétitions : précision limitée.
- **Prochaines actions :** étape 2 (chemins : tirages communs, différences finies en fonction de h, nuages à t = 0,5).

---

## Étape 2 — Chemins conditionnels et vérifications (≈ 30 min)

- Fonction `chemin(x0, x1, t, c)` → `(x_t, u_t)`.
- **Assertions :**
  - extrémités : x_t = x₀ en t = 0 et x_t = x₁ en t = 1 (à 10⁻⁶ près) ;
  - u_t = dérivée de x_t : comparaison à (x_{t+h} − x_{t−h}) / 2h, écart décroissant en h² ;
  - c = 0 redonne exactement l'interpolation linéaire ;
  - dimensions correctes.
- **Tirages communs :** générer une fois par graine les indices des paires et les temps t, et les réutiliser pour les deux valeurs de c.
- **Hypothèse sur les temps intermédiaires :** comparer les nuages x_{t=0,5} pour c = 0 et c = 0,4 (figure + MMD).
- **Figure A (préparation) :** quelques chemins conditionnels dessinés pour chaque c.

**Livrable :** fonction `chemin` testée, tirages communs sauvegardés, première figure.
**Validé si :** toutes les assertions passent.

### Journal — Étape 2
- **Statut :** ✅ réussite
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule `groupe-etape2-chemins` : contrôles de dimensions, c = 0 = interpolation linéaire exacte, extrémités sur 256 paires, différences centrées pour 7 valeurs de h ; fonctions `tirages_communs(graine, mises_a_jour)` et `perte_commune(c, tirages)` (mêmes (x₀, x₁, t) pour les deux familles, testées reproductibles) ; comparaison des nuages à t = 0,5 (500 paires communes) ; figure 2 panneaux.
- **Erreur max. aux extrémités :** < 1e-12 pour c = 0 et c = 0,4.
- **Erreur différences finies (selon h) :** c = 0,4 : pente log-log = **2,00** (de 5e-2 à h = 0,1 jusqu'à 6e-8 à h = 1e-4) ✔ ; c = 0 : ≤ 2e-12 (chemin affine en t, seul l'arrondi compte, qui croît quand h diminue).
- **MMD entre x_{0,5}(c=0) et x_{0,5}(c=0,4) — hypothèse confirmée ? :** **oui**. MMD² = 0,0226 contre un bruit de 0,0032 ± 0,0016 (≈ 7 ×). Covariance empirique de x₀,₅ : c = 0 → [[0,60, −0,01], [−0,01, 0,34]] ; c = 0,4 → [[0,81, 0,21], [0,21, 0,64]].
- **Observations :** le nuage intermédiaire est plus étalé et **incliné** pour c = 0,4. Calcul exact : x₀,₅ = (½I − cJ)x₀ + (½I + cJ)x₁ ; le terme croisé vaut c(σ²_{x,1} − σ²_{y,1}) = 0,4 × (1,06 − 0,06) ≈ **0,20**, conforme à l'empirique (0,21). Les variances empiriques sont un peu au-dessus de la théorie (0,52 → 0,60 pour c = 0) car les nuages de 256 points fixés ne sont qu'un échantillon.
- **Conclusions :** les deux familles ont les mêmes lois aux extrémités mais **pas le même chemin marginal p_t** : le réseau apprend donc deux champs marginaux réellement différents, pas le même champ à une composante invariante près.
- **Problèmes rencontrés / écarts au plan :** choix documenté : les nuages de 256 points sont identiques pour les deux graines (la graine change l'initialisation et les tirages, pas les données) → la variabilité « données » n'est pas mesurée, à citer dans les limites.
- **Prochaines actions :** étape 3, référence c = 0 avec `perte_commune` et 1 500 MAJ.

---

## Étape 3 — Référence qui fonctionne, c = 0 (≈ 45 min)

- Essai de 100 mises à jour, **chronométré** ; en déduire la durée de 1 500 mises à jour.
- **Critères pour continuer :**
  - la perte d'entraînement diminue ;
  - les deux modes sont occupés à peu près à parts égales ;
  - MMD nettement plus basse que MMD(gaussienne, cible).
- Sinon, corriger avant d'aller plus loin : pas de comparaison sans référence qui marche.

**Livrable :** référence c = 0 fonctionnelle + estimation de durée.
**Validé si :** les trois critères sont remplis.

### Journal — Étape 3
- **Statut :** ✅ réussite (critères validés du premier coup)
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule `groupe-etape3-reference` : fonction `entrainer(c, graine)` commune aux 4 entraînements (même init, mêmes tirages, 1 500 MAJ, refus d'un arrêt à 120 s, sauvegarde des poids, perte test sur 2 000 nouveaux points communs) ; entraînement c = 0, graine 2026 ; évaluation Euler 10 et 40 pas (1 000 tirages, mêmes x₀ via graine SEED + 2) ; assertions des 3 critères ; figure perte + échantillons.
- **Durée de l'essai 100 MAJ / durée estimée 1 500 MAJ :** 0,27 s / ≈ 4 s estimées → **0,87 s mesurées** (l'essai inclut un coût de démarrage de PyTorch).
- **Machine (CPU, threads) :** CPU 12 cœurs, `torch.set_num_threads(2)`, Python 3.13.5, NumPy 2.5.3, PyTorch 2.12.1.
- **Perte initiale → finale :** perte test 1,547 → 0,970 ; perte train (100 dernières MAJ) 0,963. Plateau atteint vers 500 MAJ.
- **Occupation des modes / MMD :** occupation 0,472 / 0,528 ; MMD² = 0,0227 à 10 pas, **0,0152 à 40 pas** (seuil de bruit 0,0058 ; base vs cible 0,188).
- **Observations :**
  - Perte train ≈ perte test : pas de surapprentissage (le réseau ne voit que (x_t, t), et 256 × 256 paires possibles).
  - La perte plafonne vers 0,97 et ne tend pas vers 0 : c'est la variance irréductible 𝔼‖u_t − v*(x_t, t)‖², pas un défaut d'optimisation.
  - Les échantillons sont un peu plus resserrés en x₂ que la cible et quelques points restent entre les modes.
  - Passer de 10 à 40 pas réduit la MMD² de 0,023 à 0,015 : le solveur compte déjà, même pour c = 0.
- **Conclusions (on continue ? oui / non, pourquoi) :** **oui** : la perte diminue, les deux modes sont occupés à parts quasi égales, la MMD² vaut 8 % de celle de la base. La MMD² à 40 pas reste ≈ 2,6 × au-dessus du seuil de bruit : il reste une erreur de modèle, que l'étape 5 isolera.
- **Problèmes rencontrés / écarts au plan :** aucun. 2/5 entraînements utilisés (essai + référence).
- **Prochaines actions :** étape 4 : c = 0,4 graine 1, puis c = 0 et c = 0,4 graine 2, avec `entrainer`.

---

## Étape 4 — Comparaison contrôlée (≈ 1 h, surtout du calcul)

- **4 entraînements :** {c = 0 ; c = 0,4} × {graine 1 ; graine 2}.
- **Seul c change :** même architecture, même initialisation par graine, mêmes paires, mêmes temps, même nombre de mises à jour, même taux d'apprentissage.
- **Sauvegarder les poids** (`state_dict`) : chaque réseau est réutilisé pour toutes les évaluations, jamais réentraîné.
- **Enregistrer :** perte d'entraînement, perte sur paires test, durée, nombre réel de mises à jour.
- ⚠️ **Piège :** les pertes CFM ne sont pas comparables entre c = 0 et c = 0,4. Leur minimum vaut 𝔼‖u_t − 𝔼[u_t | x_t]‖² (dispersion des vitesses en un même point), qui dépend du chemin. On compare la **qualité des échantillons**, pas la perte brute.

**Livrable :** 4 réseaux sauvegardés + journal des entraînements.
**Validé si :** 4 entraînements terminés dans le budget, pertes qui convergent.

### Journal — Étape 4
- **Statut :** ✅ réussite
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule `groupe-etape4-entrainements` : 3 entraînements restants via `entrainer` ; vérification que les deux familles partent des mêmes poids pour une graine donnée ; tableau ; courbes de perte des 4 runs ; vérification quantitative du second moment de u_t. 5/5 entraînements utilisés. Notebook complet : 5,8 s.
- **Tableau des entraînements (c, graine, MAJ effectives, durée, perte train finale, perte test finale) :**

  | c | graine | MAJ | durée (s) | perte train (100 dern.) | perte test init → fin |
  |---|---|---|---|---|---|
  | 0 | 2026 | 1 500 | 0,78 | 0,963 | 1,547 → 0,970 |
  | 0 | 2027 | 1 500 | 0,76 | 0,975 | 1,524 → 0,946 |
  | 0,4 | 2026 | 1 500 | 0,76 | 1,543 | 2,818 → 1,483 |
  | 0,4 | 2027 | 1 500 | 0,75 | 1,579 | 2,813 → 1,489 |

  (durées variables de ± 0,1 s d'une exécution à l'autre)

- **Observations :**
  - **P1 confirmée** : perte finale plus haute pour c = 0,4 (1,49 contre 0,96), mais non interprétable seule.
  - **Calcul du cadrage vérifié** : 𝔼‖u_t‖²/2 sur le test = 1,531 (c = 0) et 2,788 (c = 0,4), rapport **1,82** pour **1,79** prédit (1 + c²π²/2) ; la perte initiale (réseau ≈ 0) colle à ces valeurs (1,536 et 2,816).
  - Part du second moment de u_t expliquée par le champ : 37 % (c = 0) et 47 % (c = 0,4). La composante de rotation ajoutée est en partie prévisible depuis (x_t, t) (moyenne des J∆), d'où une part expliquée plus grande. ⚠️ Cette part est mesurée par rapport à un prédicteur nul : elle ne dit **pas** que le champ courbe est plus facile à apprendre, seulement que la rotation ajoutée est en partie prévisible.
  - Écart entre graines très faible (≤ 0,03 sur la perte) : les deux graines changent init et tirages mais pas les données.
  - Les courbes descendent encore légèrement entre 600 et 1 500 MAJ pour les deux familles : convergence approchée, pas totale.
  - Durée identique pour les deux familles (même réseau, même nombre de MAJ) : le chemin courbe n'a pas de coût d'entraînement.
- **Conclusions :** la comparaison est bien contrôlée (seul c change), le budget est respecté. Les pertes ne départagent pas les familles : il faut passer aux échantillons.
- **Problèmes rencontrés / écarts au plan :** aucun.
- **Prochaines actions :** étape 5 : Euler 10 / 40 pas, référence fine, séparation solveur / modèle, variabilité.

---

## Étape 5 — Évaluation et séparation des erreurs (≈ 1 h)

- **Mesures de base :** Euler à 10 et 40 pas, 1 000 tirages par condition, **mêmes x₀** partout ; occupation, MMD (comparée au seuil de bruit), temps.
- **Séparer solveur et modèle :**
  - solution de référence : même réseau intégré très finement (ex. 500 pas, ou RK4) ;
  - **erreur du solveur** = distance moyenne entre Euler 10/40 pas et la référence, pour les mêmes x₀ ;
  - **erreur du modèle** = MMD entre la référence et la cible.
- **Variabilité :** MMD sur plusieurs tirages de la cible (moyenne ± écart-type), puis écart entre les 2 graines.
- **Facultatif :** rectitude des trajectoires apprises, 𝔼∫‖v‖²dt − 𝔼‖x̂₁ − x₀‖².

**Livrable :** tableau complet des mesures dans `consigner(...)` / `mesures.json`.
**Validé si :** toutes les conditions évaluées, incertitudes chiffrées.

### Journal — Étape 5
- **Statut :** ✅ réussite de la mesure — ❌ **prédiction principale P3 réfutée**
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellule `groupe-etape5-evaluation` : intégrateur `integrer` (Euler / RK4, vérifié identique à `euler_fm`) ; mêmes 1 000 x₀ pour tout ; référence RK4 200 pas (convergée, écart < 1e-4 avec 400 pas) ; MMD² sur 10 tirages frais de la cible ; erreur du solveur ; temps ; erreur du solveur pour 2, 5, 10, 20, 40 pas ; rectitude des trajectoires apprises. Notebook complet : 11 s.
- **Résultats principaux (chiffres clés) :**

  | c | graine | pas | MMD² (± é.-t.) | occ. gauche | err. solveur | temps (ms) |
  |---|---|---|---|---|---|---|
  | 0 | 2026 | 10 | 0,0231 ± 0,0054 | 0,470 | 0,089 | 1,2 |
  | 0 | 2026 | 40 | 0,0158 ± 0,0056 | 0,472 | 0,022 | 4,5 |
  | 0 | 2026 | réf. | 0,0151 ± 0,0057 | 0,472 | 0 | 86 |
  | 0,4 | 2026 | 10 | 0,0188 ± 0,0045 | 0,511 | 0,085 | 1,1 |
  | 0,4 | 2026 | 40 | 0,0161 ± 0,0041 | 0,522 | 0,021 | 4,3 |
  | 0,4 | 2026 | réf. | 0,0154 ± 0,0039 | 0,521 | 0 | 85 |
  | 0 | 2027 | 10 | 0,0138 ± 0,0054 | 0,464 | 0,086 | 1,1 |
  | 0 | 2027 | 40 | 0,0092 ± 0,0056 | 0,469 | 0,021 | 4,2 |
  | 0 | 2027 | réf. | 0,0092 ± 0,0057 | 0,469 | 0 | 85 |
  | 0,4 | 2027 | 10 | 0,0287 ± 0,0084 | 0,463 | 0,077 | 1,1 |
  | 0,4 | 2027 | 40 | 0,0259 ± 0,0077 | 0,466 | 0,019 | 4,3 |
  | 0,4 | 2027 | réf. | 0,0251 ± 0,0073 | 0,466 | 0 | 85 |

  Rectitude des trajectoires apprises : c = 0 → 0,462 / 0,470 ; c = 0,4 → 0,449 / 0,374.
- **Erreur solveur vs erreur modèle :**
  - Erreur du solveur **quasi identique** entre familles : 0,089 / 0,086 (c = 0) contre 0,085 / 0,077 (c = 0,4) à 10 pas ; ≈ 0,02 pour tous à 40 pas. Pente log-log −1,02 pour les 4 champs : Euler se comporte comme une méthode d'ordre 1, comme prévu.
  - À 40 pas, MMD² Euler ≈ MMD² référence (écart ≤ 0,0008, très en dessous du bruit) : **l'erreur restante à 40 pas est une erreur du modèle**, pas du solveur.
  - À 10 pas, le solveur ajoute 0,003 à 0,008 de MMD², du même ordre que le bruit de mesure.
- **Variabilité entre graines :** erreur du modèle (MMD² réf.) : c = 0 → 0,015 / 0,009 ; c = 0,4 → 0,015 / 0,025. **L'écart entre graines est aussi grand que l'écart entre familles** : avec 2 graines, on ne peut pas dire qu'une famille apprend mieux.
- **Observations :**
  - **P3 réfutée** : les chemins conditionnels courbes ne rendent **pas** l'ODE apprise plus difficile à intégrer. Les trajectoires apprises ne sont pas plus courbes pour c = 0,4 (rectitude égale ou plus faible).
  - ~~Explication proposée : la rotation est moyennée en cπ cos(πt) J 𝔼[∆ | x_t], beaucoup plus faible, et les deux moitiés se compensent.~~ **Réfutée à l'étape 6** : la rotation n'est pas atténuée et ne se compense pas (voir journal de l'étape 6).
  - Même pour c = 0, les trajectoires apprises ne sont **pas** droites (rectitude ≈ 0,46) : le couplage indépendant fait se croiser les segments, et le moyennage les courbe.
  - **P2 confirmée** : à 40 pas, qualité comparable entre familles (écarts dans la variabilité entre graines).
  - **P1 confirmée** (étape 4), mais peu informative.
  - Temps par échantillonnage identique entre familles (même réseau, même nombre d'évaluations) : le coût ne dépend que du nombre de pas.
  - Occupation entre 0,46 et 0,52 ; l'écart-type binomial pour 1 000 points est 0,016 : léger biais vers le mode droit pour 3 champs sur 4, pas significatif sur 2 graines.
- **Conclusions :** changer le chemin conditionnel **ne change ni la facilité d'intégration ni, de façon mesurable, la qualité** du champ appris dans ce cadre. La géométrie dessinée des chemins conditionnels ne prédit pas la géométrie des trajectoires apprises : c'est le moyennage du champ marginal qui compte.
- **Problèmes rencontrés / écarts au plan :** la référence RK4 200 pas dépasse le plafond « 40 pas » de `euler_fm` ; elle est utilisée comme instrument de mesure, pas comme condition comparée (documenté). Les écarts-types de MMD² réutilisent les mêmes échantillons (moitiés alternées) : ce sont des indicateurs, pas des intervalles indépendants.
- **Prochaines actions :** étape 6 : figure A (chemins conditionnels vs trajectoires apprises), tableau B, figure C (erreur du solveur selon le nombre de pas) ; vérifier l'explication du moyennage en mesurant la composante de rotation du champ appris.

---

## Étape 6 — Analyse et figures (≈ 45 min)

Environ 3 figures, avec légende et unités :
1. **Figure A :** chemins conditionnels dessinés vs trajectoires du champ appris, pour c = 0 et c = 0,4 (les trajectoires apprises ne suivent pas les arcs).
2. **Tableau B :** occupation, MMD (± écart-type), temps, par c, nombre de pas et graine.
3. **Figure C :** erreur du solveur et erreur du modèle selon le nombre de pas, pour chaque c.

Puis :
- confronter à la prédiction de l'étape 0 ;
- classer chaque écart : erreur du modèle, approximation numérique ou variabilité ;
- limites : 2 graines, un seul c courbe, petit réseau, données jouets 2D.

**Livrable :** 3 figures finales + texte d'analyse dans le notebook.
**Validé si :** chaque conclusion s'appuie sur une figure ou un chiffre traçable.

### Journal — Étape 6
- **Statut :** ✅ réussite
- **Responsable / relecteur :**
- **Ce qui a été fait :** cellules `groupe-etape6-figures` et `groupe-etape6-analyse` : figures A, B, C, D enregistrées dans `resultats_projet_10/figures/` ; mesure de la rotation dans le champ appris ; mesure du couplage induit (frontière entre les x₀ selon leur mode d'arrivée) ; tableau prédictions / résultats ; réponse à la question ; limites par type d'erreur. Notebook complet : 12 s.
- **Prédiction confirmée / infirmée / non tranchée — justification :** P1 ✅ (peu informative) ; P2 ✅ (écart entre familles ≤ écart entre graines) ; **P3 ❌ réfutée** (erreur du solveur identique) ; P4 ✅.
- **Messages clés des 3 figures :**
  - **A** : les trajectoires apprises ne suivent pas les chemins dessinés ; pour c = 0, chaque x₀ va vers le mode de son côté ; pour c = 0,4, des x₀ en haut à gauche finissent dans le mode droit.
  - **B** : qualité identique entre familles aux variations entre graines près.
  - **C** : erreur du solveur identique pour les deux familles, pente −1 (Euler d'ordre 1).
  - **D (appui)** : la rotation survit dans le champ appris et devient une rotation globale horaire d'angle net −1,1 rad.
- **Limites identifiées :** erreur du modèle (MMD² 1,6 à 4,3 × le seuil, convergence approchée, réseau plafonné) ; variabilité (2 graines, mêmes données, écarts-types non indépendants) ; portée (un seul c courbe, une cible, base isotrope).
- **Observations :**
  - Mon explication de l'étape 5 (rotation moyennée et compensée) était **fausse**. Mesure : ‖v₀,₄ − v₀‖ reste entre 0,7 et 1,8 sur tout [0, 1], même en t = 0,5 où le terme conditionnel est nul.
  - Bonne explication, vérifiée : près de t = 0, 𝔼[∆ | x₀ = x] ≈ −x ⇒ terme −cπ Jx (horaire) ; près de t = 1, 𝔼[∆ | x₁ = x] ≈ +x et cos π = −1 ⇒ encore −cπ Jx. Même sens aux deux bouts. Composante tangentielle prédite en t = 0 : −1,59 ; mesurée : −1,61 (graine 1).
  - Angle net des trajectoires apprises : −1,11 et −1,10 rad (c = 0,4), +0,004 et −0,008 (c = 0) ; vitesse angulaire presque constante.
  - Frontière du couplage induit : 89° et 86° (c = 0) contre 154° et 153° (c = 0,4), soit +64°, cohérent avec la rotation de 63° ; 97–99 % des x₀ du bon côté.
- **Conclusions :** le chemin courbe **change le couplage induit** par le flot (quel x₀ va dans quel mode), pas la difficulté d'apprentissage ni d'intégration. La base étant isotrope, cette rotation ne change pas la loi des échantillons.
- **Problèmes rencontrés / écarts au plan :** figure D et mesure du couplage induit ajoutées (non prévues) pour tester l'explication ; à présenter comme analyse complémentaire, les 3 figures principales restent A, B, C.
- **Prochaines actions :** étape 7 : export `mesures.json`, notebook exécuté avec sorties, synthèse et contributions, slides.

---

## Étape 7 — Livraison et répétition (≈ 45 min)

- « Restart & Run All » : le notebook passe de bout en bout ; noter la durée totale.
- Exporter `resultats_projet_10/mesures.json` ; vérifier que chaque chiffre des slides se retrouve dans le notebook.
- **Transparents :** 8 à 10, découpage 1 / 3 / 4 / 2 min, slide des contributions.
- **Répétition chronométrée**, puis questions probables :
  - Pourquoi la perte n'est-elle pas comparable entre les deux familles ?
  - Que garantit le Théorème 2 ?
  - Pourquoi les trajectoires ne suivent-elles pas les arcs ?
  - Qu'est-ce qui a été vérifié, qu'est-ce qui reste incertain ?

**Livrable :** notebook final + `mesures.json` + transparents.
**Validé si :** exécution complète sans erreur, répétition ≤ 10 min.

### Journal — Étape 7
- **Statut :** 🔄 notebook et résultats livrés ; slides, contributions et répétition à faire
- **Responsable / relecteur :**
- **Ce qui a été fait :** en-tête du notebook (noms, instructions de lancement) ; synthèse (section 5) remplie : prédiction vs observation, formule, figures, conclusion, limites, reproductibilité (toutes les graines), code repris / ajouts / sources, mention de l'assistance IA ; export `mesures.json` activé (paramètres, versions, tableau d'évaluation, toutes les mesures) ; notebook exécuté par nbconvert avec sorties enregistrées, 0 erreur ; README mis à jour ; figures et `mesures.json` versionnés (poids `.pt` ignorés).
- **Durée d'exécution complète du notebook :** 15,8 s (nbconvert, noyau neuf). Résultats identiques au chiffre près aux exécutions précédentes.
- **Transparents :** `soutenance/soutenance_projet10.pptx`, 11 slides (Question 3, Méthode 1, Résultats 5, Conclusion 2), graphiques natifs PowerPoint construits à partir des mesures, notes d'orateur minutées (≈ 10 min au total). Tableau des rôles à compléter sur la slide 11.
- **Durée de la répétition :**
- **Retours de la répétition :**
- **Observations :**
- **Conclusions :**
- **Problèmes rencontrés / écarts au plan :**
- **Prochaines actions :**

---

## Répartition entre les 5 membres

| Rôle | Membre | Étapes | Relit le travail de |
|---|---|---|---|
| 1. Formule et article | | 0, 2 (théorie), slides 1–4 min | 3 |
| 2. Données et référence | | 1, 3 | 4 |
| 3. Protocole et variante | | 2, 4 | 1 |
| 4. Mesures et reproductibilité | | 1 (tests), 5, 7 | 5 |
| 5. Analyse et figures | | 6, intégration du notebook | 2 |

Membres du groupe : Tom Angles, Artus Cescon, Esteban Brouillard, Théodore Deguest, Aymeric Hiegel (attribution des rôles à valider).

## Risques et parades

| Risque | Parade | Survenu ? |
|---|---|---|
| Entraînement trop lent | Extrapoler depuis l'essai chronométré ; réduire le nombre de MAJ et le documenter | |
| Budget de 4 entraînements dépassé à cause de l'essai | Faire l'essai sur c = 0, graine 1, et en tenir compte (étape 1) | |
| Écarts plus petits que le bruit de la MMD | Le dire : résultat négatif, valable | |
| Conclusions tirées de la perte | Rappeler que son minimum dépend de c (étape 4) | |

## Bilan final

- **Réponse à la question :**
- **Prédiction vs résultat :**
- **Ce qui est vérifié :**
- **Ce qui reste incertain :**
- **Si c'était à refaire :**
