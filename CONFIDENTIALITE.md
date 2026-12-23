# Confidentialité

*Mise à jour le 23 décembre 2026, pour la version 33.*

Boucle est une application en bêta, éditée par Gabriel, en France. Pour toute question, ouvrez un message sur la [page des retours](https://github.com/Gabtheone/boucle-app/issues). Il sera public : n'y écrivez rien de personnel.

## En bref

- Aucun compte à créer, aucune publicité, aucune vente de données.
- Vos boucles et vos réglages restent sur votre téléphone.
- Désinstaller l'app efface ce qu'elle a enregistré sur le téléphone.

## Ce qui quitte votre téléphone

| Quoi | Vers qui | Pourquoi |
|---|---|---|
| Des coordonnées : votre position, un lieu, une portion de carte | Services de carte, d'itinéraire, de météo et de recherche de lieux (OpenFreeMap, OSRM, Overpass, Postpass, Photon, Open-Meteo, MET Norway, BigDataCloud, Wikimedia et les instituts cartographiques cités dans l'app) | Afficher la carte, calculer la route, trouver des lieux |
| Un identifiant aléatoire, propre à l'installation | Notre serveur, chez Supabase, à Paris | Activer les options et limiter les abus |
| Les lieux de votre boucle, sans votre nom | Notre serveur | Demander si un temps de visite conseillé existe. Ils ne sont pas enregistrés |
| Vos demandes au copilote, **seulement si vous ajoutez votre propre clé** | Google (Gemini) ou Groq, selon la clé | Obtenir la réponse. Leurs conditions s'appliquent |
| Votre trajet, **seulement si vous ajoutez une clé TomTom** | TomTom | Tenir compte du trafic |
| Ce que vous dites, quand le micro est utilisé | Le service de reconnaissance vocale de votre téléphone, souvent celui de Google | Transformer la parole en texte |

Les liens vers Google Maps, Waze ou Tripadvisor ouvrent ces services, avec leurs propres règles.

Notre serveur compte les demandes par jour. Votre adresse IP n'y est pas gardée en clair : elle est transformée en une empreinte qui change chaque jour. Comme tout hébergeur, Supabase conserve des journaux techniques pendant une durée limitée.

## Autorisations demandées

- **Position** : pour le guidage. Pendant un trajet, elle continue écran éteint, avec une notification visible.
- **Micro** : seulement quand vous parlez au copilote, ou si vous activez l'écoute du mot « Copilote ».
- **Notifications** : pour afficher le trajet en cours.

## Bientôt : les comptes

Une version à venir proposera de se connecter avec Google pour retrouver ses boucles sur plusieurs téléphones. Cette page sera mise à jour avant, et l'app expliquera ce qui est gardé au moment de se connecter.

## Vos droits

Vous pouvez demander l'accès à vos données ou leur effacement, et saisir la [CNIL](https://www.cnil.fr) en cas de désaccord.
