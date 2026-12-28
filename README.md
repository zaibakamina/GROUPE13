# ASTER — Audit d’imagerie du cancer colorectal (CCR)

## Groupe13 — CASE 1

**Open Science & Free Software — Master 1 Sciences pharmacologiques**

## 1. Introduction et objectif

Dans le cadre du programme ASTER, le Northbridge Institute for Experimental Pharmacology étudie un traitement expérimental du cancer colorectal (CCR) ciblant le marqueur EpCAM, tandis que le Westhaven Centre for Scientific Reproducibility réanalyse les mêmes images et aboutit à des conclusions différentes. Notre groupe réalise une expertise indépendante à partir des données d’immunohistochimie (IHC), d’immunofluorescence (IF) et de viabilité cellulaire. La problématique est donc de déterminer quel laboratoire présente les résultats les plus fiables et dans quelle mesure les conclusions des deux laboratoires sont soutenues par les données, compte tenu de la qualité du tableau partagé et de la comparabilité des méthodes. L’objectif est de vérifier la qualité des données, de comparer les résultats des trois équipes et d’évaluer la reproductibilité des analyses.

## 2. Matériel et méthodes expérimentales et quantification

Les 14 images originales ont été conservées intactes. Les analyses d'imagerie ont été réalisées avec Fiji/ImageJ, puis les mesures ont été regroupées, nettoyées et visualisées sous Python (pandas, matplotlib) dans Google Colab, à partir du notebook analysis_starter.ipynb. Les mesures indépendantes de notre groupe ont été enregistrées dans fiji_results.csv, tandis que les données des laboratoires ont été regroupées dans measurements_raw.csv.

### 2.1. Immunohistochimie (IHC)

Neuf champs entiers ont été examinés : trois contrôles sans anticorps primaire (IHC_NEG_01 à 03, bruit de fond/signal non spécifique), trois champs CCR non traités (IHC_POS_01 à 03, référence) et trois champs CCR traités (IHC_TRT_01 à 03). Le protocole déclaré repose sur Colour Deconvolution (H-DAB), le canal Colour_2, un seuillage puis %Area (Area fraction, Limit to threshold). Un seuil automatique d'Otsu a été testé, mais sa sensibilité à chaque image et à l'absence de marquage franc limite son usage pour une comparaison uniforme.

**Preuves d'analyse Fiji (IHC) — Contrôle négatif (NEG)**

![IHC NEG 01](resultat/fiji_evidence/IHC/IH-NEG-01.jpg)
![IHC NEG 02](resultat/fiji_evidence/IHC/IH-NEG-02.jpg)
![IHC NEG 03](resultat/fiji_evidence/IHC/IH-NEG-03.jpg)

**Contrôle positif (POS)**

![IHC POS 01](resultat/fiji_evidence/IHC/IHC-POS-01.jpg)
![IHC POS 02](resultat/fiji_evidence/IHC/IHC-POS-02.jpg)
![IHC POS 03](resultat/fiji_evidence/IHC/IHC-POS-03.jpg)

**Condition traitée (TRT)**

![IHC TRT 01](resultat/fiji_evidence/IHC/IHC-TRT-01.jpeg)
![IHC TRT 02](resultat/fiji_evidence/IHC/IHC-TRT-02.jpeg)
![IHC TRT 03](resultat/fiji_evidence/IHC/IHC-TRT-03.jpeg)

### 2.2. Immunofluorescence (IF) et viabilité cellulaire

Sur IF_NEG_01, IF_POS_01 et IF_TRT_01 (EpCAM en rouge, noyaux en bleu), les canaux ont été séparés (Split Channels) et mean_red (échelle 0–255) a été mesurée sur l'image entière sans ROI, sans seuillage et sans binarisation.

**Preuves d'analyse Fiji (IF) — Expression d’EpCAM**

![IF NEG 01](resultat/fiji_evidence/IF/IF-NEG-01.jpg)
![IF POS 01](resultat/fiji_evidence/IF/IF-POS-01.jpg)
![IF TRT 01](resultat/fiji_evidence/IF/IF-TRT-01.jpg)

Sur VIAB_BEFORE.tif et VIAB_AFTER.tif, les canaux vert (vivantes) et rouge (mortes) ont été séparés, seuillés puis comptés par Analyze Particles. La viabilité apparente vaut : vivantes / (vivantes + mortes) × 100, en pixels² faute de calibration physique.

