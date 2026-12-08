# rt0705-videotek-serveur — tiers présentation de la vidéothèque

[![Tests](https://github.com/L4Curtis/rt0705-videotek-serveur/actions/workflows/tests.yml/badge.svg)](https://github.com/L4Curtis/rt0705-videotek-serveur/actions/workflows/tests.yml)

Site web Flask + Jinja du TP **RT0705 « Gestion d'une vidéothèque »**. C'est le
**tiers présentation** d'une application web 3 tiers : il génère les pages
HTML, traite les formulaires, gère la session et le rôle de l'utilisateur, et
appelle l'API REST du repo
[rt0705-videotek-api](https://github.com/L4Curtis/rt0705-videotek-api) (tiers données) pour
toute lecture ou écriture.

Ce repo contient aussi le **`docker-compose.yml` global**, qui crée ensemble
les conteneurs `mongo`, `api`, `serveur` et `mongo-express`.

## Architecture

```mermaid
flowchart LR
    nav["Navigateur<br/>(tiers client)"] -->|"HTTP :5000<br/>GET / POST, cookie de session"| srv
    subgraph vm["VM RemoteLabz (hôte Docker)"]
        subgraph net["réseau videotheque_net"]
            srv["Conteneur serveur<br/>Flask + Jinja<br/>(ce repo)"]
            api["Conteneur api<br/>API REST Flask<br/>(rt0705-videotek-api)"]
            mongo[("Conteneur mongo<br/>MongoDB 8<br/>volume videotek_mongo")]
            me["Conteneur mongo-express"]
        end
    end
    srv -->|"HTTP REST + JSON<br/>api:5000/api<br/>X-Cle-Serveur, X-Utilisateur-Id"| api
    api -->|"pymongo :27017"| mongo
    me -.-> mongo
    api -->|"HTTPS :443"| tmdb["API TMDB"]
```

| Élément | Rôle | Détails |
|---|---|---|
| Image `videotek-flask:2.0` | Image commune aux conteneurs `api` et `serveur` | `python:3.12-slim` + Flask, requests, bcrypt, pymongo ; utilisateur non root ; code monté en volume. `Dockerfile` identique dans les deux repos ; le compose global la construit **une seule fois** (service `serveur`) et le conteneur `api` la réutilise |
| Conteneur `serveur` | Pages HTML, formulaires, session, rôle | port 5000 publié (`5000:5000`), démarre quand l'API est prête (`depends_on` + healthcheck) |
| Conteneur `api` | API REST, règles métier, TMDB | port 5001 publié pour les tests (`5001:5000`), protégé par la clé `CLE_SERVEUR` ; démarre quand MongoDB répond |
| Conteneur `mongo` | Base MongoDB 8 (image officielle `mongo:8.0`) | **aucun port publié** : joignable par l'API seulement ; compte administrateur créé au premier démarrage ; healthcheck `mongosh ping` |
| Conteneur `mongo-express` | Interface web d'administration de MongoDB | `127.0.0.1:8081` : sur la VM seulement (tunnel SSH), protégée par identifiant et mot de passe |
| Réseau `videotheque_net` | Réseau bridge interne | les conteneurs se joignent par leur nom : `http://api:5000`, `mongo:27017` (DNS de Docker) |
| Volume `videotek_mongo` | Données de MongoDB (`/data/db`) | conservé si les conteneurs sont recréés |

## Plan du site

Les **pages** affichent un template Jinja ; les **scripts** (routes POST)
traitent un formulaire ou un bouton, appellent l'API puis redirigent avec un
message de confirmation ou d'erreur (flash).

```mermaid
flowchart LR
    subgraph V["Visiteur"]
        direction TB
        ins["/inscription"] --> cx["/connexion"]
    end
    subgraph U["Utilisateur connecté"]
        direction TB
        cat["/ catalogue<br/>recherche, filtres, tri"] --> fiche["/films/#lt;id#gt;<br/>fiche du film"]
        fiche --> sf(["scripts POST : avis, emprunter,<br/>liste d'envies, vu"])
        compte["/compte<br/>emprunts, envies, vus"] --> ret(["POST /emprunts/#lt;id#gt;/retour"])
    end
    subgraph A["Administrateur"]
        direction TB
        af["/admin/films/ajouter<br/>/admin/films/#lt;id#gt;/modifier"]
        sup["/admin/films/#lt;id#gt;/supports"]
        imp["/admin/import"]
        cats["/admin/categories"]
        users["/admin/utilisateurs"]
    end
    cx -->|session créée| cat
    fiche -->|admin| af
    fiche -->|admin| sup
    imp -->|import| fiche
    imp -.->|TMDB indisponible| af
```

Chaque script redirige vers une page (fiche, Mon compte, page d'administration)
avec un message ; `GET /deconnexion` vide la session et revient à la connexion.

| Page ou script (route) | Opérations | Appels à l'API |
|---|---|---|
| Connexion — `GET, POST /connexion` | Formulaire ; si l'API accepte, crée la session et redirige vers le catalogue | `POST /api/connexion` |
| Inscription — `GET, POST /inscription` | Formulaire ; vérifie que les deux mots de passe sont identiques, puis redirige vers la connexion | `POST /api/utilisateurs` |
| Déconnexion (script) — `GET /deconnexion` | Vide la session | — |
| Catalogue — `GET /` | Recherche (titre, acteur), filtres (année, genre), tri ; cartes des films (affiche, titre, année, note) | `GET /api/films?q&annee&categorie&tri`, `GET /api/categories` |
| Fiche — `GET /films/<id>` | Infos, supports et disponibilité, note moyenne, avis ; boutons Emprunter, Liste d'envies, Vu ; formulaire d'avis ; admin : Modifier, Supprimer, Supports | `GET /api/films/<id>`, `GET /api/categories`, `GET /api/utilisateurs/<id>` |
| Avis (script) — `POST /films/<id>/avis` | Envoie note et commentaire | `POST /api/films/<id>/avis` |
| Emprunt (script) — `POST /emprunter/<support_id>` | Affiche la date de retour prévue ou le refus | `POST /api/emprunts` |
| Envies / vu (script) — `POST /envies/<film_id>`, `POST /vus/<film_id>` | Ajoute ou retire selon le bouton, retour à la page d'origine | `POST`/`DELETE /api/utilisateurs/<id>/envies/<film_id>` (ou `/vus/`) |
| Mon compte — `GET /compte` | Profil, emprunts en cours (retard signalé, bouton Rendre), historique, liste d'envies, films vus | `GET /api/utilisateurs/<id>`, `GET /api/emprunts?utilisateur_id=<id>`, `GET /api/films` |
| Retour (script) — `POST /emprunts/<id>/retour` | Rend le film | `PUT /api/emprunts/<id>/retour` |
| Ajout / modification — `GET, POST /admin/films/ajouter`, `/admin/films/<id>/modifier` | Formulaire (titre, année, genres à cocher, acteurs, description, affiche), prérempli en modification | `GET /api/categories`, `GET /api/films/<id>`, `POST /api/films` ou `PUT /api/films/<id>` |
| Suppression (script) — `POST /admin/films/<id>/supprimer` | Refus affiché si un support est emprunté | `DELETE /api/films/<id>` |
| Supports — `GET, POST /admin/films/<id>/supports` | Liste (avec l'emprunteur), ajout, modification, suppression | `GET /api/films/<id>`, `GET /api/emprunts`, `POST /api/films/<id>/supports`, `PUT`/`DELETE /api/supports/<id>` |
| Catégories — `GET, POST /admin/categories` | Ajout, renommage, suppression ; nombre de films par genre | `GET`/`POST /api/categories`, `PUT`/`DELETE /api/categories/<id>`, `GET /api/films` |
| Import TMDB — `GET, POST /admin/import` | Recherche par titre, bouton Importer ; lien vers l'ajout manuel si TMDB échoue | `GET /api/tmdb?titre=`, `POST /api/tmdb/import` |
| Utilisateurs — `GET /admin/utilisateurs`, `POST /admin/utilisateurs/<id>/bloquer` | Comptes et statut, Bloquer / Débloquer (pas son propre compte) | `GET /api/utilisateurs`, `PUT /api/utilisateurs/<id>/bloque` |

## Session, rôles et compte bloqué

La session Flask est un cookie **signé** (`CLE_SECRETE`) qui contient
`utilisateur_id`, `nom_utilisateur` et `role`. Les décorateurs `login_requis`
et `admin_requis` protègent les pages ; chaque appel à l'API transmet
l'identifiant dans l'en-tête `X-Utilisateur-Id`, avec la clé partagée
`CLE_SERVEUR` dans l'en-tête `X-Cle-Serveur` : l'API refuse tout appel qui ne
vient pas du serveur web. Si l'administrateur bloque un
compte, la prochaine action de cet utilisateur reçoit un 403 de l'API : le
serveur vide sa session et le renvoie vers la connexion.

```mermaid
sequenceDiagram
    actor U as Utilisateur (bloqué entre-temps)
    participant S as serveur
    participant A as api
    U->>S: GET / (cookie : utilisateur_id = 5)
    S->>S: login_requis : session présente
    S->>A: GET /api/films (X-Utilisateur-Id: 5)
    A->>A: before_request : compte 5 bloqué
    A-->>S: 403 {"erreur": "Compte bloqué par un administrateur"}
    S->>S: api.CompteBloque → session.clear()
    S-->>U: 302 /connexion + « Votre compte a été bloqué »
```

Autres protections : jeton **CSRF** dans chaque formulaire POST, cookie
`HttpOnly` et `SameSite=Lax`, redirections limitées aux chemins du site,
échappement automatique de Jinja.

## Démarrage

Prérequis sur la VM : `docker`, `docker compose`, `git`.

```bash
mkdir -p ~/videothek && cd ~/videothek
git clone https://github.com/L4Curtis/rt0705-videotek-api.git
git clone https://github.com/L4Curtis/rt0705-videotek-serveur.git

cp rt0705-videotek-api/.env.example rt0705-videotek-api/.env        # MONGO_BASE, TMDB_CLE
cp rt0705-videotek-serveur/.env.example rt0705-videotek-serveur/.env  # secrets communs
python3 -c "import secrets; print(secrets.token_hex(32))"   # une valeur par secret

cd rt0705-videotek-serveur
docker compose up -d --build
docker compose exec api python charger_donnees.py   # préproduction : données de test
docker compose ps
```

- Site : <http://10.11.16.145:5000> · pages de test : <http://10.11.16.145:5000/test/>
- API (tests) : <http://10.11.16.145:5001/api> (en-tête `X-Cle-Serveur` obligatoire)
- mongo-express : `ssh -L 8081:localhost:8081 curtis@10.11.16.145` puis
  <http://localhost:8081> sur le poste
- En **préproduction** (`MONGO_BASE=videotek_preprod`), les comptes de test
  sont dans le [README de l'API](https://github.com/L4Curtis/rt0705-videotek-api#préproduction-et-production) ;
  la même commande `charger_donnees.py` remet les données d'origine.
- En **production** (`MONGO_BASE=videotek`), créer le premier administrateur :
  `docker compose exec api python creer_admin.py <nom>`.

| Variable | Fichier | Rôle |
|---|---|---|
| `CLE_SECRETE` | `rt0705-videotek-serveur/.env` | Signe le cookie de session |
| `CLE_SERVEUR` | `rt0705-videotek-serveur/.env` | Clé partagée serveur web → API, passée aux deux conteneurs |
| `MONGO_UTILISATEUR`, `MONGO_MOT_DE_PASSE` | `rt0705-videotek-serveur/.env` | Compte administrateur de MongoDB (conteneurs `mongo`, `api`, `mongo-express`) |
| `MONGO_EXPRESS_UTILISATEUR`, `MONGO_EXPRESS_MOT_DE_PASSE` | `rt0705-videotek-serveur/.env` | Connexion à mongo-express |
| `API_URL` | `docker-compose.yml` | Adresse de l'API : `http://api:5000/api` |
| `MONGO_BASE`, `TMDB_CLE` | `rt0705-videotek-api/.env` | Voir le repo de l'API |

Le code est monté en volume et Flask tourne avec `--reload` : une modification
d'un fichier sur la VM est prise en compte sans reconstruire l'image.

## Pages de test du conteneur

Demandées par le sujet pour valider l'image Flask avant le développement
(blueprint [`test_conteneur.py`](test_conteneur.py), sans appel à l'API) :

| Route | Contenu |
|---|---|
| `/test/simple` | Une page HTML simple |
| `/test/formulaire` | Un formulaire, traité en Python, résultat affiché par un template Jinja (conditions, boucles, filtres) |
| `/test/videotheque` | Un template Jinja qui exploite le fichier JSON [`exemples/videotheque.json`](exemples/videotheque.json), avec filtre par genre |

## Tests

**Intégration continue** : à chaque push, GitHub Actions
([`.github/workflows/tests.yml`](.github/workflows/tests.yml)) construit l'image
commune et lance les tests du serveur, puis clone l'API à côté, démarre
l'application avec le `docker-compose.yml` global, charge la préproduction et
joue le scénario curl et le parcours de bout en bout.

```bash
# tests unitaires du serveur (API simulée)
docker compose exec serveur python -m pytest -v

# scénario de bout en bout sur l'application lancée (préproduction)
python3 tests/e2e.py http://localhost:5000
```

- [`tests/test_serveur.py`](tests/test_serveur.py) : 31 tests pytest (contrôle
  d'accès, session, compte bloqué, CSRF, clé du serveur, pages, scripts, appels
  envoyés à l'API).
- [`tests/e2e.py`](tests/e2e.py) : parcours complet comme un navigateur
  (inscription, connexion, recherche, emprunt, retour, avis, listes,
  administration, blocage d'un compte connecté, import TMDB, pages de test).

## Structure du repo

```text
rt0705-videotek-serveur/
├── app.py               routes des pages et des scripts, login_requis / admin_requis, CSRF
├── api.py               appels à l'API avec requests (renvoient JSON + code de retour)
├── test_conteneur.py    pages de test du conteneur (/test/...)
├── templates/
│   ├── base.html        gabarit : en-tête, menu selon le rôle, messages flash
│   ├── _macros.html     affiche, étoiles de notation
│   ├── connexion.html, inscription.html, catalogue.html, film.html, compte.html
│   ├── admin_film.html, admin_supports.html, admin_categories.html,
│   │   admin_import.html, admin_utilisateurs.html, erreur.html
│   └── test/            pages de test du conteneur
├── static/style.css     mise en forme
├── exemples/videotheque.json   données de la page de test Jinja
├── tests/               conftest.py, test_serveur.py, e2e.py
├── Dockerfile           image commune videotek-flask:2.0 (identique dans les 2 repos)
├── docker-compose.yml   création coordonnée des conteneurs api + serveur
├── .env.example
├── requirements.txt
├── .github/workflows/tests.yml   intégration continue (GitHub Actions)
└── AGENTS.md            consignes pour faire évoluer le projet
```
