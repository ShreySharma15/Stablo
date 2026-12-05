![Stablo original project banner](docs/assets/banner.svg)

# Stablo

A static PWA concept prototype exploring income-protection interfaces for India’s delivery workers.

![HTML](docs/assets/badges/html5.svg) ![JavaScript](docs/assets/badges/javascript.svg) ![CSS](docs/assets/badges/css3.svg)

![Genuine unchanged Stablo prototype interface](docs/assets/prototype-home.png)

*Illustrative prototype UI, captured locally. Displayed plans/figures do not represent insurance coverage or payouts.*

![Stablo source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Prototype scope and setup

A static PWA prototype exploring parametric income-protection interfaces for
India's q-commerce delivery workers.

**Guidewire DEVTrails 2026 University Hackathon — concept/UI prototype.**

## Implemented in this repository

- Plain HTML, CSS and JavaScript interface in `index.html`.
- Browser-local demo account/session state stored in `localStorage`.
- Illustrative plan selection, dashboard and simulated claim records.
- A web app manifest, icons and a service worker for cached app pages.

Claim amounts, statuses and fraud-score-like values are generated sample data.
The UI does not issue insurance, collect premiums or transfer money. Local demo
login is not verified authentication; use fictional input only.

![Registration prototype](image.png)

## Run locally

No npm install, model download, API key or backend service is required. With
Python 3, serve the repository root on loopback:

```sh
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/index.html`. PWA/service-worker behavior depends on
browser support and a secure context (localhost/loopback for development or
HTTPS for hosting). If revisiting an older build, clear this site's cache and
local storage through browser tools as needed; demo data is browser-local.

## Proposed, not implemented

Real weather/AQI/platform monitoring, server-side OTP/authentication, AI pricing,
trained XGBoost/Isolation Forest models, fraud verification, policy/claim
adjudication, WhatsApp alerts, payment gateways and UPI payouts are future
concepts. The repository contains no React app, FastAPI service, PostgreSQL or
Redis integration. Existing simulated screens do not demonstrate those systems.

The original proposed system flow, hypothetical persona, pricing/risk formulae
and intended architecture are retained in [docs/CONCEPT.md](docs/CONCEPT.md).
The [existing project video link](https://drive.google.com/file/d/1WRNbHd2y8qZ2EJuiZRFKQSMUxL4k2KwK/view?usp=sharing)
is preserved; its content was not verified in this cleanup.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
