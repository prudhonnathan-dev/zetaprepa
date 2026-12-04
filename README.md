# ZetaPrépa — Calcul Mental & Réflexes CPGE

Application web d'entraînement intensif inspirée du principe de **Zetamac / Zetamath**, poussée pour les classes préparatoires scientifiques (**Sup · MPSI/PCSI**, **Spé · MP/PSI** et **X-ENS**).

## Ouvrir l'application en 1 clic

**[https://prudhonnathan-dev.github.io/zetaprepa/](https://prudhonnathan-dev.github.io/zetaprepa/)**

---

## Fonctionnalités

### 1. Pratique rapide (esprit Zetamac poussé CPGE)
- **5 préréglages en 1 clic** (`Mix Prépa`, `Classique+`, `Calcul CPGE`, `QCM de Tête`, `Colle Bourbaki`) + configuration libre.
- **Durée** réglable (`30s`, `60s`, `120s`, `180s`, `300s`, ou `∞ Libre`) et **3 niveaux d'exigence** (`Sup · MPSI`, `Spé · MP`, `X-ENS`).
- **Volet Calcul mental direct (saisie rapide auto-validée)** :
  - Arithmétique poussée `+`, `−`, `×`, `÷` avec plages configurables
  - Carrés, cubes, puissances de 2, racines exactes et astuces $a^2 - b^2$
  - Fractions irréductibles et sommes télescopiques
  - Congruences directes (petit théorème de Fermat, inverses modulo $p$, restes signés, PGCD)
  - Complexes éclair ($|z|^2$, triplets pythagoriciens, $\operatorname{Re}/\operatorname{Im}$ de produits, $i^n$, $(1+i)^{4m}$)
  - Déterminants $2\times 2$ & $3\times 3$ structurés, $\operatorname{Tr}(A^2)$, coefficients binomiaux, sommes et dérivées ponctuelles
- **Volet QCM de tête (4 choix, raccourcis `1–4` ou `A–D`)** :
  - **Factorisation ($\mathbb{R}$ & $\mathbb{C}$)** : trinômes, $X^3 \pm a^3$, Sophie Germain $X^4 + 4$, $X^4 + 1$, racines de l'unité, factorisation par l'angle moitié ($1 \pm e^{i\theta}$, $e^{i\alpha} + e^{i\beta}$)
  - **Développement & Linéarisation ($\mathbb{R}$ & $\mathbb{C}$)** : produits/carrés/cubes/quotients complexes, binôme de Newton, Euler & Moivre
  - **Intégrales & Primitives** : parité sur $[-a, a]$, symétrie de King, intégrales de Wallis, IPP mentales, primitives usuelles (et Gamma / Gauss dès la Spé)
  - **Congruences & Arithmétique** : Fermat sur grands exposants, équations $ax \equiv b \pmod n$, systèmes chinois, indicatrice d'Euler $\varphi(n)$, Wilson
  - **Théorèmes & Définitions — style Nicolas Bourbaki** : banque de **51 items axiomatiques** (*Topologie générale*, *Algèbre*, *Algèbre linéaire*, *Fonctions d'une variable réelle*, *Intégration*, *Théorie des ensembles*) avec remarques de colle
  - **Équivalents, Limites & DL** et **Polynômes & Réduction** (relations de Viète, spectres de matrices classiques, valeurs propres $2\times 2$)

### 2. Onglet Méthodes rapides (34 fiches + Aide-mémoire CPGE)
- **34 méthodes astucieuses** classées en 7 catégories (*Arithmétique & ×*, *Carrés & Racines*, *Fractions & Divisibilité*, *Complexes & Trigo*, *Intégrales & DL*, *Congruences*, *Algèbre & Bourbaki*), avec recherche instantanée et système de **★ Favoris**.
- **Exemples vivants (`Autre exemple ↻`)** sur 25 méthodes pour s'exercer sur des calculs inédits détaillés pas à pas.
- **Aide-mémoire réflexe CPGE** repliable (carrés $11^2$–$32^2$, cubes, $2^5$–$2^{16}$, triplets pythagoriciens, Wallis $W_0$–$W_6$, $\text{DL}_0$ usuels).
- **Lancement ciblé (`S'entraîner →`)** depuis chaque fiche vers le module correspondant.

### 3. Historique & Statistiques
- Sauvegarde locale automatique (`localStorage`), révision détaillée question par question avec temps de réponse et corrections.
- Meilleur score, série de jours consécutifs, temps moyen par thème (barres colorées par vitesse), courbe lissée du score moyen (`7j`, `30j`, `Tout`) et détection automatique de l'axe de progression.
- Thème clair / sombre commutable en 1 clic et clavier mathématique tactile intégré pour mobile.

---

## Raccourcis clavier

| Touche | Action |
| :--- | :--- |
| `Entrée` / `Espace` | Lancer une partie depuis l'accueil |
| `1` `2` `3` `4` ou `A` `B` `C` `D` | Répondre instantanément en mode QCM |
| `Tab` | Passer une question |
| `Échap` | Fermer une fenêtre ouverte |

---

## Structure du dépôt

```text
├── index.html   # Application autonome complète (rendu mathématique HTML/CSS natif 0 ms)
├── README.md    # Documentation du projet
└── .nojekyll    # Déploiement direct sur GitHub Pages
```
