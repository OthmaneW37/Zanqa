# Cahier des charges

Version 1, 25 décembre 2026. À valider par Othmane, Rayane et Siham. Les interviews peuvent modifier les parties 2 et 4.

## 1. Le projet en bref

**Problème.** Une personne accidentée à cause d'un trou doit prouver seule que la rue était dangereuse, alors que des voisins l'avaient peut-être déjà photographiée.

**Réponse.** Zanqa scelle les photos des habitants, reconnaît celles qui montrent le même trou et prépare un dossier de preuves pour la victime.

**Cadre.** Projet d'innovation de fin d'année, Université Côte d'Azur. Le jury a accepté le signalement par photo et a demandé de développer le côté innovant.

**Ce qui est nouveau.** La réunion automatique de trois preuves, expliquée dans l'[état de l'art](1-etat-de-l-art.md).

## 2. Pour qui

| Utilisateur | Son besoin | Ce que Zanqa lui donne |
|---|---|---|
| **Victime**, d'abord à deux-roues | Montrer que le trou existait avant l'accident | L'histoire du trou et un dossier PDF |
| **Habitant** | Signaler vite, sans démarche compliquée | Une photo, un message prêt à envoyer |
| **Juriste ou assureur**, lecteur du dossier | Vérifier sans faire confiance à Zanqa | Des preuves datées, vérifiables et leurs limites écrites |

La Commune reçoit des messages mais n'utilise pas Zanqa. Le projet ne dépend d'aucun accord avec elle.

## 3. Périmètre

| Dans le projet | Hors du projet |
|---|---|
| Un quartier pilote à Casablanca | Toute la ville, d'autres villes |
| Android | iPhone |
| Dossier pour nid-de-poule, chaussée dégradée et regard sans plaque | Dossier pour fuite, éclairage, déchets ou bruit, qui restent signalables |
| Message préparé, envoyé par l'habitant | Envoi automatique aux services |
| Dégâts matériels | Blessures et documents médicaux, qui sont des données de santé |
| Préparation d'un dossier | Conseil juridique, calcul d'indemnité, action en justice |
| Interface en français | Interface en arabe et voix en darija, à étudier après les interviews |

Mesurer les délais de réparation et enquêter auprès des voisins sont des pistes abandonnées.

## 4. Fonctions

**Priorité :** **1** indispensable, **2** importante, **3** si le temps le permet. Les fonctions de priorité 1 forment la [version minimale](4-version-minimale.md).

### Sceller (Siham)

| N° | Fonction | Priorité | Acceptée quand |
|---|---|---|---|
| S1 | Prendre la photo dans l'application, jamais depuis la galerie | 1 | Aucun écran ne permet d'importer une image |
| S2 | Calculer l'empreinte, signer et enregistrer l'heure de réception | 1 | Le journal contient une ligne par photo, liée à la précédente |
| S3 | Vérifier une photo contre son sceau | 1 | 20 photos modifiées sur 20 sont repérées, 20 intactes sur 20 acceptées |
| S4 | Choisir ou confirmer le type de problème | 1 | Rien n'est enregistré sans confirmation de l'habitant |
| S5 | Proposer le type avec l'IA | 2 | Le bon type est proposé pour au moins 80 % d'un lot de 50 photos |
| S6 | Horodatage par un organisme indépendant | 3 | Le dossier contient un jeton vérifiable sans Zanqa |

### Relier (Rayane)

| N° | Fonction | Priorité | Acceptée quand |
|---|---|---|---|
| R1 | Trouver les trous proches d'une photo | 1 | La recherche tient compte de la précision du GPS |
| R2 | Comparer deux photos et décider : même trou, autre trou, doute | 1 | Chaque décision garde son score et sa raison |
| R3 | Afficher la carte et l'histoire d'un trou | 1 | Dates, photos et envois sont visibles dans l'ordre |
| R4 | Flouter visages et plaques sur le téléphone | 2 | Aucun visage ni plaque lisible sur 50 photos de test |
| R5 | Regrouper toutes les photos par recherche heuristique | 2 | Moins de faux liens que la règle des 15 mètres |
| R6 | Simuler un quartier | 3 | Les faux liens sont comptés sur au moins 1 000 photos simulées |

### Défendre (Othmane)

