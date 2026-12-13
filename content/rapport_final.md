# Rapport final — Zones de danger hydrologique dans la plaine du Rhône à Sierre

Naël Wartenweiler · Géoinformatique II (UNIL) · 13 Décembre 2026 

## 2.1 Contexte et objectifs

Les inondations constituent un risque naturel important dans la vallée du Rhône.
Dans un contexte de réchauffement climatique et d'évolution des régimes hydrologiques alpins, identifier les secteurs potentiellement exposés aux inondations devient un enjeu important pour l'aménagement du territoire et la prévention des risques. Plusieurs facteurs environnementaux peuvent influencer ces zones exposées, notamment l'altitude, la pente et la proximité du Rhône.
Ce projet a pour objectif d'évaluer dans quelle mesure ces variables permettent d'expliquer la présence de zones de danger hydrologique dans la plaine de Sierre.
L’analyse est volontairement restreinte à la plaine du Rhône et particulièrement à Sierre afin d’étudier les processus d’inondation directement liés au Rhône. Les secteurs de versant sont exclus car les dangers hydrologiques y sont principalement associés aux torrents latéraux.

La question de recherche est la suivante : 
L'altitude, la pente et la distance au Rhône permettent-elles de prédire l'appartenance d'un secteur de la plaine de Sierre à une zone de danger hydrologique ? 

```{image} ./img/fig1_danger_observe.png
:alt: Figure 1
:width: 80%
:align: center
```
*Figure 1. Zones de danger hydrologiques dans la plaine du Rhône, commune de Sierre.*
 
| Hypothèse | Attente après exploration des données |
| --- | --- |
| 1. Les basses altitudes sont plus exposées | L'exploration montre un effet de seuil plutôt que progressif : la part de cellules en danger est d'environ 85 à 90 % sous 520 m et presque nulle au-dessus de 540 m. L'altitude devrait donc être la variable dominante (ρ de Spearman avec le danger : −0,67). |
| 2. Une faible pente favorise l'accumulation de l'eau | La plaine est presque plate et la pente est corrélée à l'altitude (ρ = 0,43). L'effet propre de la pente devrait être faible (ρ avec le danger : −0,44). |
| 3. La proximité du Rhône augmente la probabilité de danger | Corrélation négative modérée avec le danger (ρ = −0,40) ; effet attendu secondaire par rapport à l'altitude. |
| 4. Les trois variables ensemble prédisent bien la zone de danger | Le modèle doit faire nettement mieux qu'un modèle naïf qui répondrait toujours « danger », la classe en danger étant la plus fréquente. |

Ces attentes viennent de l'exploration des données (figure 2).

```{image} ./img/correlations.png
:alt: Figure 2
:width: 90%
:align: center
```

*Figure 2. Corrélations de Spearman entre les variables (à gauche) et part de cellules en danger selon l'altitude (à droite).*

## 2.2 Méthodologie

Les couches sont reprojetées en CH1903+ / LV95 (EPSG:2056) pour l'analyse ; le tableau indique leur système d'origine. Les pré-traitements sont faits dans QGIS puis automatisés dans un modèle graphique ; la modélisation se fait dans un notebook Python.

### Géodonnées