**Preuves d'analyse Fiji — Viabilité cellulaire**

![Viabilité avant traitement](resultat/fiji_evidence/VIABILITY/Avanttraitment%28before%29.jpeg)
![Viabilité après traitement](resultat/fiji_evidence/VIABILITY/Apréstraitment%28after%29.jpeg)

## 3. Contrôle qualité et nettoyage des données

Le fichier brut measurements_raw.csv contient 34 lignes et 5 colonnes. Il a été conservé intact. Son audit sous Python a conduit à l'exclusion de quatre lignes, sans imputation ni reconstitution : une valeur manquante pour Northbridge IHC_NEG_02, une valeur impossible de 140 % pour Westhaven IHC_TRT_03 et deux doublons, concernant respectivement Northbridge IHC_NEG_01 et Westhaven IHC_NEG_02, dont une occurrence a été conservée.

## 4. Résultats et analyse comparative

Les données nettoyées ont été traitées sous Python. Les tableaux récapitulatifs ont permis de comparer les moyennes et les effectifs des trois équipes. Deux graphiques ont également été générés avec Matplotlib : la comparaison IHC et celle de la viabilité. Les résultats IF sont présentés sous forme de tableau.

### 4.1. Immunohistochimie (IHC)

| Condition | Northbridge, moyenne % (n) | Westhaven, moyenne % (n) | Notre groupe, moyenne % (n) |
|---|---:|---:|---:|
| NEG | 0,00 (2) | 0,00 (3) | 82,88 (3) |
| POS | 40,82 (3) | 55,51 (3) | 79,90 (3) |
| TRT | 9,77 (3) | 28,80 (2) | 66,33 (3) |
| Variation POS → TRT | −76,06 % | −48,12 % | −16,99 % |

Les trois équipes présentent une diminution de la surface DAB mesurée entre POS et TRT. Cependant, les résultats de notre groupe révèlent une incohérence importante : la moyenne NEG (82,88 %) dépasse la moyenne POS (79,90 %). Ce résultat ne correspond pas à la description qualitative des images et nécessite une vérification du canal sélectionné et du seuillage. Les laboratoires utilisent également des intervalles différents : 0–75 pour Northbridge et 0–150 pour Westhaven, ce qui limite la comparaison directe.

*Figure 1. Comparaison de la surface DAB moyenne (%) entre les trois équipes et les conditions expérimentales. Graphique réalisé sous Python.*

![Comparaison IHC](resultat/figures/ihc_comparison.png)

### 4.2. Immunofluorescence (IF)

| Condition | Northbridge | Westhaven | Notre groupe |
|---|---:|---:|---:|
| NEG | 0,00 | 1,58 | 1,58 |
| POS | 135,57 | 64,05 | 64,05 |
| TRT | 42,19 | 28,81 | 28,81 |
| Variation POS → TRT | −68,88 % | −55,01 % | −55,01 % |

Les valeurs de notre groupe concordent avec celles de Westhaven : le signal rouge est faible en NEG, élevé en POS et diminué en TRT. Toutefois, Northbridge a appliqué une binarisation à seuil 50 (pixels ≥ 50 transformés en 255), contrairement aux mesures d'intensité moyenne non binarisées de Westhaven et de notre groupe. Les valeurs ne sont donc pas directement comparables.

### 4.3. Viabilité cellulaire

| Équipe | Vivantes / mortes avant | Viabilité avant | Vivantes / mortes après | Viabilité après |
|---|---|---:|---|---:|
| Northbridge | 52 / 5 | 91,23 % | 28 / 27 | 50,91 % |
| Westhaven | 52 / 1 | 98,11 % | 24 / 22 | 52,17 % |
| Notre groupe | 118 / 10 | 92,19 % | 81 / 43 | 65,32 % |

Les trois équipes montrent une diminution de la viabilité apparente après traitement. Notre groupe présente la valeur après traitement la plus élevée (65,32 %). Cependant, les paramètres de comptage diffèrent : la taille minimale des particules est de 200 pixels² chez Northbridge et de 1000 pixels² chez Westhaven. Cette différence peut modifier le nombre de cellules détectées.

*Figure 2. Comparaison de la viabilité cellulaire avant et après traitement. Graphique réalisé sous Python.*

