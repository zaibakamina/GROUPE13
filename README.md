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
