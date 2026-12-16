# IP Geolocation and Network Mapper

A Python application that finds a host's public **IPv4 and IPv6** addresses,
geolocates them (or any address you give it) through **REST APIs over HTTPS**,
and shows the results in a **colored CLI table** and a **web map dashboard**.
Every commit is linted and unit-tested by a **Jenkins CI/CD pipeline**, which
posts the build result to a **Webex Teams** space.

Built by **Runtime Rebels** for IT26210 – System Integration and Architecture
(DEVASC), University of Santo Tomas CICS, section 4ITD.

| Member | Agile role |
| --- | --- |
| Myles Reyes | Scrum Leader |
| Angelo Juvida | Recorder |
| Jzranil Ykoev Navarro | Developer |
| Richard Aaron L. Almonte | QA |

## How it works

```
User (CLI / browser)
   │
   ▼
ipmapper ──HTTPS──► api.ipify.org / api6.ipify.org   (public IPv4 / IPv6)
   │     ──HTTPS──► ipapi.co/{ip}/json/               (geolocation JSON)
   │     ──HTTPS──► webexapis.com/v1/messages         (optional summary)
   ▼
rich table in the terminal  or  Flask page + Leaflet map

GitHub push ──webhook──► Jenkins: checkout → venv → flake8 → unit tests → Webex
```

| Module | Purpose |
| --- | --- |
| `ipmapper/api.py` | REST calls to ipify and ipapi.co, IP validation, JSON parsing, error handling |
| `ipmapper/formatter.py` | Colored `rich` table and the Webex summary text |
| `ipmapper/webex.py` | Posts Markdown messages to a Webex room |
| `ipmapper/dashboard.py` + `templates/index.html` | Flask dashboard with a lookup form, table and map |
| `ipmapper/__main__.py` | Command-line interface |
| `tests/` | 32 unit tests; all HTTP calls are mocked |
| `Jenkinsfile` | CI/CD pipeline |

## Requirements

- Python 3.10 or later
- Internet access to `api.ipify.org`, `api6.ipify.org`, `ipapi.co`
- Optional: a Webex bot token and room ID; Jenkins (for example in Docker)

## Install

```bash
git clone https://github.com/ChardLoqui/ip-geolocation-network-mapper.git
cd ip-geolocation-network-mapper
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt
```

## Usage

```bash
python -m ipmapper                         # your own public IPv4 (+ IPv6 if available)
python -m ipmapper 8.8.8.8 1.1.1.1         # specific addresses
python -m ipmapper 2001:4860:4860::8888    # IPv6 works too
python -m ipmapper 8.8.8.8 --json          # JSON output
python -m ipmapper --webex                 # also post a summary to Webex
python -m ipmapper --web                   # dashboard at http://127.0.0.1:5000
```

The dashboard also exposes a JSON endpoint: `GET /api/lookup/<ip>`.

Private or reserved addresses (such as `192.168.x.x`) are rejected before any
API call because they have no public location.

### Webex setup

```bash
export WEBEX_TOKEN="your-bot-token"
export WEBEX_ROOM_ID="your-room-id"
```

Never commit tokens. `.env` is in `.gitignore`; see `.env.example`.

## Testing

```bash
flake8
python -m pytest          # or: python -m unittest
```

The tests mock `requests`, so they run offline and give the same result every time.

## CI/CD with Jenkins

1. Run Jenkins: `docker run -d -p 8080:8080 --name jenkins jenkins/jenkins:lts`
   (install `python3`, `python3-venv` and `curl` inside the container).
2. Install the Git, GitHub and JUnit plugins.
3. Add **Secret text** credentials `webex-token` and `webex-room-id`.
4. Create a **Pipeline** job, "Pipeline script from SCM", pointing at this repo.
5. Add a GitHub webhook to `http://<jenkins-host>:8080/github-webhook/`
   (use ngrok if Jenkins is on a private network; the Jenkinsfile also polls every 5 minutes).

Every push then runs Checkout → Set up Python → Lint → Unit Tests, and posts
SUCCESS or FAILED to the Webex space.

## Limitations

- IPv6 is reported only when your network provides it.
- Geolocation is approximate (city/region level) and comes from ipapi.co.
- The free ipapi.co tier is rate-limited; HTTP 429 is reported, not retried.
- The dashboard has no login and is meant for localhost or a lab network.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the branching strategy and review process.

## Data sources

[ipify](https://www.ipify.org/) · [ipapi.co](https://ipapi.co/api/) ·
[Webex for Developers](https://developer.webex.com/) · Map tiles © OpenStreetMap contributors
