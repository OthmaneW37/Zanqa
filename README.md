# Zanqa

**Zanqa te défend.** Les Casablancais photographient les problèmes de leur rue. Si quelqu'un y a un accident, Zanqa retrouve les photos du même trou prises par d'autres habitants et prépare un dossier de preuves pour la victime.

> Aujourd'hui, une victime doit prouver seule que la rue était dangereuse. Avec Zanqa, tout le quartier l'a déjà prouvé avant l'accident.

Projet d'innovation de fin d'année, Université Côte d'Azur, par Othmane, Rayane et Siham.

> **État du projet :** conception. Ce dépôt contient le cadrage, l'architecture et la répartition du travail. Le code de l'application n'est pas encore écrit.

## Comprendre et cadrer

| Document | À quoi il sert | État |
|---|---|---|
| [1. État de l'art](docs/1-etat-de-l-art.md) | Articles, brevets et droit : ce qui existe, ce qui est nouveau | Fait, à compléter dans Google Scholar et Espacenet |
| [2. Interviews](docs/2-interviews.md) | Guide, questions et [grille](docs/grille-interviews.csv) | Guide prêt, 9 entretiens à mener |
| [3. Cahier des charges](docs/3-cahier-des-charges.md) | Utilisateurs, fonctions, limites, critères de réussite | À valider à trois |
| [4. Version minimale](docs/4-version-minimale.md) | Ce qui doit marcher le jour de la soutenance | À valider à trois |

## Sommaire

- [Comprendre et cadrer](#comprendre-et-cadrer)
- [Un exemple](#un-exemple)
- [Ce qui rend Zanqa différent](#ce-qui-rend-zanqa-différent)
- [De la photo au dossier](#de-la-photo-au-dossier)
- [Architecture](#architecture)
- [Données](#données)
- [Appels de l'API](#appels-de-lapi)
- [Types de problèmes](#types-de-problèmes)
- [Répartition du travail](#répartition-du-travail)
- [Étapes](#étapes)
- [Travailler à trois sur le dépôt](#travailler-à-trois-sur-le-dépôt)
- [À trancher](#à-trancher)

## Un exemple

Personnages et dates fictifs.

1. **3 mars :** Salma photographie un trou à Maârif. Zanqa scelle la photo et l'aide à prévenir la Commune.
2. **21 mars :** Youssef photographie le même trou. L'IA le reconnaît et relie les deux photos.
3. **12 avril :** Karim y casse sa roue à moto et prend une photo.
4. **Ensuite :** Zanqa lui indique que ce trou est connu depuis 40 jours, photographié par 2 habitants, avec 1 envoi déclaré à la Commune. Il prépare son dossier PDF : chronologie, photos comparées, carte, trace de l'envoi et pièces manquantes.

## Ce qui rend Zanqa différent

Signaler un problème en photo existe déjà, y compris à Casablanca. Chercher d'anciens signalements pour une victime existe aussi, par exemple avec [Fixtyer](https://fixtyer.co.uk/guides/how-to-claim-for-pothole-damage) au Royaume-Uni. Ce que nous voulons apporter, c'est la preuve elle-même. Nous n'avons trouvé aucun outil qui réunit ces trois éléments automatiquement :

1. **C'est le même trou.** L'IA compare des photos prises par des personnes différentes.
2. **La date est fiable.** Chaque photo est scellée dès la prise de vue.
3. **Le service a été averti.** Zanqa garde la trace de l'envoi.

Prises une par une, ces preuves existent déjà ailleurs. C'est leur réunion pour une victime que nous défendons : voir l'[état de l'art](docs/1-etat-de-l-art.md).

### Ce que le sceau prouve, et ce qu'il ne prouve pas

- **Il prouve** que la photo n'a pas changé depuis son scellement et qu'elle existait au plus tard à l'heure de réception.
- **Il ne prouve pas** que la scène est vraie. L'heure et la position du téléphone peuvent être faussées, et on peut photographier un écran.
- **Sans réseau,** la photo est signée tout de suite, mais seule l'heure de réception est sûre. Le dossier affiche donc les deux heures séparément.
- **Zanqa pourrait être soupçonné de modifier son propre journal.** Un horodatage par un organisme indépendant répondrait à cette objection. C'est une amélioration prévue, pas un élément de la première version.

Zanqa prépare un dossier. Il ne donne pas de conseil juridique, ne remplace pas un constat et ne promet aucune indemnisation. La partie juridique doit encore être relue par un juriste.

## De la photo au dossier

1. **Prendre la photo.** Elle se prend dans l'application, jamais depuis la galerie. Le téléphone calcule l'empreinte de l'original, floute une copie, puis signe les deux empreintes ensemble.
2. **Sceller.** Le serveur reçoit la copie floutée et les empreintes, ajoute l'heure de réception et les inscrit dans un journal où rien ne s'efface.
3. **Reconnaître.** L'IA propose un type et l'habitant confirme toujours : au premier test, elle a trouvé la catégorie attendue pour 9 photos sur 13.
4. **Prévenir.** Zanqa prépare le message. L'habitant l'envoie lui-même et peut ajouter une preuve, comme le numéro de réclamation.
5. **Relier.** Zanqa cherche les photos proches, l'IA compare le trou et le décor, puis le regroupement décide. En cas de doute, la photo reste à part.
6. **Défendre.** La victime déclare un accident. L'agent lui demande ce qui manque, retrouve l'histoire du trou et prépare le PDF, qu'elle relit avant de s'en servir. Le PDF rappelle aussi les étapes à suivre, dont la saisine du gouverneur avant toute action contre une commune.

## Architecture

```mermaid
flowchart TB
    subgraph app["Application Flutter (Android)"]
        e1["Signaler<br/>Siham"]
        e2["Carte et histoire du trou<br/>Rayane"]
        e3["Prévenir, J'ai eu un accident<br/>Othmane"]
        k["Modules Kotlin<br/>caméra et signature, floutage,<br/>coffre pour l'original"]
    end
    subgraph api["API Java (Quarkus, LangChain4j)"]
        a1["sceller/"]
        a2["relier/"]
        a3["defendre/"]
    end
    ia["Modèle d'IA<br/>photos et agent"]
    db[("PostgreSQL + PostGIS")]
    st[("Photos floutées<br/>stockage privé")]

    app -->|"copie floutée et empreintes"| api
    api -->|"sceau, histoire du trou, dossier PDF"| app
    api <--> ia
    api <--> db
    api <--> st
```

Il y a une seule application et une seule API. Le code est rangé par fonction : `sceller/`, `relier/` et `defendre/`. Chaque fonction écrit seulement dans ses propres tables et lit celles des autres.

| Partie | Technologie | Pourquoi |
|---|---|---|
| Application | Flutter | Un seul code pour l'application et la carte publique sur le web |
| Fonctions du téléphone | Kotlin, intégré dans Flutter | Caméra, signature de la photo et conservation de l'original demandent un accès direct au téléphone |
| IA sur le téléphone | LiteRT | Visages et plaques sont floutés avant que la photo parte |
| API et agents | Java, Quarkus, LangChain4j | Les images partent vers le modèle depuis le même code |
| Données | PostgreSQL avec PostGIS, photos en stockage privé | Recherche des trous proches et des limites d'arrondissement |

Les modules Kotlin ne fonctionnent que sur Android : le pilote se fait donc sur Android.

### Organisation prévue du dépôt

Sauf `docs/`, ces dossiers n'existent pas encore. Ils seront créés à l'étape 1.

```text
app/              Application Flutter
  lib/            Écrans : sceller/, relier/, defendre/
  android/        Modules Kotlin
api/              API Java : sceller/, relier/, defendre/
docs/             Cadrage du projet (existe déjà)
reconnaissance/   Consignes de l'IA et tests sur photos
routage/          Quel service traite quel problème à Casablanca
```

## Données

| Table | Contenu principal | Règle | Créée par |
|---|---|---|---|
| `signalement` | habitant, type confirmé, gravité, position et sa précision, arrondissement | L'identité de l'habitant n'apparaît jamais dans un dossier | Siham |
| `photo` | copie floutée, empreintes de l'original et de la copie, signature, heure du téléphone, heure de réception | L'original ne quitte pas le téléphone | Siham |
| `journal` | empreinte, date, empreinte de la ligne précédente | On ajoute, on ne modifie jamais | Siham |
| `trou` | position estimée, type, première et dernière photo, état | Un trou réparé est clos ; s'il revient, c'est un nouveau trou | Rayane |
| `lien` | photo, trou, score, décision, raison, version de la méthode | Trois décisions : même trou, autre trou, doute | Rayane |
| `envoi` | signalement, service, canal, date, état, justificatif | Trois états : préparé, envoi déclaré, réception prouvée | Othmane |
| `accident` | victime, date, position, photos, réponses à l'agent | Privé, supprimable par la victime | Othmane |
| `dossier` | accident, preuves retenues, version, empreinte du PDF | Figé : un ajout crée une nouvelle version | Othmane |

Trois règles protègent la victime :

- **Le doute reste dehors.** Une photo classée « doute » n'entre pas dans le dossier, car une fausse preuve est pire qu'une preuve absente.
- **Les mots suivent les faits.** Sans accusé de réception, le dossier écrit « envoi déclaré », jamais « service prévenu ».
- **L'agent n'invente rien.** Chaque phrase du dossier renvoie à une photo, un envoi ou une réponse de la victime.

## Appels de l'API

| Appel | Rôle | Construit par |
|---|---|---|
| `POST /photos` | Reçoit la copie floutée et les empreintes, rend le sceau | Siham |
| `POST /photos/{id}/analyse` | Propose type, gravité, confiance et question | Siham |
| `POST /signalements` | Crée le signalement confirmé par l'habitant | Siham |
| `GET /photos/{id}/verification` | Dit si la photo correspond encore à son sceau | Siham |
| `GET /trous` | Trous visibles dans une zone de la carte | Rayane |
| `GET /trous/{id}` | Histoire du trou : photos, dates, scores | Rayane |
| `POST /photos/{id}/liens` | Compare la photo aux trous proches et la rattache | Rayane |
| `POST /signalements/{id}/envois` | Rend le service et le message, puis enregistre l'envoi | Othmane |
| `POST /accidents` | Déclare un accident et cherche le trou | Othmane |
| `POST /accidents/{id}/messages` | Dialogue avec l'agent sur les pièces manquantes | Othmane |
| `POST /accidents/{id}/dossiers` | Crée une version figée du PDF | Othmane |

## Types de problèmes

Le pilote se limite aux défauts qui causent des accidents : nid-de-poule, chaussée dégradée et regard sans plaque. Les autres types restent signalables, sans dossier.

| Type reconnu sur la photo | Entrée du tableau des services |
|---|---|
| `nid_de_poule`, `chaussee_degradee` | `voirie` |
| `fuite_eau` | `fuite_eau` |
| `assainissement` (dont le regard sans plaque) | `assainissement` |
| `eclairage_public` | `eclairage_public` |
| `dechets` | `dechets`, ou `encombrants_gravats` si l'habitant le précise |
| `autre_nuisance` | `domaine_public`, `espaces_verts` ou `autre`, au choix de l'habitant |

## Répartition du travail

Chacun construit une fonction complète, en Flutter, Kotlin et Java, et a une tâche dans chaque matière du master.

- **Siham, sceller :** de la prise de vue à une photo datée, dont toute modification se voit.
- **Rayane, relier :** des photos de plusieurs personnes à l'histoire d'un seul et même trou.
- **Othmane, défendre :** de l'envoi au service jusqu'au dossier PDF de la victime.

| Matière | Siham : sceller | Rayane : relier | Othmane : défendre |
|---|---|---|---|
| **Flutter avec IA** | Écran « Signaler » | Carte et histoire du trou | Écrans « Prévenir » et « J'ai eu un accident » |
| **Mobile avancé et IA en Kotlin** | Caméra, empreinte et signature | Floutage sur le téléphone | Coffre pour l'original, envoi au retour du réseau |
| **Agents en Java, LangChain4j** | Proposer le type de problème | Comparer deux photos et expliquer le score | Interroger la victime et rédiger le dossier |
| **Implémentation matérielle du ML** | Vérifier qu'aucun visage n'est oublié | Choisir et alléger le modèle de floutage | Mesurer vitesse et mémoire sur téléphone |
| **Recherche heuristique** | Fixer les règles : distance, date, type | Écrire le regroupement des photos par trou | Compter les faux liens face à la règle des 15 mètres |
| **IA réactives** | Simuler des habitants qui photographient | Simuler des trous qui apparaissent, grandissent, sont réparés | Simuler des accidents |
| **Stratégie et IA en entreprise** | Habitants et vie privée | Concurrents | Qui paie : assureurs ou avocats partenaires |
| **Question pour le jury** | Une photo modifiée est-elle toujours repérée ? | Relie-t-on les bonnes photos, avec très peu de faux liens ? | Un juriste trouve-t-il le dossier utilisable ? |

La simulation sert à produire des milliers de positions et de dates dont la bonne réponse est connue, pour régler le regroupement avant d'avoir assez de photos réelles.

### Siham : sceller

- [ ] Créer les tables `signalement`, `photo` et `journal`, puis leurs appels
- [ ] Construire l'écran « Signaler » en Flutter
- [ ] Écrire en Kotlin la caméra, l'empreinte et la signature
- [ ] Reprendre les consignes de reconnaissance dans LangChain4j
- [ ] Écrire la vérification d'une photo contre son sceau
- [ ] Tester avec des photos recadrées, retouchées et réenregistrées

### Rayane : relier

- [ ] Créer les tables `trou` et `lien`, puis leurs appels
- [ ] Construire en Flutter la carte et l'histoire d'un trou
- [ ] Écrire en Kotlin le floutage des visages et des plaques
- [ ] Chercher les trous proches avec PostGIS, puis comparer les photos
- [ ] Écrire le regroupement, avec la décision « doute »
- [ ] Mesurer les bons liens et les faux liens sur les photos du terrain

### Othmane : défendre

- [ ] Créer les tables `envoi`, `accident` et `dossier`, puis leurs appels
- [ ] Construire en Flutter « Prévenir » et « J'ai eu un accident »
- [ ] Écrire en Kotlin le coffre de l'original et l'envoi au retour du réseau
- [ ] Trouver le service et le canal à partir du tableau des services
- [ ] Écrire l'agent qui demande les pièces manquantes, puis le PDF
- [ ] Faire relire cinq dossiers fictifs par un juriste

### À trois

- [ ] Installer le socle : projet Flutter, API Java, base et mise en ligne
- [ ] Photographier les défauts du terrain, chacun avec son téléphone
- [ ] Tester le parcours complet sur plusieurs téléphones Android

## Étapes

| Étape | Siham | Rayane | Othmane | Terminé quand |
|---|---|---|---|---|
| 1. Poser le socle, à trois | Tables et appels de « sceller » | Tables et appels de « relier » | Tables et appels de « défendre » | L'API répond avec des données fictives |
| 2. Réunir les photos, à trois | Chaque défaut, premier passage | Les mêmes défauts, un autre jour | Les mêmes défauts, un troisième jour | Environ 50 défauts ont trois photos de trois téléphones |
| 3. Construire l'indispensable | Photo scellée | Deux photos reliées | PDF simple | Une démonstration va de la photo au dossier |
| 4. Ajouter l'important | Reconnaissance du type | Floutage et regroupement | Agent et pièces manquantes | Le parcours marche sur un vrai Android |
| 5. Enrichir si le temps le permet | Horodatage indépendant | Simulation animée | Envoi sans réseau | Chaque ajout a un test ou un chiffre |
| 6. Mesurer et présenter, à trois | Test des photos modifiées | Bons et faux liens | Relecture par un juriste | Chaque question pour le jury a une réponse |

Les photos de terrain commencent dès la première étape, avec l'appareil photo habituel, car le regroupement ne peut pas se tester sans elles. Il faut y ajouter des pièges : des trous voisins qui se ressemblent. La méthode à battre est simple : relier toutes les photos du même type à moins de 15 mètres.

## Travailler à trois sur le dépôt

- Une branche par tâche, par exemple `sceller/ecran-signaler`, puis une pull request vers `main`.
- Les relectures tournent : Siham relit Rayane, Rayane relit Othmane, Othmane relit Siham.
- Un changement de table ou d'appel de l'API se décide à trois, car il touche tout le monde.
- Le regroupement des photos est le cœur du projet : Rayane l'explique aux deux autres, car le jury peut interroger n'importe qui.
- **Ce dépôt est public.** N'y mettez ni clé d'API, ni mot de passe, ni photo de terrain non vérifiée, ni donnée d'accident réel. Avant que le floutage fonctionne, prenez des photos sans personne ni plaque.

## À trancher

- **Date de rendu :** elle fixe ce qui reste possible après l'indispensable.
- **Terrain :** qui est à Casablanca, et quel quartier choisir ? Un seul suffit pour commencer.
- **Juriste :** quel professeur de droit ou avocat peut relire les dossiers fictifs ?
- **Prénoms :** qui préfère sceller, relier ou défendre ? Ils s'échangent sans changer le découpage.
- **Vie privée :** quelle formalité auprès de la CNDP s'applique, si Zanqa garde des données d'accident et envoie des photos floutées à un service d'IA hors du Maroc ?
