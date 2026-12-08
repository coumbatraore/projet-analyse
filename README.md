
# Analyse du jeu de données Olist (e-commerce brésilien)

Projet noté HETIC : analyse d'un jeu de données Kaggle avec Python et pandas.

## Jeu de données

**Brazilian E-Commerce Public Dataset by Olist** (Kaggle), licence CC BY-NC-SA 4.0.
Lien : https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Les fichiers CSV ne sont pas versionnés (ils sont ignorés par `.gitignore`). Pour reproduire l'analyse :
1. Télécharger le jeu de données depuis le lien ci-dessus.
2. Placer les fichiers CSV dans `data/raw/`.

## Questions métier

1. Comment évolue le chiffre d'affaires mois par mois ?
2. Quelles catégories de produits rapportent le plus ?
3. Les retards de livraison font-ils baisser les notes des clients ?
4. Quels États du Brésil passent le plus de commandes ?

## Structure du dépôt

```
projet-analyse/
├── data/
│   ├── raw/          # CSV d'origine (non versionnés)
│   └── processed/    # données nettoyées
├── figures/          # graphiques exportés
├── notebooks/
│   └── 01_exploration.ipynb
├── src/
├── requirements.txt
└── README.md
```

## Installation et exécution

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Ouvrir `notebooks/01_exploration.ipynb`, puis lancer **Restart** et **Run All**.

## Méthode

- Chargement avec typage des dates dès la lecture.
- Nettoyage documenté et chiffré dans le journal de nettoyage du notebook.
- Jointures avec contrôle du nombre de lignes à chaque étape.
- Analyse temporelle limitée à janvier 2017 - août 2018 (mois complets).
- Le chiffre d'affaires exclut les commandes `canceled` et `unavailable`.

## Résultats principaux

- **CA mensuel :** forte croissance en 2017, pic en novembre 2017 (environ 1 million de R$), puis stabilisation en 2018.
- **Catégories :** `health_beauty`, `watches_gifts` et `bed_bath_table` sont en tête. Les 10 premières catégories font environ 62 % du CA.
- **Retards et notes :** note moyenne de 4,29 à l'heure contre 2,57 en retard. La note chute dès les premiers jours de retard et se stabilise autour de 1,7 au-delà de 8 jours.
- **États :** São Paulo représente 41,9 % des commandes, et SP, RJ et MG environ deux tiers.

## Limites

- Les résultats montrent des associations, pas des causes.
- Les retards de moins d'un jour sont comptés « à l'heure ».
- Seuls les clients ayant laissé un avis sont dans l'analyse de la question 3.

## Auteure

Coumba Traore, HETIC.