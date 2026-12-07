# Rapport final — Zones de danger hydrologique dans la plaine du Rhône à Sierre

Naël Wartenweiler · Géoinformatique II (UNIL) · décembre 2026

## 1. Contexte et objectifs

L'altitude, la pente et la distance au Rhône permettent de prédire assez bien si un secteur de la plaine de Sierre se trouve en zone de danger hydrologique : sur des secteurs que le modèle n'a jamais vus, une forêt aléatoire classe correctement 87 % des cellules de 100 m, contre 62 % pour un modèle qui prédirait « danger » partout.

**Contexte.** 
Les crues sont un risque naturel majeur dans la vallée du Rhône. Avec le réchauffement climatique et l'évolution des régimes hydrologiques alpins, savoir quels secteurs sont exposés est important pour l'aménagement du territoire et la prévention des risques. L'analyse est limitée à la plaine du Rhône de la commune de Sierre : les versants sont exclus, car les dangers y sont surtout liés aux torrents latéraux et non au Rhône, ce qui rendrait la variable « distance au Rhône » peu pertinente.

**Question de recherche.**  
L'altitude, la pente et la distance au Rhône permettent-elles de prédire l'appartenance d'un secteur de la plaine de Sierre à une zone de danger hydrologique ?

**Objectifs.** 
Construire un tableau d'analyse (une cellule de 100 m par ligne) à partir de géodonnées ouvertes ; ajuster un modèle de classification binaire ; l'évaluer sur des secteurs non utilisés pour l'entraînement ; analyser ses résidus ; cartographier ses prédictions et quantifier leurs incertitudes.

**Plan d'étude et visualisations.** 
Figure 1 : carte des zones de danger observées (variable à expliquer). Figure 2 : carte de la probabilité de danger et des classes prédites. Figure 3 : carte des résidus. Figure 4 : importance des variables. Les cartes comportent titre, légende, échelle, flèche du nord, sources, auteur et date.

**Hypothèses, ajustées après l'analyse des géodonnées.**

| Hypothèse | Résultat |
| --- | --- |
| 1. Les zones de basse altitude sont plus exposées | Confirmée. L'altitude est la variable la plus déterminante (importance 0,56), avec un effet de seuil : environ 85 à 90 % des cellules sous 520 m sont en zone de danger, 34 % entre 530 et 540 m, presque aucune au-dessus de 540 m. |
| 2. Les terrains à faible pente favorisent l'accumulation de l'eau | Confirmée, mais l'effet est faible (importance 0,16) : la plaine est presque plate, et la pente est en partie liée à l'altitude (corrélation de 0,43). |
| 3. La proximité du Rhône augmente la probabilité de danger | Confirmée : deuxième variable (importance 0,28), les cellules en danger sont plus proches du Rhône (distance médiane de 314 m contre 658 m). |
| 4. La combinaison des variables prédit efficacement la zone de danger | Confirmée, avec des fausses alertes : exactitude de 0,87 et AUC de 0,91 sur des blocs de test jamais vus. |

## 2. Méthodologie

Les données de toutes les couches sont en CH1903+ / LV95 (EPSG:2056) ; la chaîne de pré-traitements est réalisée dans QGIS et automatisée par un modèle graphique, la modélisation dans un notebook Python.

### 2.1 Géodonnées

