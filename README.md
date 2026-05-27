# 📊 Data Professional Survey — Analyse & Dashboard Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

> Analyse complète d'une enquête menée auprès de **612 professionnels de la data** à travers le monde. Ce projet couvre l'intégralité du pipeline analytique : nettoyage des données brutes avec Python/Pandas jusqu'à la création d'un tableau de bord interactif multi-pages sous Power BI.

---

## 🧹 Phase 1 — Nettoyage des données (`Nettoyage_de_database.ipynb`)

Le fichier source `Data_Professional_Survey.xlsx` contenait des données brutes issues d'un formulaire de sondage. Plusieurs transformations ont été nécessaires avant toute analyse :

- **Suppression des colonnes non pertinentes** : retrait des colonnes inutiles au projet analytique
- **Standardisation des valeurs textuelles** : nettoyage des réponses libres dans les colonnes `role`, `industry`, `country` et `favourite_programming_language` (regroupement des valeurs hétérogènes sous des catégories unifiées)
- **Traitement des valeurs nulles** : identification et gestion des données manquantes
- **Conversion des types de données** : transformation des colonnes numériques (salaire, âge, scores de satisfaction) au bon type
- **Calcul de colonnes dérivées** : création d'une colonne `salary_average` à partir des fourchettes salariales brutes
- **Export du fichier nettoyé** : génération du fichier `cleaned_data.csv` prêt pour l'import dans Power BI

---

## 📊 Phase 2 — Dashboard Power BI (`Data_Professional_Survey.pbix`)

Le dashboard est organisé en **4 pages** :

### 🗺️ Page 1 — KPIs & Langages
- **5 cartes KPI** : nombre de répondants, âge moyen, salaire moyen, taux de reconversion, taux de difficulté d'entrée
- **Bar chart horizontal** : salaire moyen par rôle
- **Bar chart empilé** : langages de programmation favoris par rôle

### 📈 Page 2 — Vue Générale — Salaires, Satisfaction & Répartition Mondiale
- **Carte géographique** : répartition mondiale des répondants
- **Donut chart** : salaire moyen par genre (Homme vs Femme)
- **Pie chart** : salaire moyen par industrie
- **Bar chart groupé** : salaire moyen par pays et par intitulé de poste
- **Gauge charts (x6)** : scores de satisfaction sur 10 (apprentissage, mobilité, collègues, équilibre vie pro/perso, salaire, management)

### 📋 Page 3 — Priorités & Diversité
- **Bar chart horizontal** : priorités professionnelles par genre (Better Salary, Remote Work, Work/Life Balance…)
- **Bar chart** : niveau de difficulté perçu pour entrer dans le domaine de la data
- **Treemap** : représentation de la diversité ethnique des répondants
- **Slicer hiérarchique** : filtre interactif par industrie et pays

### 🌳 Page 4 — Decomposition Tree
- **Arbre de décomposition interactif** : exploration du salaire moyen selon les axes pays → rôle → industrie → reconversion → difficulté → genre
- Permet une analyse **drill-down** multicritère pour identifier les combinaisons les plus rémunératrices

---

## 💡 Key Insights — Ce que les données révèlent

### 👥 Profil des répondants
- **612 professionnels** ont participé au sondage, avec un **âge moyen de 29,86 ans** — une population majoritairement jeune en début ou milieu de carrière.
- La majorité des répondants vient des **États-Unis**, suivis du **Canada**, du **Royaume-Uni** et de l'**Inde**.

### 💰 Salaires & Rôles
- Le **Data Scientist** est le rôle le mieux rémunéré avec un salaire moyen de **94k$**, suivi du **Data Engineer (65k$)** et du **Data Architect (64k$)**.
- Le salaire moyen global s'établit à **54,25$** (en milliers), tiré vers le bas par les profils étudiants et les postes junior.
- Les professionnels basés aux **États-Unis** affichent les salaires les plus élevés (78,64k$ en moyenne), très loin devant l'**Inde** (30,01k$).
- La **reconversion vers la data** est payante : les profils ayant effectué un **career switch** affichent un salaire moyen de **159,33k$** dans la Tech, contre 137,50k$ pour les profils non-reconvertis.

### ⚖️ Genre & Écart salarial
- Les **hommes** perçoivent un salaire moyen légèrement supérieur (**55,75k$**) à celui des **femmes** (**53,73k$**), soit un écart d'environ **3,7%**.
- Les femmes représentent une part significative des répondants mais restent minoritaires dans les rôles techniques les mieux rémunérés.

### 🏆 Langage de programmation favori
- **Python domine** massivement avec **409 votes**, loin devant **R (99)** et les autres langages **(90)**.
- Python est le favori de quasiment tous les rôles, en particulier chez les **Data Analysts (248 votes)**.
- **JavaScript, C/C++ et Java** sont très marginaux dans le domaine de la data (moins de 10 votes chacun).

### 🎯 Priorités professionnelles
- La priorité numéro 1 est sans surprise **"Better Salary"** (227 hommes, 66 femmes) — la rémunération reste le moteur principal des choix de carrière.
- Le **Remote Work** arrive en 2ᵉ position (81 hommes, 40 femmes), signe de l'ancrage durable du télétravail comme critère de sélection d'emploi.
- Le **Good Work/Life Balance** est presque aussi plébiscité (83 hommes, 29 femmes).

### 😊 Satisfaction au travail
| Dimension | Score /10 |
|---|---|
| 😄 Collègues | **5,86** |
| ⚖️ Équilibre vie pro/perso | **5,75** |
| 📚 Apprentissage | **5,59** |
| 🏢 Management | **5,33** |
| 📈 Mobilité | **4,74** |
| 💵 Salaire | **4,30** |

> Le **salaire est la dimension la moins bien notée (4,30/10)**, ce qui est cohérent avec le fait qu'il soit la priorité n°1 lors d'un changement de poste. Les professionnels sont relativement satisfaits de leur environnement humain mais restent frustrés par leur rémunération et leurs perspectives d'évolution.

### 🚪 Difficulté d'entrée dans la data
- **31,86%** des répondants estiment qu'il est **difficile ou très difficile** de percer dans le domaine de la data.
- Seuls **24 personnes** trouvent l'entrée "Very Easy", tandis que **264** la jugent "Neither easy nor difficult".
- Ce constat souligne l'importance de la formation continue et des certifications pour les profils souhaitant se reconvertir.

### 🌍 Diversité ethnique
- Les répondants **"White or Caucasian"** et **"Asian or Asian American"** représentent les deux groupes les plus importants.
- Les profils **"Black or African American"** et **"Hispanic or Latino"** restent sous-représentés dans les données, reflétant un enjeu réel de diversité dans le secteur tech.

---

## 📸 Aperçu du Dashboard

### Page KPIs
![KPIs](images/KPIs.png)

### Vue Générale — Salaires & Satisfaction
![Dashboard 1](images/Dashboard1.png)

### Priorités & Diversité
![Dashboard 2](images/Dashboard2.png)

### Decomposition Tree — Analyse des Salaires
![Dashboard 3](images/Dashboard3.png)

---

## 👤 Auteur

**Hiba Kourda**
- GitHub : [hibakourda2025](https://github.com/hibakourda2025)
- LinkedIn : [hiba kourda](https://www.linkedin.com/in/hibakourda/)

Projet réalisé dans le cadre d'un apprentissage personnel en **Data Analytics**.  
