# Version minimale pour la soutenance

**Une seule histoire doit marcher du début à la fin :** deux personnes photographient le même nid-de-poule, une troisième déclare un accident, et le dossier PDF sort avec les deux photos.

Tout ce qui ne sert pas cette histoire attend.

## Ce qui doit marcher

| | Le jour J, on montre | Fonctions | Responsable |
|---|---|---|---|
| 1 | Une photo prise en direct et scellée | S1, S2, S4 | Siham |
| 2 | Une copie modifiée, refusée par la vérification | S3 | Siham |
| 3 | Deux photos de téléphones différents reliées au même trou | R1, R2 | Rayane |
| 4 | Un trou voisin qui se ressemble, laissé à part | R2 | Rayane |
| 5 | La carte et l'histoire du trou | R3 | Rayane |
| 6 | Le message au service et l'envoi déclaré | D1 | Othmane |
| 7 | « J'ai eu un accident », le trou retrouvé et le PDF | D2, D3, D4 | Othmane |

Les numéros renvoient au [cahier des charges](3-cahier-des-charges.md).

**Un seul type de problème :** le nid-de-poule. Le regard sans plaque dépend d'un autre organisme que la Commune, donc d'un autre parcours.

## Ce qu'on simplifie

| Prévu dans le projet | Dans la version minimale |
|---|---|
| L'IA propose le type | L'habitant choisit dans une liste |
| Floutage sur le téléphone | Photos sans personne ni plaque, vérifiées à la main |
| Regroupement de toutes les photos | Comparaison de la photo avec les trous proches |
| Agent qui interroge la victime | Formulaire court, puis PDF à partir d'un modèle |
| Comptes d'utilisateurs | Trois comptes de démonstration |
| Mise en ligne publique | Un serveur de test, réservé à l'équipe |

L'agent et le floutage sont les **deux premiers ajouts** ensuite. L'agent montre LangChain4j. Le floutage est obligatoire avant tout essai avec de vrais habitants.

## Chacun touche à tout, même ici

| | Flutter | Kotlin | Java | IA |
|---|---|---|---|---|
| **Siham** | Écran « Signaler » | Caméra et signature | Sceau et journal | Photos truquées pour tester le sceau |
| **Rayane** | Carte et histoire | Lecture de la position et de sa précision | Recherche des trous proches | Comparaison de deux photos |
| **Othmane** | « Prévenir » et « J'ai eu un accident » | Conservation de l'original | Envois et PDF | Mesure des faux liens |

## La démonstration, en 5 minutes

Les personnages et l'accident sont fictifs, et on le dit au jury. Les photos du trou sont réelles, prises à l'avance.

1. **30 s, le problème.** Karim a cassé sa roue. Il doit prouver que le trou était là avant.
2. **1 min, sceller.** On photographie un objet dans la salle, l'application le scelle. On retouche une copie : elle est refusée.
3. **1 min 30, relier.** Les photos de Salma et Youssef se rejoignent. Le trou voisin reste à part, et on explique pourquoi.
4. **1 min 30, défendre.** Karim déclare son accident. Le PDF s'ouvre : chronologie, photos, envoi déclaré, pièces manquantes.
5. **30 s, la preuve.** Un seul chiffre : les faux liens de Zanqa face à la règle des 15 mètres, avec le nombre de photos.

**Plan B :** une vidéo de la démonstration complète, un PDF déjà généré et l'application installée sur deux téléphones. Tout doit pouvoir se montrer sans réseau.

## L'ordre de travail

1. **Vérifier l'idée avant de coder l'application.** Photographier 10 trous, 3 fois chacun, avec 3 téléphones, plus 5 trous voisins qui se ressemblent. Tester la comparaison sur ces photos.
2. **Relier les trois parties avec de fausses réponses.** L'histoire se déroule de bout en bout, même vide.
3. **Remplacer chaque fausse réponse par la vraie fonction.**
4. **Geler les fonctions** une semaine avant la soutenance. Ensuite, on corrige et on répète.

En parallèle, dès maintenant : les [9 interviews](2-interviews.md) et la recherche d'un juriste.

## La version minimale est prête quand

- [ ] L'histoire complète se déroule trois fois de suite sans erreur, sur deux téléphones Android
- [ ] Les photos truquées sont toutes refusées
- [ ] Les faux liens sont mesurés sur les photos réelles, avec leur nombre
- [ ] Le PDF ne contient aucune phrase sans source
- [ ] Une personne extérieure comprend le PDF sans explication
- [ ] Chaque membre peut présenter les trois parties
- [ ] La vidéo de secours est enregistrée