| N° | Fonction | Priorité | Acceptée quand |
|---|---|---|---|
| D1 | Préparer le message et enregistrer l'envoi déclaré | 1 | Le bon service est proposé pour chaque type du pilote |
| D2 | Déclarer un accident et retrouver le trou | 1 | La victime confirme le trou proposé, ou le refuse |
| D3 | Produire le dossier PDF | 1 | Chaque phrase renvoie à une photo, un envoi ou une réponse |
| D4 | Lister les pièces manquantes, dont le constat et le récépissé du gouverneur | 1 | La liste change selon les réponses |
| D5 | Agent qui interroge la victime et rédige | 2 | Aucune affirmation sans source sur 10 dossiers fictifs |
| D6 | Envoyer plus tard, au retour du réseau | 3 | Une photo prise hors réseau arrive ensuite, avec ses deux heures |

Tant que R4 ne fonctionne pas, l'équipe utilise uniquement des photos sans personne ni plaque.

## 5. Contenu du dossier PDF

1. Date, lieu et dégâts, déclarés par la victime
2. Chronologie du trou, de la première photo à l'accident
3. Photos comparées, avec score et raison du lien
4. Carte
5. Envois au service, avec les mots justes : « envoi déclaré » ou « réception prouvée »
6. Pièces présentes et manquantes
7. Rappel des étapes : constat, saisine du gouverneur pour une commune, puis tribunal
8. Limites : ce que le sceau prouve et ne prouve pas
9. Empreintes, pour vérifier les photos

**Le dossier ne contient jamais** l'identité des autres habitants, une photo classée « doute », le nom d'un coupable ou un montant d'indemnité.

## 6. Exigences générales

| Thème | Exigence |
|---|---|
| Rapidité | Photo scellée en moins de 5 secondes et dossier en moins de 30 secondes, en 4G |
| Simplicité | Une personne qui découvre l'application signale un trou en moins d'une minute, sans aide |
| Vie privée | Original gardé sur le téléphone, suppression possible du compte et des accidents, aucune donnée de santé |
| Sécurité | Échanges chiffrés, aucune clé dans le dépôt public, accident visible par la victime seule |
| Vérifiable | Chaque décision de l'IA garde son score, sa raison et la version de la méthode |
| Coût | Un plafond mensuel pour l'IA et l'hébergement, à fixer ensemble avant l'étape 1 |

## 7. Contraintes

- **Techniques :** Flutter, Kotlin, Java avec Quarkus et LangChain4j, PostgreSQL avec PostGIS.
- **Pédagogiques :** chacun touche à toutes les technologies et à toutes les matières du master.
- **Légales :** avant tout essai avec de vrais habitants, vérifier la formalité CNDP et l'envoi de photos à une IA hors du Maroc. Un juriste relit le modèle de dossier.
- **Humaines :** trois personnes, avec au moins une à Casablanca pour les photos.
- **Calendrier :** date de rendu inconnue.

## 8. Comment on saura que c'est réussi

| Question du jury | Mesure | Objectif |
|---|---|---|
| Une photo modifiée est-elle repérée ? | Photos recadrées, retouchées, réenregistrées | 100 % |
| Relie-t-on les bonnes photos ? | Part de photos liées qui montrent un autre trou | 5 % au plus, et moins qu'avec la règle des 15 mètres |
| Rate-t-on trop de liens ? | Part des vrais liens retrouvés | 60 % au moins |
| Le dossier est-il utilisable ? | Relecture de 5 dossiers fictifs par un juriste | Aucune phrase dangereuse, au moins 4 jugés utiles |
| Le besoin existe-t-il ? | [Interviews](2-interviews.md) | H1 et H2 tiennent |

Les objectifs chiffrés sont des choix de l'équipe, à revoir après le premier test. On accepte de rater des liens pour éviter les faux, car une fausse preuve nuit à la victime.

**Attention aux petits nombres.** Avec 100 liens vérifiés et aucune erreur, le vrai taux d'erreur peut encore atteindre environ 3 %. Donnez toujours le nombre de photos à côté du pourcentage.

## 9. Conditions pour continuer

| Moment | Question | Si la réponse est non |
|---|---|---|
| Après 10 trous photographiés 3 fois | Un humain reconnaît-il facilement le même trou ? | Changer la façon de prendre la photo |
| Après le premier test de l'IA | Fait-elle mieux que la règle des 15 mètres ? | L'IA propose, un humain confirme chaque lien |
| Après 9 interviews | H1 et H2 tiennent-elles ? | Revoir la promesse avant de coder « défendre » |
| Après l'avis du juriste | Le dossier peut-il servir ? | Le présenter comme un simple historique du trou |

## 10. À décider

- [ ] Date de rendu et grille d'évaluation
- [ ] Quartier pilote et personne sur place
- [ ] Juriste qui relit
- [ ] Plafond de dépenses mensuel
- [ ] Validation de ce document par les trois membres
