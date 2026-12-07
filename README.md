# 🚆 Smart Transit & QR Ticketing System — Partie 1 : Application

Système simplifié de billetterie de transport public : un passager réserve un trajet, reçoit un **billet avec QR code unique**, et le billet est **validé une seule fois** à un portique.

> **Équipe** : Kaouther, Douaa, Hamza — Module DevOps & Cloud Computing, UMBB (Département Informatique)

Cette **partie 1** contient le **code applicatif** : 3 microservices Python (FastAPI) et l'interface web (React). La conteneurisation, le pipeline Jenkins et le déploiement Kubernetes sont traités dans les parties suivantes (voir [Suite du projet](#-suite-du-projet)).

---

## 📌 Fonctionnalités

- Réservation d'un ou plusieurs billets (1 à 10), **un QR code par voyageur**
- Paiement **simulé** (aucune intégration réelle) : 50,00 DZD par billet par défaut
- QR code **signé (HMAC-SHA256)** : impossible à falsifier sans la clé secrète
- Validation au portique : le billet passe de `ISSUED` à `USED` **de façon atomique** → **pas de réutilisation**, même avec deux scans simultanés
- Historique de toutes les tentatives de validation (acceptées et refusées)
- Cache **Redis optionnel** pour rejeter rapidement un billet déjà utilisé
- Endpoints `/health`, `/version` et `/metrics` (Prometheus) sur chaque service
- Interface web : formulaire de réservation, affichage du QR, lecteur de portique (collage du code, image ou caméra)

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["Interface web<br/>React + Vite"] -->|/api/booking| B["booking-service<br/>:8000"]
    UI -->|/api/validation| V["validation-service<br/>:8000"]
    UI -->|/api/qr/version| Q
    B -->|"POST /qr/tokens<br/>POST /qr/render"| Q["qr-service<br/>:8000"]
    V -->|"POST /qr/verify"| Q
    B --> DB[("PostgreSQL<br/>bookings, tickets")]
    V --> DB
    V -.->|"cache (optionnel)"| R[("Redis")]
```

| Service | Rôle | Données |
|---|---|---|
| **qr-service** | Seule autorité qui **signe**, **génère l'image** et **vérifie** les tokens. Le secret de signature n'existe que dans ce service. | Aucune (sans état) |
| **booking-service** | Crée les réservations et les billets, demande un token signé au qr-service, sert l'image PNG du QR. | Tables `bookings`, `tickets` |
| **validation-service** | Vérifie le QR auprès du qr-service, « brûle » le billet une seule fois, journalise chaque scan, expose des statistiques. | Table `validations` (+ met à jour `tickets`) |

### Scénario de bout en bout

1. Le passager remplit le formulaire → `POST /bookings`
2. Le booking-service demande un token à `qr-service` pour chaque billet, puis enregistre réservation + billets en base
3. L'interface affiche le billet et son QR code
4. Au portique, le QR est scanné → `POST /validate`
5. Le validation-service fait vérifier la signature, puis exécute un `UPDATE ... WHERE status = 'ISSUED'` atomique
6. Résultat : `ACCEPTED` (200) la première fois, `ALREADY_USED` (409) ensuite

### Format du token

```
TT1.<ticket_id>.<signature>
```

`signature = base64url( HMAC-SHA256( secret, "TT1.<ticket_id>" ) )`

---

## 🔌 API

### qr-service

| Méthode | Route | Description |
|---|---|---|
| POST | `/qr/tokens` | Signe un `ticket_id` et renvoie le token |
| POST | `/qr/render` | Renvoie une image PNG du QR pour un texte donné |
| POST | `/qr/verify` | Vérifie un token (`valid`, `ticket_id`, `reason`) |

### booking-service

| Méthode | Route | Description |
|---|---|---|
| POST | `/bookings` | Crée une réservation (201) |
| GET | `/bookings?limit=20` | Dernières réservations |
| GET | `/bookings/{id}` | Détail d'une réservation |
| GET | `/tickets/{id}` | Détail d'un billet (statut, date d'utilisation) |
| GET | `/tickets/{id}/qr.png` | Image PNG du QR code |

Exemple de requête :

```json
POST /bookings
{
  "passenger_name": "Kaouther A",
  "passenger_email": "kaouther@example.com",
  "origin": "Alger",
  "destination": "Oran",
  "travel_date": "2026-12-20",
  "quantity": 2
}
```

Règles : origine ≠ destination, date non passée (défaut : aujourd'hui, fuseau `Africa/Algiers`), 1 à 10 billets. Si le qr-service est indisponible, **aucune réservation n'est créée** (503).

### validation-service

| Méthode | Route | Description |
|---|---|---|
| POST | `/validate` | Valide un QR (`qr_data`, `gate_id` optionnel, défaut `GATE-1`) |
| GET | `/validations?limit=20&ticket_id=` | Historique des scans |
| GET | `/stats` | Totaux durables (total et du jour, par résultat) |

Résultats possibles de `/validate` :

| Résultat | HTTP | Signification |
|---|---|---|
| `ACCEPTED` | 200 | Billet valide, portique ouvert, billet marqué `USED` |
| `ALREADY_USED` | 409 | Billet déjà utilisé |
| `INVALID_QR` | 403 | QR falsifié ou mal formé |
| `EXPIRED` | 403 | Date de voyage dépassée |
| `NOT_YET_VALID` | 403 | Date de voyage dans le futur |
| `UNKNOWN_TICKET` | 404 | Signature correcte mais billet inexistant |

Les trois services exposent aussi `GET /health`, `GET /version` et `GET /metrics`. Le validation-service publie notamment `ticket_validations_total{result,gate}` (compteur de validations par résultat et par portique), prévu pour le monitoring.

---

## ⚙️ Configuration (variables d'environnement)

| Variable | Service | Défaut | Description |
|---|---|---|---|
| `TICKET_SIGNING_SECRET` | qr-service | `dev-only-change-me` | Clé de signature. **À changer en production.** |
| `DATABASE_URL` | booking, validation | SQLite local | URL SQLAlchemy (ex. `postgresql+psycopg://user:pass@host/db`) |
| `QR_SERVICE_URL` | booking, validation | `http://qr-service:8000` | Adresse du qr-service |
| `REDIS_URL` | validation | *(vide = cache désactivé)* | Ex. `redis://redis:6379/0` |
| `TRANSIT_TIMEZONE` | booking, validation | `Africa/Algiers` | Fuseau pour « aujourd'hui » |
| `FARE_PER_TICKET` | booking | `50.00` | Prix d'un billet |
| `FARE_CURRENCY` | booking | `DZD` | Devise |
| `APP_VERSION` | tous | `dev` | Renvoyée par `/version` |
| `LOG_LEVEL` | tous | `INFO` | Niveau de logs |

