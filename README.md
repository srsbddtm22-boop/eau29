# Eau 29 — la carte de l'eau du Finistère

Carte de l'eau du département du Finistère (29), produite avec le programme libre
[secheresse22-code](https://github.com/p-philippe/secheresse22-code) (auteur : p-philippe, licence EUPL-1.2).

## Contenu de la carte

- Pluie tombée (jour, 12 mois) et pluie prévue à 4 jours
- Humidité des sols
- Rivières : débits du jour, à 30 jours et à 12 mois, seuils de sécheresse de Bretagne
- Nappes : niveaux du jour, à 30 jours et à 12 mois, perspective à 3 mois
- Restrictions d'eau (source VigiEau)

Couverture : 277 communes, 377 stations de rivières et de nappes.

## Date

Carte figée au **24 décembre 2026**. Pour l'actualiser, relancer
`python pipeline/construire.py --maj --departement 29` dans le programme secheresse22-code,
puis remplacer les fichiers du site.

## Sources des données

Météo-France (SIM2, ARPEGE), Hub'Eau / eaufrance.fr (hydrométrie, piézométrie, ONDE),
DREAL Bretagne (hydrologie-bretagne.fr), VigiEau, geo.api.gouv.fr, IGN, BD Topage.
Les données gardent la licence de leurs producteurs (voir `AVIS_DE_LICENCE.md` dans le programme).

## Consultation

Ouvrir `index.html` à la racine dans un navigateur, ou servir ce dossier avec n'importe quel
hébergement statique. Pour les restrictions d'eau en vigueur, seul l'arrêté du préfet fait foi :
[vigieau.gouv.fr](https://vigieau.gouv.fr).
