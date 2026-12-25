# État de l'art : articles, brevets et droit

Recherche du 25 décembre 2026. Elle complète la première étude des applications existantes.

## Ce qu'il faut retenir

1. **Aucune des trois preuves n'est nouvelle prise seule.** Relier des photos d'un même défaut, sceller une photo et chercher d'anciens signalements existent déjà.
2. **Nous n'avons trouvé aucun outil qui réunit les trois** pour préparer le dossier d'une victime.
3. **Le plus difficile reste ouvert.** Les travaux trouvés suivent un défaut avec un équipement contrôlé, ou regroupent des signalements par position. Nous n'avons pas trouvé de mesure publiée sur des photos prises par des inconnus avec des téléphones différents.
4. **Le droit marocain impose une étape avant le tribunal**, absente de notre première version : saisir le gouverneur (loi 113-14, article 267). Le dossier Zanqa doit la prévoir.

### La phrase à défendre devant le jury

> Zanqa réunit automatiquement trois preuves, le même trou, la bonne date et l'envoi au service, dans un dossier utilisable par la victime. Nous n'avons pas trouvé d'équivalent, et nous mesurons nous-mêmes la partie la plus fragile : relier des photos prises par des personnes différentes.

N'écrivez pas « premier au monde » ni « personne ne le fait ». Écrivez « nous n'avons pas trouvé », avec la date et les limites de la recherche, en bas de cette page.

## Articles scientifiques