![Comparaison de la viabilité](resultat/figures/viability_comparison.png)

## 5. Évaluation FAIR et Open Science

Les données brutes et nettoyées, les tableaux, les graphiques et les notebooks Python sont organisés dans un dépôt GitHub. Les formats CSV et IPYNB facilitent l'accès, la consultation et la réutilisation des résultats. La conservation des fichiers originaux garantit la traçabilité des analyses.

## 6. Discussion

Les résultats montrent une diminution du signal mesuré après traitement en IHC et en IF, ainsi qu'une baisse de la viabilité apparente. Toutefois, l'ampleur de ces variations diffère entre les équipes et dépend des paramètres d'analyse.

En IHC, les résultats de notre groupe ne permettent pas de confirmer la spécificité du marquage, puisque le contrôle négatif présente une surface mesurée supérieure à celle du contrôle positif. Les différences de seuils entre laboratoires peuvent également modifier les valeurs obtenues.

En IF, la diminution du signal rouge est de 55,01 % avec la méthode non binarisée de Westhaven et de notre groupe. La diminution de 68,88 % rapportée par Northbridge repose sur une méthode de binarisation différente et ne représente donc pas la même mesure. De plus, le champ TRT est un dérivé numérique du champ POS et non une acquisition biologique indépendante.

Enfin, la baisse de viabilité est observée dans les trois équipes, mais les différences de segmentation limitent la comparaison quantitative. Les données ne démontrent ni efficacité clinique ni mort cellulaire induite par EpCAM.

Le nettoyage a également comporté la suppression des espaces superflus, la conversion des valeurs en données numériques et le contrôle des valeurs négatives et des pourcentages supérieurs à 100 %. Le fichier obtenu, measurements_clean.csv, contient 30 lignes. L'intégration des 16 mesures indépendantes de notre groupe donne 46 lignes dans comparison_all.csv.

L'exclusion de la valeur invalide réduit l'effectif TRT de Westhaven à deux mesures. Sa moyenne recalculée est de 28,80 %, contre 30,68 % annoncés initialement, et la diminution POS–TRT passe de −44,72 % à −48,12 %.

## 7. Limites de l’étude

- Différences de seuils et de paramètres d’analyse entre les deux laboratoires et notre groupe.
- Différences de méthodes de quantification en IF : Northbridge utilise une binarisation du signal, tandis que Westhaven et notre groupe mesurent l’intensité moyenne du canal rouge.
- Faible nombre d’images analysées et absence de répétitions biologiques indépendantes, limitant la généralisation des observations.
- Absence de calibration physique des images de viabilité, empêchant l'expression des surfaces en unités réelles.

## 8. Conclusion

Cette étude a permis de comparer les résultats de l’analyse IHC, de l’immunofluorescence (IF) et de la viabilité cellulaire afin d’évaluer les effets du traitement sur les cellules du cancer colorectal. Les résultats montrent une diminution globale du signal EpCAM et de la viabilité apparente après traitement. Cependant, les divergences méthodologiques entre les laboratoires et notre groupe, ainsi que les limites d’analyse, imposent une interprétation prudente sans conclure à une efficacité clinique démontrée.

### Répartition des contributions au rapport

| Membre | Parties réalisées |
|---|---|
| HOUT hayam | **IHC – Immunohistochimie**<br>1. Introduction et objectifs<br>2.1. Analyse IHC<br>4.1. Résultats IHC |
| KHETTABI Nadine | **IF – Immunofluorescence**<br>2.2. Analyse IF<br>4.2. Résultats IF<br>5. FAIR et Open Science |
| Mimeche yasmine | **Viabilité cellulaire**<br>2.3. Analyse de la viabilité<br>4.3. Résultats de la viabilité<br>7. Limites de l’étude<br>8. Conclusion générale |
| Zaibak amina | **Python / Google Colab**<br>3. Contrôle qualité et nettoyage<br>4.4. Synthèse comparative<br>Tableaux et graphiques<br>6. Discussion générale |

### Déclaration d’utilisation de l’IA

Une assistance par intelligence artificielle a été utilisée dans le cadre de ce travail pour vérifier certaines manipulations, commandes et étapes d’analyse réalisées avec le logiciel Fiji, puis pour aider à la rédaction et à la vérification de codes Python utilisés dans l’analyse des données. L’IA a été utilisée comme outil d’assistance et de vérification.
