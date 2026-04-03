1️⃣ Importation & Exploration

Décisions prises :

- Lecture du fichier avec pd.read_csv
- Inspection des données : shape, dtypes, head(), describe()
- Vérification des doublons via transaction_id et analyse des écarts de date
- Calcul du taux de valeurs manquantes par colonne et visualisation
- Identification des colonnes problématiques : formats mixtes, types incorrects, valeurs aberrantes

### 2️⃣ Nettoyage des données
2.1 Doublons
- Conserver la première occurrence par transaction_id
- Suppression des doublons détectés
2.2 Dates
- Unification du format date au standard AAAA-MM-JJ HH:MM:SS
2.3 Montants
- Remplacement des virgules par des points
- Conversion en float
2.4 Solde avant transaction (solde_avant)
- Suppression du suffixe texte EUR
- Conversion en numérique (float)
2.5 Devises
- Passage en majuscules (eur → EUR)
2.6 Segment client
- Harmonisation de la casse (PREMIUM → Premium)
2.7 Agence
- Suppression des espaces parasites
2.8 Valeurs manquantes
- Imputation par médiane pour montants et scores crédit
- Imputation par mode pour variables catégorielles


### 3️⃣ Détection & Traitement des valeurs aberrantes
3.1 Montant
- Méthode retenue : IQR
- Flag iqr_anomaly pour transactions hors bornes
3.2 Score crédit client
- Méthode retenue : Z-score
- Seuil : 3 écarts-types
- Flag z_score_anomaly pour scores négatifs ou > 850
3.3 Colonne is_anomaly
Décision métier :
Les anomalies sont conservées avec flag, afin de ne pas supprimer de clients mais de les identifier pour analyses ou alertes risques.

### 4️⃣ Feature Engineering
- Date transaction : extraction de l’année, mois, trimestre, jour de semaine
- Montant EUR vérifié : calcul via montant / taux_change_eur et comparaison avec montant_eur existant
- Categorie_risque basée sur score crédit client :
High : < 580
Medium : 580–699
Low : ≥ 700
- Solde net par client : total crédits – total débits
- Agrégations par client :
nb_transactions
montant_moyen
nb_produits_distincts
- Taux_rejet : proportion de transactions rejetées par agence

### 5️⃣ Export
- Vérification de la cohérence globale :
Pas de valeurs manquantes critiques
Types corrects
- Export final : financecore_clean.csv