| Donnée | Fournisseur | Type | Téléchargement | Date | Résolution | Rôle | Incertitude de mesure |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Limite communale (swissBOUNDARIES3D) | swisstopo | vecteur, polygones | [lien](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d#swissBOUNDARIES3D---Download) | 05.11.2026 | 1:25 000 (généralisée) | entrée : délimitation de la plaine | non documentée ; limite généralisée |
| Réseau hydrographique (swissTLM3D) | swisstopo | vecteur, lignes | [lien](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d#swissTLM3D---Download) | 05.11.2026 | 1–3 m | explicative : distance au Rhône | de l'ordre de la résolution (1–3 m) |
| Altitude (swissALTI3D, 40 tuiles) | swisstopo | raster | [lien](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d) | 05.11.2026 | 2 m | explicative : altitude et pente | ±0,3 à ±0,5 m (1 σ) sous 2 000 m ([fiche produit](https://www.swisstopo.admin.ch/dam/fr/sd-web/D6hcUzfZuiQc/swissALTI3D-ProdInfo-FR.pdf)) |
| Dangers hydrologiques du Rhône (DANAT hydrologie) | Canton du Valais (SITValais) | vecteur, polygones | [lien](https://open-data-sitvalais.hub.arcgis.com/maps/sitvalais::danat-hydrologie/about) | 06.11.2026 | carte de dangers cantonale | à expliquer : zone de danger ou non | non documentée ; résultat d'une modélisation hydraulique |
| OpenStreetMap Switzerland | swisstopo / OpenStreetMap | raster, tuiles | `https://tile.osm.ch/2056/{z}/{x}/{y}.png` | 06.11.2026 | non indiquée | habillage dans QGIS | sans objet |

Seule la couche des dangers du Rhône est utilisée ; celle des cours d'eau latéraux ne l'est pas.

### 2.2 Chaîne de pré-traitements

Le modèle graphique `chaine_pretraitement_sierre.model3` reproduit la chaîne à partir de quatre entrées : l'hydrographie, le polygone de la plaine (tracé à la main sur l'orthophoto et OpenStreetMap, puis découpé dans la limite communale), le MNT fusionné (fusion des 40 tuiles swissALTI3D) et les dangers bruts.

1. **Distance au Rhône.** Correction des géométries de la plaine ; découpage de l'hydrographie par la plaine ; extraction du Rhône (`"NAME" = 'Rhône'`) ; rastérisation (valeur 1, pixels de 2 m) ; proximité en mètres.
2. **Altitude et pente.** Découpage du MNT par la plaine ; pente en degrés.
3. **Dangers.** Découpage par la plaine ; reprojection de EPSG:3857 en EPSG:2056.
4. **Grille de points.** Points tous les 100 m sur l'étendue de la plaine, découpés par la plaine (1 521 cellules).
5. **Tableau d'analyse.** Prélèvement de l'altitude, de la pente et de la distance au point central de chaque cellule ; jointure par localisation avec les dangers ; calcul de la variable `danger` : 1 si le degré de danger est non nul, 0 si la cellule est « non exposée » (81 cellules) ou hors des zones cartographiées (586 cellules).

La chaîne couvre les trois catégories d'outils : préparation (découpage, extraction, reprojection, grille), analyse spatiale (proximité, pente) et superposition (prélèvement, jointure). Le schéma est en annexe.

### 2.3 Modèle et évaluation

Le modèle est une **forêt aléatoire** de classification (300 arbres, profondeur maximale 8, au moins 5 cellules par feuille, graine 42), choisie pour sa capacité à représenter des effets de seuil et pour l'importance relative qu'elle donne aux variables. Il est comparé à un modèle naïf qui prédirait « danger » partout. Deux cellules sans valeur du MNT (altitude de 0 m) sont écartées.

Les cellules voisines se ressemblent : la plaine est donc découpée en blocs de 500 m × 500 m et des blocs entiers sont tirés, 70 % pour l'entraînement (62 blocs, 1 049 cellules) et 30 % pour le test (27 blocs, 470 cellules). Un tirage cellule par cellule donnerait des scores trop optimistes. Les métriques sont l'exactitude, la précision, la sensibilité, le F1 et l'AUC, avec un seuil de 0,5.

## 3. Résultats

**Performance.** Sur les 470 cellules du jeu de test, jamais vues par le modèle, la forêt aléatoire bat nettement le modèle naïf (tableau 1). Elle retrouve presque toutes les zones de danger (sensibilité de 0,98). Son point faible est la précision : 57 cellules hors danger sont prédites en danger (fausses alertes), contre seulement 6 zones de danger manquées.

| Métrique (seuil 0,5) | Forêt aléatoire | IC à 95 % | Modèle naïf |
| --- | --- | --- | --- |
| Exactitude | 0,87 | 0,82 à 0,91 | 0,62 |
| Précision | 0,83 | 0,78 à 0,89 | 0,62 |
| Sensibilité | 0,98 | 0,94 à 1,00 | 1,00 |
| F1 | 0,90 | 0,87 à 0,93 | 0,77 |
| AUC | 0,91 | 0,85 à 0,96 | 0,50 |

*Tableau 1. Métriques sur le jeu de test (27 blocs). Les intervalles de confiance sont décrits au point 4.*

**Variables.** L'altitude domine (importance de 0,56), devant la distance au Rhône (0,28) et la pente (0,16) (figure 4). Les cellules en danger sont plus basses (altitude médiane de 510 m contre 541 m), plus proches du Rhône (314 m contre 658 m) et plus plates (1,4° contre 6,1°). L'effet de l'altitude est un seuil et non une relation régulière.

**Carte des prédictions (figure 2).** La probabilité de danger est la plus élevée le long du Rhône et dans le fond de la plaine, et tombe vers les bordures et les terrains plus hauts. Avec deux seuils de lecture (0,3 et 0,7), 56 % des cellules sont en « danger probable », 35 % en « hors danger probable » et 9 % en « incertain », surtout en bordure des zones de danger. La probabilité désigne l'appartenance à la zone de danger cartographiée par le canton, pas la probabilité d'une inondation.

**Résidus (figure 3).** Le résidu est la différence entre l'observation (0 ou 1) et la probabilité prédite. Il vaut en moyenne +0,14 pour les zones de danger (danger sous-estimé) et −0,31 pour les autres (fausse alerte). Les erreurs fortes sont peu nombreuses et semblent regroupées en bordure des zones de danger, ce qui n'est pas testé statistiquement. Des facteurs locaux manquent probablement au modèle : ouvrages de protection, cours d'eau latéraux, géologie.

## 4. Incertitudes

**Estimation.** Les métriques du jeu de test dépendent des 27 blocs tirés. On quantifie cette incertitude par un **intervalle de confiance à 95 % obtenu par bootstrap** : 1 000 tirages des blocs de test avec remise, avec recalcul des cinq métriques, puis centiles 2,5 et 97,5. On tire des blocs et non des cellules, car des cellules voisines se ressemblent et un tirage cellule par cellule donnerait des intervalles trop étroits ; le modèle n'est pas réentraîné, l'intervalle mesure donc l'effet du choix des secteurs de test. Résultat : l'exactitude est de 0,87 (0,82 à 0,91) et l'AUC de 0,91 (0,85 à 0,96). Même à la borne basse, l'exactitude reste bien au-dessus du modèle naïf (0,62). La précision est la métrique la moins bonne et la plus incertaine (0,83 ; 0,78 à 0,89).

On a retenu un intervalle de confiance et non un intervalle de prédiction : la question porte sur la qualité de la relation estimée. Aucun intervalle de prédiction n'est calculé cellule par cellule. La carte à trois classes de la figure 2 repère seulement les cellules où le modèle hésite (probabilité entre 0,3 et 0,7) ; les seuils sont un choix de lecture, sans garantie statistique de couverture.

**Mesure.**

- Altitude : ±0,3 à ±0,5 m (1 σ) selon swisstopo. C'est faible face à l'écart d'environ 30 m entre les altitudes médianes des deux classes, mais pas négligeable face aux seuils de quelques mètres autour de 520 à 540 m.
- Distance au Rhône : ±2 m (un pixel de 2 m), très en dessous de la grille de 100 m.
- Pente : calculée sur le MNT de 2 m puis lue au pixel central de chaque cellule de 100 m. Elle varie beaucoup à petite échelle (talus, bords de chemin) et représente mal la pente moyenne d'une cellule ; son incertitude n'est pas chiffrée.
- Dangers : résultat d'une modélisation hydraulique cantonale dont l'incertitude n'est pas documentée.

**Visualisation.** Une cellule de 100 m peut contenir à la fois un secteur de danger et un secteur hors danger. Les limites des cartes ont l'allure d'un escalier et ne sont précises qu'à environ ±50 m.

## 5. Commentaire critique

Le modèle reproduit bien la carte cantonale des dangers (exactitude de 0,87), mais cela ne prouve pas qu'il prédit le danger réel. Cinq limites encadrent l'interprétation.

- **La cible est elle-même un modèle.** La carte des dangers résulte d'une modélisation hydraulique qui utilise déjà le terrain. Que l'altitude prédise la zone de danger est donc en partie attendu : on retrouve une logique déjà présente dans la source.
- **Des « absences » hétérogènes.** La classe 0 mélange 81 cellules classées « non exposées » et 586 cellules hors de la zone cartographiée. Ce n'est pas la même information, et le modèle apprend une frontière de cartographie autant qu'un risque.
- **Un seul cours d'eau.** Seuls le Rhône et sa carte de dangers sont utilisés. Les cours d'eau latéraux, les ouvrages de protection et la nature du sol ne sont pas pris en compte, ce qui explique une partie des fausses alertes (57 contre 6 oublis).
- **Un petit échantillon.** 1 519 cellules, 27 blocs de test : les intervalles de confiance restent larges (de 0,82 à 0,91 pour l'exactitude) et un autre découpage en blocs donnerait d'autres valeurs. Le jeu de test sert à évaluer, jamais à régler le modèle, mais les hyperparamètres n'ont pas été optimisés.
- **Autocorrélation spatiale.** Les erreurs semblent regroupées, ce qui n'est pas testé (pas d'indice de Moran) ; la découpe en blocs limite le biais mais ne l'élimine pas.

**Utilisation.** Le résultat est un outil exploratoire pour comprendre quelles variables structurent la carte des dangers. Il ne remplace pas cette carte et ne doit pas servir à des décisions d'aménagement. **Pistes :** ajouter les cours d'eau latéraux, tester d'autres tailles de cellules et de blocs, et séparer les cellules « non exposées » des cellules hors carte.

## 6. Données et métadonnées

Le projet complet est empaqueté dans une archive de moins de 2 Go : \[lien OneDrive à ajouter\]. Le code et le rapport sont publiés sur le site GitHub Pages du projet : \[lien du site à ajouter\].

| Élément | Contenu |
| --- | --- |
| `Projet_Sierre.gpkg` | couches vectorielles du projet, nommées `source_`, `temp_`, `input_` et `results_` |
| `nael_wartenweiler_projet.qgz` | projet QGIS avec groupes source, temp, input, results et symbologie |
| `chaine_pretraitement_sierre.model3` | modèle graphique de la chaîne de pré-traitements |
| `notebook_maitre.ipynb` | notebook maître, exécuté, graine fixée (42) |
| `environment.yml`, `README.md` | environnement conda reproductible et mode d'emploi |
| rasters (GeoTIFF) | MNT fusionné, pente, distance au Rhône |

**Principes FAIR.** Les données sources sont ouvertes (swisstopo, SITValais) et référencées par leur lien et leur date de téléchargement (*retrouvables, accessibles*). Les formats sont ouverts : GeoPackage, GeoTIFF, notebook Jupyter, YAML (*interopérables*). Le système de coordonnées, la résolution et les incertitudes sont documentés, la chaîne est automatisée et l'environnement versionné (*réutilisables*). Les licences d'usage des données restent celles des fournisseurs.

## Annexe : schéma de la chaîne de pré-traitements

*\[Insérer ici le schéma de la chaîne (export du modèle graphique QGIS ou `Chaîne_de_géotraitements_finale.pdf`), avec pour titre la question de recherche à l'identique du point 1.\]*
