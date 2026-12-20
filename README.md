# P02 · Academy · Analyse exploratoire EdStats

**Présélectionner des pays pour évaluer un projet d'expansion EdTech**

**Auteur : NEJJAM Wahid** — Parcours Expert Data Engineer et Sciences des Données  
**OpenClassrooms · Projet de formation** · Version portfolio

![Python](https://img.shields.io/badge/Python-17324D?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-17324D?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-17324D?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-17324D?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-17324D?style=flat-square)

> Étude pédagogique. Les valeurs sont celles des livrables d'origine, pas une mesure actualisée ni un environnement de production. Les données sources ne sont pas redistribuées.


## 1. Contexte et objectif

Dans le cas d'étude Academy, une entreprise EdTech souhaite identifier des marchés à approfondir pour son offre auprès des lycéens et des étudiants. L'objectif est de transformer des statistiques éducatives hétérogènes en critères de présélection explicites, sans confondre potentiel éducatif et demande commerciale.

| Indicateur de l'étude | Résultat |
|---|---:|
| Pays du référentiel | 216 |
| Pays complets sur les quatre indicateurs | 42 (19,4 %) |
| Pays exclus du classement pour données manquantes | 174 |
| Indicateurs finaux non redondants | 4 |

## 2. Analyse fonctionnelle

![Bête à cornes — besoin](docs/visuels/bete-a-cornes.png)

[Diagramme des fonctions](docs/visuels/diagramme-explicatif.png) · [Pieuvre](docs/visuels/pieuvre.png) · [FAST](docs/visuels/fast.png)

## 3. Workflow et méthode

```mermaid
flowchart LR
 A[5 sources EdStats] --> B[Qualité et nettoyage]
 B --> C[Sélection métier et couverture]
 C --> D[Médiane historique par pays]
 D --> E[Corrélations Pearson et Spearman]
 E --> F[4 indicateurs]
 F --> G[Présélection et limites]
```

- Inventaire de Country, Country-Series, Series, FootNote et Data.
- Élimination des agrégats géographiques et traitement des doublons et valeurs manquantes.
- Choix d'indicateurs éducatifs et des années disponibles.
- Consolidation pays × indicateurs, étude des corrélations et suppression des redondances.
- Classement par nombre d'apparitions dans les cinq premières places de chaque indicateur.

## 4. Résultats

![Corrélations des indicateurs conservés](docs/visuels/correlations-finales.png)

![Présélection issue du classement](docs/visuels/preselection-pays.png)

Les États-Unis, l'Azerbaïdjan, la Moldavie, la République tchèque et le Danemark sont des pistes à approfondir. Le premier pays apparaît trois fois parmi les top 5, chacun des quatre suivants une fois. Le départage dépend de la règle de classement, pas d'une supériorité commerciale démontrée.

Les observations agrégées concernent 2009, 2010, 2011, 2012 et 2015 ; la médiane des valeurs disponibles ne mesure ni la demande actuelle ni la volonté de payer.

## 5. Reproduire le notebook

Sources : les cinq extractions EdStats de la Banque mondiale utilisées dans le projet de formation.

Placer à côté du notebook les fichiers autorisés `EdStatsCountry.csv`, `EdStatsCountry-Series.csv`, `EdStatsSeries.csv`, `EdStatsFootNote.csv` et `EdStatsData.csv`. Le notebook reconnaît aussi les variantes suffixées (1), à contrôler avant exécution. Utiliser Python compatible avec le fichier `pyproject.toml` et uv :

```powershell
uv sync
uv run jupyter lab
```

Ouvrir [notebook.ipynb](notebook.ipynb) et exécuter les cellules dans leur ordre. Les versions du fichier de dépendances proviennent du livrable d'origine ; l'installation doit être vérifiée sur l'environnement cible.

## 6. Recommandations et limites

- Ne pas généraliser à 216 pays une comparaison réalisée sur 42 pays complets.
- Actualiser les indicateurs et comparer plusieurs règles de pondération.
- Étudier la concurrence, les langues, la connectivité et la capacité à payer.
- Valider les hypothèses par un pilote commercial avant déploiement.

Le planning et le coût d'étude du notebook sont des estimations, pas des dépenses engagées.

## Confidentialité et traçabilité

- Ne jamais versionner les données brutes, les identifiants, les mots de passe, les jetons, les fichiers de configuration secrets ou les sorties détaillées.
- Les sources d'origine, leurs éventuels droits de réutilisation et les versions exactes des extractions doivent être vérifiés avant une redistribution.
- Le notebook contient le code et des visuels de référence. Les tables de sortie détaillées ont été retirées ; il n'a pas été réexécuté dans ce dossier portfolio.
- La version portfolio n'inclut ni les documents de correction pédagogique, ni les notes de soutenance privées.

## Version initiale

Les fichiers datés du 16/10/2026 sont conservés dans le dépôt. La version portfolio utilise `notebook.ipynb`, `pyproject.toml` et les visuels de `docs/visuels/`.
