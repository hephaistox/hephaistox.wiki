# Licences de l'écosystème Automaton

_Mise à jour : 2026-12-08._

Principe : une **brique d'infra** doit accorder au moins autant de droits que ce qui l'embarque ; les **composants d'optimisation** portent la valeur commerciale ; les **applications** sont des produits finis fermés.

## Grille

| Projet | Rôle | Licence |
| --- | --- | --- |
| auto-build | Infra partagée (outil de construction) | EPL-2.0 |
| auto-core | Infra partagée | EPL-2.0 |
| auto-web | Infra partagée | EPL-2.0 |
| auto-opti | Composant d'optimisation (valeur commerciale) | Double licence : AGPL-3.0 + commerciale |
| auto-js (JobShop) | Composant d'optimisation | Double licence : AGPL-3.0 + commerciale |
| auto-sim | Composant d'optimisation | Double licence : AGPL-3.0 + commerciale |
| landing | Application | Propriétaire (tous droits réservés) |
| box63 | Application | Propriétaire (tous droits réservés) |
| escaliers-blues | Application | Propriétaire (tous droits réservés) |
| himalaya | Application | Propriétaire (tous droits réservés) |
| agora | Plateforme (à monétiser) | Propriétaire (tous droits réservés) |

## Notes

- **EPL-2.0** : activer l'option « Secondary License » GPL/AGPL pour la compatibilité avec les composants d'optimisation en AGPL (notice à faire valider par un juriste).
- **Double licence** : volet ouvert AGPL-3.0 (dissuasif pour un usage fermé) + licence commerciale payante (`COMMERCIAL.md`, à finaliser avec un juriste).
- **Applications** : dépôts publics pour la seule transparence ; la publication n'accorde aucune licence.
- **Re-licenciement** : seul détenteur des droits (aucun contributeur humain extérieur), donc libre ; les versions déjà publiées restent sous leur ancienne licence.
- Chaque changement est proposé par PR, non fusionné tant qu'il n'est pas validé.
