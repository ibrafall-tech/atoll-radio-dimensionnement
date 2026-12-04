# Atoll — planification radio GSM

Prise en main du logiciel de planification radio Atoll : modèles de propagation, déploiement de trois sites dans Dakar et analyse de la couverture.

## Contexte
TP Atoll, Master 2 SRT (ESP/UCAD), 2025-2026. Encadrant : Dr Mangone Fall.

## Ce qui a été fait
- **Modèles de propagation** :
  - définition, principaux modèles (dont Okumura-Hata et COST-231) ;
  - critères de choix ;
  - modèle le plus adapté au GSM 900 et au GSM 1800.
- **Notions de couverture** : couverture par émetteur, par niveau de champ, zones de recouvrement.
- **Déploiement** : un site trisectorisé sur l'ESP, puis deux autres sites configurés de la même façon.
- **Comparaison** de deux modèles de propagation, couverture descendante (DL) et montante (UL).
- **Analyse des sites** : profil radio entre émetteur et récepteur, effet des bâtiments (diffraction), impact de la hauteur d'antenne.

## Pistes d'optimisation retenues
Pour améliorer la couverture sans ajouter de quatrième site :
- **Tilt** : incliner les antennes pour éviter qu'elles ne portent trop loin et ne brouillent les cellules voisines.
- **Azimut** : orienter les secteurs vers les axes à fort trafic.
- **Puissance** : équilibrer les puissances pour placer la zone de handover là où le trafic est faible.

## Constat
La liaison montante limite presque toujours la couverture, car le mobile émet beaucoup moins fort que la station de base.

## Contenu
- `docs/` : rapport de TP (46 pages).

## Co-auteurs
Abdoul Aziz Kandji.

## Licence
Contenu rédactionnel — tous droits réservés.
