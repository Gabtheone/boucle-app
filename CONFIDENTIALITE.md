# Confidentialité

*Mise à jour le 24 décembre 2026, pour la version 42.*

Boucle est une application en bêta, éditée par Gabriel, en France. Pour toute question, ouvrez un message sur la [page des retours](https://github.com/Gabtheone/boucle-app/issues). Il sera public : n'y écrivez rien de personnel.

## En bref

- Aucune publicité, aucune vente de données.
- Un compte garde votre prénom, votre adresse e-mail et vos boucles, sur un serveur Supabase à Paris.
- Vous effacez tout vous-même dans Plus, Mon compte. L'effacement est immédiat. Désinstaller l'app n'efface que ce qui est sur le téléphone.

## Ce qui quitte votre téléphone

| Quoi | Vers qui | Pourquoi |
|---|---|---|
| Des coordonnées : votre position, un lieu, une portion de carte | Services de carte, d'itinéraire, de météo et de recherche de lieux (OpenFreeMap, OSRM, Overpass, Postpass, Photon, Open-Meteo, MET Norway, BigDataCloud, Wikimedia et les instituts cartographiques cités dans l'app) | Afficher la carte, calculer la route, trouver des lieux |
| Un identifiant aléatoire, propre à l'installation | Notre serveur, chez Supabase, à Paris | Activer les options et limiter les abus |
| Votre prénom, votre adresse e-mail et une empreinte de votre mot de passe, qui ne permet pas de le relire | Notre serveur | Ouvrir votre compte |
| Votre demande de connexion, **seulement si vous choisissez « Continuer avec Google »** | Google, qui transmet à notre serveur votre identifiant Google, votre prénom et votre adresse e-mail | Ouvrir votre compte sans mot de passe. Boucle n'a accès ni à vos e-mails, ni à vos contacts, ni à vos fichiers |
| Vos boucles : lieux, durées, heures, point de départ. Une position GPS de départ est arrondie à une centaine de mètres, une adresse choisie est gardée telle quelle | Notre serveur | Vous les rendre sur vos autres téléphones |
| Vos points et les votes « utile » que vous donnez | Notre serveur | Tenir votre solde et éviter les abus |
| **Seulement si vous activez le mode social** (18 ans et plus) : une position arrondie à un kilomètre environ, vos envies, le nombre et le genre de vos arrêts, votre prénom | Notre serveur et les personnes proches qui ont aussi activé ce mode | Vous rendre visibles entre vous, de 30 minutes à 4 heures. La position est effacée quand vous arrêtez, ou après la fin prévue. Vos demandes, blocages et signalements sont gardés avec votre compte |
| Vos avis, et vos temps de visite **si vous l'acceptez** | Notre serveur | Avis affichés avec votre prénom, temps de visite dans une moyenne sans votre nom |
| Une boucle que vous partagez : arrêts, notes, prénom | Notre serveur et les personnes invitées | La préparer ensemble. Ni votre adresse e-mail ni votre position en route ne sont partagées avec elles |
| Le nom de la langue choisie | Google (ML Kit) | Télécharger la traduction une fois. Les textes de l'app se traduisent ensuite sur le téléphone |
| Vos demandes au copilote, **seulement si vous ajoutez votre propre clé** | Google (Gemini) ou Groq, selon la clé | Obtenir la réponse. Leurs conditions s'appliquent |
| Votre trajet, **seulement si vous ajoutez une clé TomTom** | TomTom | Tenir compte du trafic |
| Ce que vous dites, quand le micro est utilisé | Le service de reconnaissance vocale de votre téléphone, souvent celui de Google | Transformer la parole en texte |

Les liens vers Google Maps, Waze ou Tripadvisor ouvrent ces services, avec leurs propres règles.

Notre serveur compte les demandes par jour. Votre adresse IP n'y est pas gardée en clair : elle est transformée en une empreinte qui change chaque jour. Comme tout hébergeur, Supabase conserve des journaux techniques pendant une durée limitée.

## Autorisations demandées

- **Position** : pour le guidage. Pendant un trajet, elle continue écran éteint, avec une notification visible.
- **Micro** : seulement quand vous parlez au copilote, ou si vous activez l'écoute du mot « Copilote ».
- **Notifications** : pour afficher le trajet en cours.

## Vos droits

Dans Plus, Mon compte, vous pouvez télécharger vos données, corriger votre prénom, retirer votre accord au partage des temps de visite ou tout effacer. Vous pouvez aussi saisir la [CNIL](https://www.cnil.fr) en cas de désaccord.
