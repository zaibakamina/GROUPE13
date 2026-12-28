# ASTER — Audit d’imagerie du cancer colorectal (CCR)

## Groupe13 — CASE 1

**Open Science & Free Software — Master 1 Sciences pharmacologiques**

## 1. Introduction et objectif

Dans le cadre du programme ASTER, le Northbridge Institute for Experimental Pharmacology étudie un traitement expérimental du cancer colorectal (CCR) ciblant le marqueur EpCAM, tandis que le Westhaven Centre for Scientific Reproducibility réanalyse les mêmes images et aboutit à des conclusions différentes. Notre groupe réalise une expertise indépendante à partir des données d’immunohistochimie (IHC), d’immunofluorescence (IF) et de viabilité cellulaire. La problématique est donc de déterminer quel laboratoire présente les résultats les plus fiables et dans quelle mesure les conclusions des deux laboratoires sont soutenues par les données, compte tenu de la qualité du tableau partagé et de la comparabilité des méthodes. L’objectif est de vérifier la qualité des données, de comparer les résultats des trois équipes et d’évaluer la reproductibilité des analyses.

## 2. Matériel et méthodes expérimentales et quantification

Les 14 images originales ont été conservées intactes. Les analyses d’imagerie ont été réalisées avec Fiji/ImageJ. Les mesures obtenues ont ensuite été regroupées, nettoyées et visualisées avec Python (`pandas`, `matplotlib`) dans Google Colab, à partir du notebook `analysis_starter.ipynb`. Les mesures réalisées par notre groupe ont été enregistrées dans `fiji_results.csv`, tandis que les données des deux laboratoires ont été regroupées dans `measurements_raw.csv`.

### 2.1. Immunohistochimie (IHC)

Neuf champs entiers ont été examinés : trois contrôles négatifs sans anticorps primaire (`IHC_NEG_01` à `03`), trois champs positifs (`IHC_POS_01` à `03`) et trois champs traités (`IHC_TRT_01` à `03`). La déconvolution des couleurs (`Colour Deconvolution`, profil H-DAB) a permis de sélectionner le canal `Colour_2`. Un seuillage automatique d’Otsu a été appliqué, puis la surface marquée (`%Area`) a été mesurée avec `Area Fraction` et `Limit to threshold`.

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