---

## 🚀 Lancer en local (sans Docker)

Prérequis : **Python 3.11+** (et **Node.js 18+** pour l'interface).

### 1. Installer les dépendances

```bash
cd services
pip install -r qr-service/requirements.txt \
            -r booking-service/requirements.txt \
            -r validation-service/requirements.txt
```

### 2. Démarrer les trois services (un terminal chacun, depuis `services/`)

Les services booking et validation doivent partager **la même base** (le validation-service met à jour la table `tickets` créée par le booking-service).

**Linux / macOS / Git Bash**

```bash
export TICKET_SIGNING_SECRET=demo
export DATABASE_URL=sqlite:////tmp/transit.db
export QR_SERVICE_URL=http://localhost:8001

(cd qr-service         && python -m uvicorn app.main:app --port 8001) &
(cd booking-service    && python -m uvicorn app.main:app --port 8002) &
(cd validation-service && python -m uvicorn app.main:app --port 8003) &
```

**Windows (PowerShell)**, dans chaque terminal :

```powershell
$env:TICKET_SIGNING_SECRET = "demo"
$env:DATABASE_URL = "sqlite:///C:/temp/transit.db"
$env:QR_SERVICE_URL = "http://localhost:8001"
cd qr-service; python -m uvicorn app.main:app --port 8001   # idem 8002 / 8003 pour les deux autres
```

La documentation interactive (Swagger) est disponible sur `http://localhost:8001/docs`, `:8002/docs` et `:8003/docs`.

### 3. Tester le scénario complet

```bash
# 1) Réserver
curl -X POST localhost:8002/bookings -H "Content-Type: application/json" \
  -d '{"passenger_name":"Kaouther A","origin":"Alger","destination":"Oran","quantity":1}'

# 2) Copier le "qr_token" de la réponse, puis valider
curl -X POST localhost:8003/validate -H "Content-Type: application/json" \
  -d '{"qr_data":"<TOKEN>"}'
# → 200 ACCEPTED

# 3) Valider une 2e fois le même QR
# → 409 ALREADY_USED

# 4) Statistiques
curl localhost:8003/stats
```

---

## 🖥️ Interface web

```bash
cd gateway/web
npm install
npm run dev        # http://localhost:5173
```

L'interface appelle `/api/booking/*`, `/api/validation/*` et `/api/qr/version`. En développement, Vite redirige `/api` vers la passerelle (`GATEWAY_URL`, défaut `http://localhost:8080`). **Le routage `/api/...` vers les trois services est fourni par la passerelle, mise en place dans la partie 2 (docker-compose).** Sans elle, l'interface s'affiche mais les appels API échouent ; utilisez alors Swagger ou `curl` comme ci-dessus.

Le lecteur de portique accepte : un code collé, une image de QR, ou la caméra (nécessite un navigateur compatible `BarcodeDetector`, par ex. Chrome sur Android).

Autres commandes : `npm run typecheck`, `npm run build`.

---

## ✅ Tests

27 tests automatisés (pytest), exécutés **par service** :

```bash
pip install -r services/booking-service/requirements-dev.txt

cd services/qr-service         && python -m pytest   # 7 tests
cd services/booking-service    && python -m pytest   # 12 tests
cd services/validation-service && python -m pytest   # 8 tests
```

Ils couvrent notamment : signature et falsification des tokens, un QR par voyageur, absence de réservation partielle si le qr-service est en panne, première validation acceptée / seconde refusée, QR falsifié ou inconnu, mauvaise date, journalisation de chaque tentative.

Les tests utilisent SQLite en mémoire et des faux clients : aucun service externe n'est nécessaire.

---

## 🔒 Choix de conception

- **Source de vérité = base de données.** Redis n'est qu'un accélérateur : s'il est absent ou en panne, la validation fonctionne quand même.
- **Anti-réutilisation atomique** : un seul `UPDATE` conditionnel décide quel scan gagne, même en cas de scans concurrents.
- **Secret isolé** dans le qr-service : ni le booking ni le validation ne peuvent signer un billet.
- **Pas de réservation à moitié écrite** : les tokens sont signés *avant* toute écriture en base.
- **Observabilité intégrée** : métriques Prometheus, logs structurés, endpoints de santé.

---

