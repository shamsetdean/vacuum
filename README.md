<div align="center">

<img src="assets/readme-banner.svg" alt="UFindGo - Trouvez une place" width="100%" />

<p>
  <a href="https://vacuum-drab.vercel.app"><img src="https://img.shields.io/badge/Ouvrir-UFindGo-2c5cc5?style=flat-square" alt="Ouvrir UFindGo" /></a>
  <a href="https://shamsetdean.github.io/ufindgo-presentation/"><img src="https://img.shields.io/badge/Pr%C3%A9sentation-voir_la_page-0f1c2e?style=flat-square" alt="Page de présentation" /></a>
  <img src="https://img.shields.io/badge/Compte-aucun-0f1c2e?style=flat-square" alt="Compte aucun" />
  <img src="https://img.shields.io/badge/Statut-b%C3%AAta-b7791f?style=flat-square" alt="Statut bêta" />
</p>

**Trouvez une place. Aidez les autres.**

</div>

> **Projet en cours de développement** — fonctionnalités incomplètes, comportement susceptible de changer. Usage en production déconseillé. Voir [DISCLAIMER.md](./DISCLAIMER.md).

## Présentation

On tourne, on cherche, on tourne encore, alors qu'une place se libère à deux rues de là. UFindGo fait de chaque passant un éclaireur : celui qui voit une place libre la signale d'un geste, et elle s'allume sur la carte de tous ceux qui cherchent autour.

Carte collaborative en temps réel, gratuite, sans compte et sans publicité.

## Fonctionnalités

- **Le geste** : un appui sur le bouton vert, et la zone de la place s'allume chez ceux qui cherchent autour, pendant cinq minutes.
- **Autour de vous** : 15 catégories de lieux utiles (pharmacies, distributeurs, toilettes, bornes électriques...), avec la distance à pied et l'itinéraire.
- **Réalité augmentée** : la caméra superpose à la rue les places signalées et les lieux choisis, avec un guidage vocal.
- **Sécurité** : réservé aux passagers et aux personnes à l'arrêt, avec une alerte au-delà de 20 km/h.

## Vos données

- Un identifiant tiré au hasard, sans lien avec votre identité.
- La position n'est partagée qu'au moment d'un signalement, arrondie à environ 11 m, et effacée du serveur sous 24 heures au plus tard.
- Un mode local, sans aucun partage, et un bouton pour effacer toutes les données.
- Les signalements partagés transitent par Google Firebase. L'adresse, les lieux proches et les itinéraires proviennent des services ouverts d'OpenStreetMap.

## Technologies

HTML · CSS · JavaScript · Firebase · Leaflet · MapLibre · OpenStreetMap · Vercel

## Licence

© 2026 Anthropotech Lab — Tous droits réservés. Voir [LICENSE](LICENSE) et [DISCLAIMER.md](DISCLAIMER.md).

---

<p align="center"><sub>Un projet <a href="https://shamsetdean.github.io/anthropotechlab/">Anthropotech Lab</a> · Si UFindGo vous plaît, une étoile sur ce dépôt aide à le faire connaître.</sub></p>
