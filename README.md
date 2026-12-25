# Zanqa

Zanqa permet aux Casablancais de signaler en photo un problème de leur quartier (nid-de-poule, fuite, lampadaire en panne, déchets), puis **mesure en combien de temps il est vraiment réparé**, sans dépendre des déclarations de la mairie.

Projet d'innovation de fin d'année, Université Côte d'Azur, par Othmane, Rayane et Siham.

> **État du projet :** conception. Ce dépôt contient l'architecture et la répartition du travail. Le code de l'application n'est pas encore écrit.

## Sommaire

- [Ce qui rend Zanqa différent](#ce-qui-rend-zanqa-différent)
- [Le parcours d'un problème](#le-parcours-dun-problème)
- [Architecture](#architecture)
- [Données](#données)
- [Appels de l'API](#appels-de-lapi)
- [Types de problèmes](#types-de-problèmes)
- [Répartition du travail](#répartition-du-travail)
- [Étapes](#étapes)
- [Travailler à trois sur le dépôt](#travailler-à-trois-sur-le-dépôt)
- [À trancher](#à-trancher)

## Ce qui rend Zanqa différent

Signaler un problème en photo, le faire reconnaître par une IA et l'afficher sur une carte existe déjà, y compris à Casablanca. En revanche, nous n'avons trouvé aucun outil qui estime le vrai délai de réparation à partir de passages d'habitants, avec sa marge d'erreur. Cette recherche reste à compléter dans Google Scholar et les bases de brevets.

Le principe : un problème vu le 3 et absent le 17 a été réparé entre ces deux dates. En combinant tous ces intervalles, y compris les problèmes encore ouverts, on obtient un délai et une marge d'erreur (statistiques de survie avec censure par intervalle).

Une première simulation, **sur des données fictives** (60 problèmes suivis 42 jours, 4 vérifications demandées par jour, 300 essais par ligne), donne :

| Vrai délai médian | Délai affiché avec les seuls problèmes déclarés « réglés » | Délai estimé par Zanqa | Intervalle à 90 % typique |
|---:|---:|---:|---:|
| 10 jours | 17 jours | 9 jours | 7 à 13 jours |
| 20 jours | 22 jours | 20 jours | 15 à 27 jours |
| 40 jours | 28 jours | 44 jours | 32 à 76 jours |
| 60 jours | 30 jours | 74 jours | 44 à 141 jours |

Pour les réparations très lentes, six semaines de suivi ne suffisent pas : l'estimation devient trop haute et très large.

## Le parcours d'un problème

1. **Signaler.** L'habitant prend une photo. Le téléphone lit la position et floute les visages et les plaques, puis l'IA propose un type de problème. L'habitant corrige si besoin.
2. **Envoyer.** Zanqa indique le bon service et prépare le message. L'habitant l'envoie lui-même.
3. **Revoir.** Zanqa propose à un habitant une tournée courte, qui passe par les lieux non revus depuis longtemps.
4. **Comparer.** L'ancienne photo s'affiche en calque pour reprendre le même cadrage. L'IA répond « réparé », « toujours là » ou « impossible à dire ».
5. **Mesurer.** Zanqa calcule le délai réel et sa marge d'erreur.
6. **Publier.** La carte affiche une fourchette, par exemple « réparé en 12 à 20 jours », et la date du dernier passage.

## Architecture

```mermaid
flowchart TB
    subgraph app["Application Flutter (Android)"]
        direction LR
        e1["Signaler<br/>Siham"]
        e2["Vérifier<br/>Rayane"]
        e3["Carte et délais<br/>Othmane"]
        k["Modules Kotlin<br/>floutage, caméra avec calque,<br/>envoi différé"]
    end
    subgraph api["API Java (Quarkus, LangChain4j)"]
        direction LR
        a1["signaler/"]
        a2["verifier/"]
        a3["mesurer/"]
    end
    ia["Modèle d'IA<br/>analyse des photos"]
    db[("PostgreSQL + PostGIS")]
    st[("Photos floutées<br/>stockage privé")]
    calc["Calcul des délais<br/>Python, chaque nuit"]

    app -->|"photos déjà floutées"| api
    api <--> ia
    api <--> db
    api <--> st
    calc <--> db
```

Il y a une seule application et une seule API, mais le code est rangé par fonction : `signaler/`, `verifier/` et `mesurer/`. Chaque fonction écrit seulement dans ses propres tables et lit celles des autres.

| Partie | Technologie | Pourquoi |
|---|---|---|
| Application | Flutter | Un seul code pour le téléphone et la carte publique sur le web |
| Fonctions du téléphone | Kotlin, intégré dans Flutter | Caméra avec calque, floutage et envoi différé demandent un accès direct au téléphone |
| IA sur le téléphone | LiteRT | Les visages et les plaques sont floutés avant que la photo parte |
| API et agents | Java, Quarkus, LangChain4j | Les images partent vers le modèle depuis le même code |
| Données | PostgreSQL avec PostGIS, photos en stockage privé | Recherche des problèmes proches et des limites d'arrondissement |
| Calcul des délais | Python, NumPy, SciPy | La simulation existante est déjà écrite ainsi |

Les modules Kotlin ne fonctionnent que sur Android : le pilote se fait donc sur Android.

### Organisation prévue du dépôt

Ces dossiers n'existent pas encore. Ils seront créés à l'étape 1.

```text
app/              Application Flutter
  lib/            Écrans : signaler/, verifier/, mesurer/
  android/        Modules Kotlin
api/              API Java : signaler/, verifier/, mesurer/
mesure-delais/    Calcul des délais et simulation, en Python
reconnaissance/   Consignes de l'IA et tests sur photos
routage/          Quel service traite quel problème à Casablanca
```

## Données

| Table | Contenu principal | Règle | Créée par |
|---|---|---|---|
| `signalement` | type, gravité, position, arrondissement, date, service, message envoyé ou non | Le délai se compte depuis le signalement, car la date d'apparition est inconnue | Siham |
| `photo` | photo floutée, date de prise, version du modèle de floutage | La photo non floutée ne quitte pas le téléphone | Siham |
| `passage` | signalement, date, photo, verdict, confiance, origine | Jamais modifié ni effacé : une correction ajoute une ligne | Rayane |
| `mission` | signalement à revoir, habitant, échéance, résultat | Un refus ou une absence est aussi enregistré | Rayane |
| `estimation` | type, zone, délai médian, borne basse, borne haute, nombre de cas, date du calcul | Recalculable à tout moment depuis les passages | Othmane |

Trois règles protègent la mesure :

- **Le statut « réparé » n'est jamais saisi à la main.** Il se déduit des passages.
- **L'origine de chaque passage est notée :** habitant ou contrôle. Les contrôles de l'équipe servent à vérifier la méthode et n'entrent jamais dans son calcul.
- **« Impossible à dire » reste une vraie réponse.** Elle ne compte ni comme réparé, ni comme toujours là.

## Appels de l'API

| Appel | Rôle | Construit par |
|---|---|---|
| `POST /photos` | Reçoit la photo déjà floutée, rend un identifiant | Siham |
| `POST /photos/{id}/analyse` | Propose type, gravité, confiance et question | Siham |
| `POST /signalements` | Crée le signalement, rend le service et le canal | Siham |
| `GET /missions` | Tournée de lieux à revoir près de l'habitant | Rayane |
| `POST /signalements/{id}/passages` | Ajoute une photo de vérification, rend le verdict | Rayane |
| `GET /signalements` | Liste filtrée par zone, type et statut déduit | Othmane |
| `GET /signalements/{id}/doublons` | Problèmes proches du même type, que l'habitant confirme ou non | Othmane |
| `GET /delais` | Délai médian, marge et nombre de cas, par type et par zone | Othmane |
| `POST /assistant` | Répond à l'habitant en appelant les fonctions des trois parties | Les trois |

## Types de problèmes

| Type reconnu sur la photo | Entrée du tableau des services |
|---|---|
| `nid_de_poule`, `chaussee_degradee` | `voirie` |
| `fuite_eau` | `fuite_eau` |
| `assainissement` | `assainissement` |
| `eclairage_public` | `eclairage_public` |
| `dechets` | `dechets`, ou `encombrants_gravats` si l'habitant le précise |
| `autre_nuisance` | `domaine_public`, `espaces_verts` ou `autre`, au choix de l'habitant |

Le bruit et les animaux errants ne se reconnaissent pas sur une photo. Il est proposé de les laisser hors du pilote.

## Répartition du travail

Chacun construit une fonction complète, de l'écran à l'IA et aux chiffres, et touche ainsi à toutes les matières du master.

| | Siham : signaler | Rayane : vérifier | Othmane : mesurer |
|---|---|---|---|
| **Écrans Flutter** | Photo, type proposé, lieu, message | Missions et tournée | Carte, fiche, page des délais |
| **Kotlin** | Floutage sur le téléphone | Caméra avec l'ancienne photo en calque | Envoi différé quand le réseau manque |
| **Agents Java, LangChain4j** | Reconnaître le problème, préparer le message | Comparer avant et après | Répondre aux questions sur les délais |
| **Implémentation matérielle du ML** | Choisir et alléger le modèle de floutage | Vérifier qu'il reste précis une fois allégé | Mesurer vitesse et mémoire |
| **Recherche heuristique** | Définir les règles de la tournée | Écrire l'algorithme de tournée | Le comparer à un ordre simple |
| **IA réactives** | Simuler des habitants qui signalent | Simuler des habitants qui vérifient | Simuler les réparations et leur vrai délai |
| **Stratégie** | Utilisateurs et vie privée | Concurrents et partenaires | Coûts et modèle économique |
| **Résultat à prouver** | Taux d'erreur de la reconnaissance | Taux d'erreur du verdict | Délai estimé contre délai réel |

### Siham : signaler

- [ ] Créer les tables `signalement` et `photo`, puis les trois appels de l'API
- [ ] Construire l'écran Flutter, de la photo au message
- [ ] Écrire en Kotlin le floutage des visages et des plaques
- [ ] Reprendre les consignes de reconnaissance dans LangChain4j, avec les 7 types de problèmes
- [ ] Trouver l'arrondissement et le bon service à partir du tableau des services
- [ ] Mesurer les erreurs de l'IA sur les photos du terrain

### Rayane : vérifier

- [ ] Créer les tables `passage` et `mission`, puis les deux appels de l'API
- [ ] Construire l'écran Flutter des missions
- [ ] Écrire en Kotlin la caméra avec l'ancienne photo en calque
- [ ] Écrire la comparaison de deux photos, avec ses trois verdicts
- [ ] Programmer la rotation des lieux, puis la tournée la plus courte
- [ ] Comparer les verdicts de l'IA à ceux d'un humain, avec et sans calque

### Othmane : mesurer

- [ ] Créer la table `estimation`, puis les trois appels de l'API
- [ ] Construire en Flutter la carte, la fiche et la page des délais
- [ ] Écrire en Kotlin l'envoi différé des photos prises sans réseau
- [ ] Transformer la simulation en module de calcul, testé sur des délais connus
- [ ] Donner à l'assistant l'accès aux délais, avec leur marge d'erreur
- [ ] Comparer les délais estimés aux relevés de contrôle

### À trois

- [ ] Installer le socle : projet Flutter, API Java, base et mise en ligne
- [ ] Écrire le protocole de terrain et recruter un petit groupe d'habitants
- [ ] Partager les passages de contrôle à parts égales
- [ ] Tester sur plusieurs téléphones Android
- [ ] Rédiger le rapport et répéter la démonstration

## Étapes

| Étape | Siham | Rayane | Othmane | Terminé quand |
|---|---|---|---|---|
| 1. Poser le socle | Tables et appels de « signaler » | Tables et appels de « vérifier » | Table et appels de « mesurer » | L'API répond avec des données fictives |
| 2. Lancer le terrain | 20 problèmes à suivre | 20 problèmes à suivre | 20 problèmes à suivre | Chaque problème a une première photo et une position |
| 3. Construire l'indispensable | Écran, reconnaissance, service | Écran, comparaison, rotation | Carte, calcul des délais | Un problème va du signalement au délai affiché |
| 4. Ajouter Kotlin et l'IA du téléphone | Floutage | Caméra avec calque | Envoi différé | Les trois modules marchent sur un vrai Android |
| 5. Enrichir si le temps le permet | Habitants simulés | Tournée optimisée | Assistant sur les délais | Chaque ajout a un test ou un chiffre |
| 6. Mesurer et présenter | Erreurs de reconnaissance | Erreurs de verdict | Délai estimé contre délai réel | Rapport relu et démonstration répétée |

Le terrain commence avant que l'application soit finie, car c'est la seule étape qu'on ne peut pas accélérer. Un formulaire et un dossier de photos privé suffisent pour les premiers relevés.

## Travailler à trois sur le dépôt

- Une branche par tâche, par exemple `signaler/ecran-photo`, puis une pull request vers la branche principale.
- Les relectures tournent : Siham relit Rayane, Rayane relit Othmane, Othmane relit Siham.
- Un changement de table ou d'appel de l'API se décide à trois, car il touche tout le monde.
- **Ce dépôt est public.** N'y mettez ni clé d'API, ni mot de passe, ni photo de terrain montrant un visage ou une plaque. Avant l'étape 4, floutez les photos à la main ou cadrez sans personne ni plaque.

## À trancher

- **Date de rendu :** elle fixe la durée du terrain, donc tout le calendrier.
- **Présence à Casablanca :** qui peut faire les relevés, et combien de fois par semaine ?
- **Prénoms :** qui préfère signaler, vérifier ou mesurer ? Ils s'échangent sans changer le découpage.
- **Vie privée :** quelle formalité auprès de la CNDP s'applique, si les photos floutées partent vers un service d'IA hors du Maroc ?
