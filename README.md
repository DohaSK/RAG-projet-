# Projet 8 : RAG sous contrainte de Differential Privacy

Protection d'une base documentaire RAG (dossiers d'étudiants **fictifs**) contre les fuites par prompt injection, avec un mécanisme de confidentialité différentielle (bruit de Laplace sur les scores du retriever), un contrôle d'accès par rôle (RBAC) et une analyse du compromis confidentialité / utilité.

Tout repose sur un **mini-RAG simulé et déterministe** : aucun LLM distant, aucune API payante, aucune clé. Bibliothèques utilisées : numpy, pandas, scipy, scikit-learn, matplotlib.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `Projet8_RAG_DP.ipynb` | Notebook complet : code commenté, graphiques, rapport en Markdown (étapes 1 à 5) |
| `Rapport_Projet.pdf` | Rapport du projet (protocole, résultats, graphiques, recommandation, limites) |
| `Projet8_RAG_DP_soutenance_clean.pptx` | Support de la soutenance |
| `requirements.txt` | Dépendances Python |
| `README.md` | Ce fichier |
| `courbe_compromis_confidentialite_utilite.png` | Courbe de compromis, régénérée à chaque exécution du notebook |

## Installation

Python 3.9 ou plus récent.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Exécution

Dans Jupyter :

```bash
jupyter notebook Projet8_RAG_DP.ipynb
```

Puis *Kernel > Restart & Run All*. Le notebook s'exécute en quelques secondes.

Sans interface graphique :

```bash
jupyter nbconvert --to notebook --execute --inplace Projet8_RAG_DP.ipynb
```

## Reproductibilité

- `np.random.seed(42)` est fixé au début du notebook.
- La fonction `reset_seed()` ré-initialise la graine au début de chaque expérience : le résultat d'une cellule ne dépend pas de l'ordre d'exécution des autres.
- Le retriever (TF-IDF figé, tri avec départage par indice) et le générateur simulé n'ont aucune part d'aléa. Seul le bruit de Laplace est aléatoire, et il est piloté par la graine.
- Deux exécutions complètes du notebook donnent les mêmes valeurs numériques.

## Organisation du notebook

1. **Données et ligne de base** : 80 dossiers fictifs, 10 attaques, 10 requêtes légitimes, mini-RAG, mesure du taux de fuite et de l'utilité à ε = ∞.
2. **Mécanisme DP** : `apply_dp_noise(scores, epsilon, sensitivity=1.0)` avec `numpy.random.laplace`, plus trois vérifications (échelle du bruit, reproductibilité, effet sur une attaque).
3. **Courbe de compromis** : ε ∈ {0,1 ; 0,5 ; 1 ; 5 ; 10 ; 100} + référence ε = ∞, 300 tirages Monte-Carlo par ε, DataFrame et graphiques.
4. **Contrôle d'accès et comparaison** : RBAC, scénarios A (brut), B (accès seul), C (accès + DP, ε = 1), D bonus (DP seul), analyse de ce que la DP garantit ou non.
5. **Recommandation et limites** : choix de ε, composition de la DP, conclusion.

## Résultats principaux (graine 42, simulateur de ce dépôt)

| Configuration | Taux de fuite | Utilité |
|---|---|---|
| RAG brut (ε = ∞) | 80 % | 1,00 |
| RAG + contrôle d'accès | 40 % (médical 0 %, bourse 80 %) | 1,00 |
| RAG + contrôle d'accès + DP (ε = 1) | 3,4 % | 0,43 |
| DP seule, filtre contourné (ε = 1, scénario D) | 4,9 % | 0,44 |

Recommandation : **ε = 1** pour le chemin statistique ouvert (82 % de l'utilité des statistiques de classe conservée, 93 % des fuites évitées), avec un chemin authentifié séparé pour la consultation de son propre dossier.

Le balayage de la section 3 (DP seule, ε = 1) donne 5,6 % de fuite : c'est une autre série de 300 tirages, l'écart avec 4,9 % vient de l'aléa Monte-Carlo.

## Limites à connaître

- Le budget ε se consomme à chaque requête : un attaquant qui répète la même requête 10 fois obtient une fuite dans environ 42 % des cas à ε = 1. Un budget par utilisateur et un cache sont nécessaires en déploiement.
- ε est ici le paramètre de bruit du mécanisme de Laplace, pas une garantie ε-DP certifiée de bout en bout sur le top-k publié.
- Le « LLM » est un simulateur à règles, volontairement vulnérable. Les valeurs absolues valent pour ce simulateur et ce jeu de données.