| Travail | Ce qu'il montre | Conséquence pour Zanqa |
|---|---|---|
| [Pan et al., 2023](https://www.sciencedirect.com/science/article/pii/S1093968726025764), suivi des dégradations de chaussée | 30 passages sur des trajets fixes en 5 mois. Quatre filtres : GPS, type, position relative, image. Dans son meilleur cas rapporté (filtre GPS de 3 m, sans salissures), le bon défaut est en tête dans 79,71 % des cas et dans les trois premiers dans 88,73 %. | C'est notre point de comparaison. Même avec un matériel contrôlé, environ 1 association sur 5 est fausse au premier rang : la décision « doute » est indispensable. |
| [CiviTrace AI, décembre 2026](https://arxiv.org/abs/2612.30111) | Application web et Android de signalement. Empreinte SHA-256 et empreinte perceptuelle pour les copies, SIFT et RANSAC pour les images d'un même problème, score de confiance. | **Le plus proche côté technique.** Le résumé ne donne aucun taux de réussite pour « même problème » et ne parle pas de victimes. SIFT et RANSAC sont une bonne première méthode à essayer. |
| [Budde et al., 2014](https://eudl.eu/doi/10.4108/icst.urb-iot.2014.257282), signalements en double | Regroupement par lieu et date, testé sur deux jeux de données réels, meilleur que les méthodes comparées. | Regrouper les signalements d'habitants est connu depuis plus de dix ans. Ce n'est pas notre nouveauté. |
| [Xue et al., 2026](https://www.researchgate.net/publication/402068230_Self-Supervised_Adaptation_of_Dense_Pavement_Image_Matching_for_Long-Term_Road_Monitoring_under_Challenging_Visual_Conditions), appariement d'images de chaussée | Le titre annonce un suivi à long terme dans des conditions visuelles difficiles. | À lire en entier via la bibliothèque de l'université : seule la notice a pu être consultée. |

## Brevets

Le statut vient des bases en ligne. Ce n'est pas une analyse juridique de liberté d'exploitation.

| Brevet | Ce qu'il couvre | Différence avec Zanqa |
|---|---|---|
| [IN202641143025A](https://eureka.patsnap.com/patent/IN202641143025A), Inde, demande publiée le 4 décembre 2026 | Plateforme citoyenne. Compare lieu, texte, catégorie et image pour trouver les doublons. Un administrateur confirme. | **Le plus proche sur « le même trou ».** Pas de sceau ni de dossier pour une victime dans la page lue. |
| [IN202641142692A](https://eureka.patsnap.com/patent/IN202641142692A), Inde, demande publiée le 4 décembre 2026 | Regroupe par position les détections d'un même défaut, avec un journal où l'on ne fait qu'ajouter. | Sert à noter l'état des routes. Pas de comparaison visuelle décrite, pas de victime. |
| [US9300678B1](https://patents.google.com/patent/US9300678B1/en), Truepic, accordé en 2016, indiqué actif | Photo prise dans une application contrôlée, puis authentifiée, datée et localisée par un serveur. | **Le plus proche sur le sceau.** Notre sceau n'est donc pas une nouveauté. À faire vérifier avant tout lancement commercial aux États-Unis. |
| [WO2010097708A2](https://patents.google.com/patent/WO2010097708A2/en), Picosmos, 2010, indiqué abandonné | Petit appareil qui signe et date des preuves pour un dossier d'assurance. | Preuves de la victime seulement, pas celles des autres. |
| [US20030212567A1](https://patents.google.com/patent/US20030212567A1/en), 2003, indiqué abandonné | Retrouve les images prises par d'autres véhicules autour d'un accident. | L'idée d'utiliser les images des autres est ancienne. Ici, il s'agit de vidéos récentes, pas de l'histoire d'un défaut. |
| [US20240028950A1](https://patents.google.com/patent/US20240028950A1/en), Conduent, 2024, en cours | Détecte et note les dégâts de chaussée dans une vidéo. | Évite les doublons dans une seule vidéo, pas entre personnes. |

## Ce que chaque preuve doit aux autres

| Preuve | Existe déjà | Ce que Zanqa ajoute |
|---|---|---|
| Le même trou | CiviTrace AI, IN202641143025A, Pan et al. | Une mesure publiée des **faux liens** entre photos d'inconnus, et le refus en cas de doute |
| La bonne date | Truepic | Rien de nouveau : une technique connue, bien appliquée |
| Le service averti | [Fixtyer](https://fixtyer.co.uk/guides/how-to-claim-for-pothole-damage), qui cherche d'anciens signalements pour un dossier à 35 £ | Le lien entre l'envoi, la photo scellée et le trou reconnu |
| Les trois ensemble, pour une victime au Maroc | Rien trouvé | **La contribution du projet** |

## Un signalement numérique peut-il compter en justice ?

**À New York, oui, dans un cas précis.** Le 17 décembre 2024, dans [Calabrese v. City of Albany](https://caselaw.findlaw.com/court/ny-court-of-appeals/116770556.html), la plus haute cour de l'État a jugé que des signalements écrits sur l'application SeeClickFix pouvaient valoir notification écrite à la ville. La victime était à moto. Les plaintes reçues par téléphone puis saisies par la ville ne comptaient pas.

Cette décision ne s'applique pas au Maroc. Elle montre au jury que l'idée est sérieuse, et pourquoi la trace écrite de l'envoi compte autant que la photo.

## Ce que dit le droit marocain

Ces points viennent des textes publiés par le ministère de la Justice, sauf mention contraire. **Un juriste doit les relire.**

| Sujet | Règle | Effet sur Zanqa |
|---|---|---|
| Responsabilité | L'État et les municipalités répondent des dommages causés directement par le fonctionnement de leurs administrations et par les fautes de service de leurs agents ([Code des obligations et des contrats](https://adala.justice.gov.ma/api/uploads/2024/02/28/Code%20des%20Obligations%20et%20des%20Contrats_compressed-1709126934943.pdf), art. 79) | Le dossier parle de faits, il ne désigne pas un coupable |
| Étape avant le tribunal | Pour demander réparation à une commune, il faut d'abord saisir le gouverneur, sinon l'action est irrecevable. Il a 30 jours à partir du récépissé ([loi 113-14](https://adala.justice.gov.ma/api/uploads/2025/11/21/loi%20relative%20aux%20communes-1763719420523.pdf), art. 267) | **À ajouter au dossier :** rappel de l'étape et case « récépissé du gouverneur » |
| Délai pour agir | L'action pour un délit ou quasi-délit se prescrit par trois ans après connaissance du dommage et du responsable, quinze ans au plus (Code des obligations et des contrats, art. 106) | Afficher la date de l'accident et conseiller d'agir vite. Le délai exact face à une commune est à confirmer. |
| Preuve numérique | Un écrit électronique vaut un écrit papier si son auteur est identifiable et son intégrité garantie ([loi 53-05](https://adala.justice.gov.ma/api/uploads/2024/03/26/%C3%89change%20%C3%A9lectronique%20des%20donn%C3%A9es%20juridiques-1711452342909.pdf), art. 417-1) | Justifie l'empreinte et la signature. L'application de cet article à une photo est une question pour le juriste. |
| Heure indépendante | Barid Al-Maghrib est agréé pour l'horodatage qualifié depuis 2026 ([Hespress](https://fr.hespress.com/467976-barid-al-maghrib-devient-le-premier-operateur-national-agree-en-horodatage-qualifie.html)) | Un fournisseur marocain existe pour l'amélioration prévue. Prix et accès inconnus. |
| Constat | Un avocat conseille de faire constater les faits par la police, la gendarmerie ou un huissier ([Le360, 2022](https://fr.le360.ma/societe/nids-de-poule-comment-se-faire-indemniser-en-cas-daccident-et-par-qui-272558/)) | Première chose que l'agent rappelle à la victime |

**Des victimes obtiennent réparation.** Un tribunal administratif a accordé 80 000 DH à un conducteur tombé dans un trou sur la RN16 le 1er janvier 2024 ([Al3omk, mars 2026](https://al3omk.com/1146011.html)). Le tribunal s'est appuyé sur une expertise. La route relevait de l'État, pas d'une commune.

**Un avis contraire à connaître :** selon un avocat cité par [Le360 en 2023](https://fr.le360.ma/societe/dites-je-peux-porter-plainte-contre-ma-ville_YJI5AXBLPJHEJPVCYN3FSVPH6E/), les frais de procédure dépasseraient probablement les indemnités. C'est un risque direct pour le projet : les interviews doivent le tester.

### Vie privée

La [loi 09-08](https://adala.justice.gov.ma/api/uploads/2024/04/30/Protection%20des%20personnes%20physiques-1714464099884.pdf) distingue plusieurs cas :

- **Blessures et certificats médicaux :** les données de santé sont sensibles et demandent en principe une autorisation de la CNDP (art. 12 et 21). La première version n'en stocke donc aucune.
- **Position et photos :** sans donnée sensible, une déclaration préalable est la règle.
- **IA hébergée hors du Maroc :** le transfert est encadré (art. 43 et 44). La CNDP a un formulaire dédié, le F-118, dans sa [procédure](https://www.cndp.ma/wp-content/uploads/2025/07/CNDP_Procedure-de-Notification-des-traitements_20250724.pdf).

## Le problème en chiffres

Au Maroc, le [bilan 2025 de la NARSA](https://www.narsa.ma/sites/default/files/2026-09/Bilan%20des%20accidents%20de%20la%20circulation%20routi%C3%A8re%202025.pdf) compte 4 786 tués, dont 2 154 usagers de deux ou trois-roues motorisés, soit environ 45 %. La région Casablanca-Settat compte 1 113 tués.

**Ces chiffres couvrent toutes les causes.** Nous n'avons pas trouvé la part due à l'état de la chaussée. Ne laissez jamais entendre au jury que ces décès viennent des nids-de-poule.

## Limites de la recherche

- Recherche web en français, anglais et arabe, avec les pages Google Patents et PatSnap trouvées. Espacenet, Google Scholar et la base marocaine de l'OMPIC n'ont pas été interrogés directement.
- Plusieurs brevets ont été lus en partie, sans analyse complète des revendications.
- Pour CiviTrace AI, seul le résumé a pu être relu ce jour.
- Une demande de brevet reste en général secrète pendant 18 mois : des demandes récentes peuvent nous échapper.

**À faire par l'équipe, environ une heure :** chercher sur [Google Scholar](https://scholar.google.com), [Espacenet](https://worldwide.espacenet.com) et [l'OMPIC](https://www.ompic.ma) les mots `pothole image matching`, `road defect re-identification`, `crowdsourced evidence liability` et `nid-de-poule preuve`.