| Donnée (jeu de données) | Fournisseur | Type | Téléchargement | Date | SCR d'origine | Résolution / échelle | Rôle | Incertitude de mesure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Limite communale de Sierre (swissBOUNDARIES3D) | swisstopo | vecteur, polygones | [lien](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d#swissBOUNDARIES3D---Download) | 05.11.2026 | LV95 (EPSG:2056) | 1:25 000 (généralisée) | variable d'entrée : délimitation de la plaine | non documentée ; limite généralisée |
| Réseau hydrographique (swissTLM3D) | swisstopo | vecteur, lignes | [lien](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d#swissTLM3D---Download) | 05.11.2026 | LV95 (EPSG:2056) | 1 à 3 m | explicative : distance au Rhône | de l'ordre de la résolution (1 à 3 m) |
| Modèle numérique de terrain (swissALTI3D, 40 tuiles) | swisstopo | raster | [lien](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d) | 05.11.2026 | LV95 (EPSG:2056) | 2 m | explicative : altitude ; pente calculée à partir du MNT | ±0,3 à ±0,5 m (1 σ) sous 2 000 m ([fiche produit](https://www.swisstopo.admin.ch/dam/fr/sd-web/D6hcUzfZuiQc/swissALTI3D-ProdInfo-FR.pdf)) |
| Dangers hydrologiques et crue du Rhône (DANAT hydrologie) | Canton du Valais (SITValais) | vecteur, polygones | [lien](https://open-data-sitvalais.hub.arcgis.com/maps/sitvalais::danat-hydrologie/about) | 06.11.2026 | WGS 84 / Pseudo-Mercator (EPSG:3857) | 2 m | variable à expliquer | non documentée ; résultat d'une modélisation hydraulique |
| OpenStreetMap Switzerland | OpenStreetMap / swisstopo | raster, tuiles (WMS) | `https://tile.osm.ch/2056/{z}/{x}/{y}.png` | 06.11.2026 | LV95 (EPSG:2056) | non indiquée | habillage de la carte | sans objet |

Je n'utilise que la couche des dangers liés au Rhône. Celle des cours d'eau latéraux est écartée, par cohérence avec la variable de distance, qui ne se rapporte qu'au Rhône.

### Chaîne de pré-traitements

Le modèle graphique `chaine_pretraitement_sierre.model3` part de quatre entrées : l'hydrographie, le polygone de la plaine (dessiné à la main sur l'orthophoto et OpenStreetMap, puis découpé dans la limite communale), le MNT fusionné (40 tuiles swissALTI3D) et les dangers bruts. 
La distance au Rhône s'obtient en extrayant le Rhône de l'hydrographie (`"NAME" = 'Rhône'`), en le rastérisant à 2 m, puis en calculant la proximité en mètres. 
L'altitude vient du MNT découpé par la plaine, et la pente est calculée en degrés sur ce même MNT. 
Les dangers sont découpés par la plaine et reprojetés de EPSG:3857 vers EPSG:2056.

Une grille de points tous les 100 m, limitée à la plaine, donne 1 521 cellules, dont 2 sont écartées car leur altitude est nulle : 1 519 cellules sont utilisées. L'altitude, la pente et la distance y sont prélevés au point central de chaque cellule, puis y est jointe la couche des dangers par localisation. La variable `danger` vaut 1 si le degré de danger est non nul, et 0 pour les 81 cellules « non exposées » comme pour les 586 cellules hors des zones cartographiées. 
J'ai vérifié que le modèle graphique redonne exactement le résultat de ma chaîne faite à la main.

La chaîne combine préparation des données (découpage, extraction, reprojection, grille), analyse spatiale (proximité, pente) et superposition (prélèvement, jointure). Son schéma figure en annexe.

### Modèle et évaluation

Le modèle est une Random Forest de classification (300 arbres, profondeur maximale de 8, au moins 5 cellules par feuille, graine fixée à 42). Je l'ai retenue parce qu'elle représente bien les effets de seuil, que l'on pressent pour l'altitude, et qu'elle fournit une importance relative des variables les unes par rapport aux autres. Je ne compare pas plusieurs algorithmes : j'ai préféré un seul modèle correctement évalué. Il est confronté à un modèle naïf qui prédit « danger » partout, ce qui fixe le niveau minimal à dépasser. Deux cellules sans valeur de MNT (altitude de 0 m) sont retirées avant l'ajustement.

Certaines cellules voisines se ressemblent. 
Avec un tirage cellule par cellule, des voisines se retrouvent dans l'entraînement et dans le test, ce qui gonfle les scores. J'ai donc découpé la plaine en blocs de 500 m × 500 m (figure 3) et je tire des blocs entiers : 70 % pour l'entraînement (62 blocs, 1 049 cellules) et 30 % pour le test (27 blocs, 470 cellules). Les métriques sont l'exactitude, la précision, la sensibilité, le F1 et l'AUC, avec un seuil de 0,5.

```{image} ./img/blocs_entrainement_test.png
:alt: Figure 3
:width: 80%
:align: center
```

*Figure 3. Découpage de la plaine en blocs de 500 m : entraînement (1 049 cellules) et test (470 cellules).*

## 2.3 Résultats

Sur les 470 cellules du jeu de test, que le modèle n'a jamais vues, la Random Forest dépasse nettement le modèle naïf (tableau 1). Elle retrouve presque toutes les zones de danger (sensibilité de 0,98), mais se trompe surtout dans l'autre sens : 57 cellules hors danger sont prédites en danger, contre seulement 6 zones de danger manquées.

| Métrique (seuil 0,5) | Forêt aléatoire | IC à 95 % | Modèle naïf |
| --- | --- | --- | --- |
| Exactitude | 0,87 | 0,82 à 0,91 | 0,62 |
| Précision | 0,83 | 0,78 à 0,89 | 0,62 |
| Sensibilité | 0,98 | 0,94 à 1,00 | 1,00 |
| F1 | 0,90 | 0,87 à 0,93 | 0,77 |
| AUC | 0,91 | 0,85 à 0,96 | 0,50 |

*Tableau 1. Métriques sur le jeu de test (27 blocs). Les intervalles de confiance sont décrits dans la section Incertitudes.*

L'altitude domine (importance de 0,56), devant la distance au Rhône (0,28) et la pente (0,16) (figure 4). Les cellules en danger sont plus basses (altitude médiane de 510 m contre 541 m), plus proches du Rhône (314 m contre 658 m) et plus plates (1,4° contre 6,1°). L'altitude agit comme un seuil plutôt que comme une relation progressive, ce qui justifie le recours à un modèle à arbres.


```{image} ./img/fig4_importance.png
:alt: Figure 2
:width: 70%
:align: center
```

*Figure 4. Importance des variables dans la Random Forest.*


La figure 5a montre une probabilité de danger maximale le long du Rhône et dans le fond de la plaine, qui diminue vers les bordures et les terrains plus élevés. En lisant cette probabilité avec deux seuils (0,3 et 0,7), 56 % des cellules sont en danger probable, 35 % hors danger probable et 9 % incertaines, surtout en bordure des zones de danger. Elle mesure l'appartenance à la zone cartographiée par le canton, pas la probabilité d'une inondation.


<table>
  <tr>
    <td width="50%"><img alt="fig2_probabilite" src="https://github.com/user-attachments/assets/015f9fd7-5bb8-4111-9ebb-0d6157b298dc" width="100%"></td>
    <td width="50%"><img alt="fig2_classes" src="https://github.com/user-attachments/assets/b9723ec6-d229-4a7c-9a74-d935316796a4" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><em>Figure 5a. Probabilité de danger prédite</em></td>
    <td align="center"><em>Figure 5b. Classes prédites (hors danger / incertain / danger)</em></td>
  </tr>
</table>


Le résidu est la différence entre l'observation (0 ou 1) et la probabilité prédite (figure 4). Il vaut en moyenne +0,14 pour les cellules en danger, que le modèle sous-estime, et −0,31 pour les autres, qu'il surestime. Les erreurs fortes sont peu nombreuses et paraissent regroupées en bordure des zones de danger ; je ne l'ai pas testé statistiquement. Des facteurs locaux absents du modèle, comme les ouvrages de protection, les cours d'eau latéraux ou la géologie, pourraient l'expliquer.


```{image} ./img/fig3_residus.png
:alt: Figure 4
:width: 80%
:align: center
```

*Figure 6. Résidus de la Random Forest sur le jeu de test (rouge : danger sous-estimé ; bleu : fausse alerte).*


### Retour sur les hypothèses

Les quatre hypothèses du point 2.1 sont confirmées, avec deux nuances : la pente n'apporte que peu d'information propre, et la précision du modèle est limitée par les fausses alertes.

| Hypothèse | Résultat |
| --- | --- |
| 1. Basses altitudes plus exposées | Confirmée : l'altitude est la variable la plus importante du modèle (0,56), avec l'effet de seuil attendu. |
| 2. Faible pente et accumulation de l'eau | Confirmée, mais faiblement : importance de 0,16, en partie redondante avec l'altitude. |
| 3. Proximité du Rhône | Confirmée : importance de 0,28, avec une distance médiane de 314 m pour les cellules en danger contre 658 m pour les autres. |
| 4. Prédiction efficace | Confirmée : exactitude de 0,87 et AUC de 0,91 contre 0,62 et 0,50 pour le modèle naïf, avec des fausses alertes (précision de 0,83). |

### Incertitudes

Les métriques du jeu de test dépendent des 27 blocs tirés. Pour quantifier cette incertitude, je calcule un intervalle de confiance à 95 % par bootstrap : je tire 1 000 fois des blocs de test avec remise, je recalcule les cinq métriques à chaque tirage et je retiens les centiles 2,5 et 97,5. Je rééchantillonne des blocs et non des cellules, car des cellules voisines se ressemblent et des intervalles calculés par cellule seraient trop étroits. Le modèle n'est pas réentraîné : l'intervalle reflète donc l'effet du choix des secteurs de test. L'exactitude vaut 0,87 (0,82 à 0,91) et l'AUC 0,91 (0,85 à 0,96). Même à la borne basse, l'exactitude reste très au-dessus du modèle naïf (0,62). La précision est la métrique la plus faible et la plus incertaine (0,83 ; 0,78 à 0,89).

J'ai retenu un intervalle de confiance plutôt qu'un intervalle de prédiction, car la question porte sur la qualité de la relation estimée et non sur la valeur d'une cellule donnée. La carte à trois classes de la figure 5b signale seulement les cellules où le modèle hésite (probabilité entre 0,3 et 0,7). Ces seuils sont un choix de lecture et n'offrent aucune garantie statistique de couverture.

Du côté de la mesure, swisstopo donne l'altitude du MNT à ±0,3 à ±0,5 m (1 σ). C'est faible face aux 30 m d'écart entre les altitudes médianes des deux classes, mais pas négligeable face à un seuil qui se joue sur quelques mètres entre 520 et 540 m. La distance au Rhône est connue à ±2 m (un pixel), très en dessous de la grille de 100 m. La pente, calculée sur le MNT de 2 m puis lue au point central de chaque cellule, varie beaucoup à petite échelle (talus, bords de chemin) et représente mal la pente moyenne d'une cellule ; je ne la chiffre pas. Enfin, la carte des dangers résulte d'une modélisation hydraulique dont l'incertitude n'est pas documentée.

Du côté de la visualisation, une cellule de 100 m peut contenir à la fois un secteur de danger et un secteur hors danger. Les limites des cartes forment un escalier et ne sont précises qu'à environ ±50 m.

### Commentaire critique

Le modèle reproduit bien la carte cantonale des dangers (exactitude de 0,87), mais cela ne montre pas qu'il prédit le danger réel. Plusieurs limites encadrent l'interprétation.

La plus importante tient à la cible elle-même : la carte des dangers est issue d'une modélisation hydraulique qui s'appuie déjà sur le terrain. Que l'altitude la prédise bien n'a donc rien de surprenant, et je retrouve en partie une logique déjà présente dans la source.

La variable à expliquer pose un second problème. La classe 0 regroupe 81 cellules classées « non exposées » et 586 cellules situées hors de la zone cartographiée, deux informations différentes : le modèle apprend donc aussi une limite de cartographie, pas seulement un niveau de risque. Par ailleurs, je n'utilise que le Rhône. Les cours d'eau latéraux, les ouvrages de protection et la nature du sol sont ignorés, ce qui explique sans doute une partie des fausses alertes (57 contre 6 oublis).

Enfin, l'échantillon est petit (1 519 cellules, 27 blocs de test), les intervalles de confiance sont larges et les hyperparamètres n'ont pas été optimisés. Les erreurs semblent regroupées dans l'espace, mais je n'ai pas calculé d'indice de Moran ; le découpage en blocs limite ce biais sans l'éliminer.

Ce travail est donc exploratoire : il éclaire les variables qui structurent la carte des dangers, mais il ne la remplace pas et ne devrait pas guider des décisions d'aménagement. Les suites possibles sont d'ajouter les cours d'eau latéraux, de tester d'autres tailles de cellules et de blocs, et de séparer les cellules « non exposées » des cellules hors carte.

## 2.4 Données et métadonnées

Le projet complet est empaqueté dans une archive de moins de 2 Go : [télécharger nael_wartenweiler_projet.zip](https://unils-my.sharepoint.com/:u:/r/personal/nael_wartenweiler_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnael%5Fwartenweiler%5Funil%5Fch%2FDocuments%2Fnael%5Fwartenweiler%5Fprojet%2Ezip&parent=%2Fpersonal%2Fnael%5Fwartenweiler%5Funil%5Fch%2FDocuments&share=cQpE3hwEAE2JQpFxD%5FsUfPlnEgUDCPQLKzM2YIIPQ4xAMq%2DIdw). Le code et le rapport sont publiés sur le site GitHub Pages du projet : [https://naelw.github.io/portfolio/](https://naelw.github.io/portfolio/).
| Élément | Contenu |
| --- | --- |
| `Projet_Sierre.gpkg` | couches vectorielles du projet, nommées `source_`, `temp_`, `input_` et `results_` |
| `nael_wartenweiler_projet.qgz` | projet QGIS avec groupes source, temp, input, results et symbologie |
| `chaine_pretraitement_sierre.model3` | modèle graphique de la chaîne de pré-traitements |
| `notebook_maitre.ipynb` | notebook maître, exécuté, graine fixée (42) |
| `environment.yml`, `README.md` | environnement conda reproductible et mode d'emploi |
| rasters (GeoTIFF) | MNT fusionné, pente, distance au Rhône |

Les données sources sont ouvertes (swisstopo, SITValais) et référencées par leur lien et leur date de téléchargement. Les formats sont ouverts (GeoPackage, GeoTIFF, notebook Jupyter, YAML). Le système de coordonnées, les résolutions et les incertitudes sont documentés, la chaîne est automatisée et l'environnement conda est fourni, ce qui permet de refaire l'analyse. Les licences d'usage restent celles des fournisseurs.

## Annexe : schéma de la chaîne de pré-traitements

```{image} ./img/chaîne_de_géotraitements.png
:alt: Schéma de la chaîne de pré-traitements
:width: 70%
:align: center
```

*Schéma de la chaîne de pré-traitements (modèle graphique QGIS).*


