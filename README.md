# Wardrobe-WiZzz
### AI-Powered Fashion Intelligence, Computer Vision & Digital Collection Platform

Wardrobe-WiZzz is envisioned as a comprehensive fashion-technology platform—not simply a digital wardrobe or outfit-combination app. It brings together computer vision, fashion-specific machine learning, adaptive recommendation intelligence, personalized styling, and digital collection management in one connected ecosystem.

The platform's purpose is to understand fashion pieces, build structured knowledge from visual and fashion data, learn the relationships between garments and styles, and turn that intelligence into useful, personalized styling decisions. The digital wardrobe is the collection layer; the fashion intelligence engine is what makes the platform more than a catalog.

## Full Product Vision

### 1. Computer Vision & Garment Understanding
- Analyze clothing images to recognize garments and identify meaningful visual attributes.
- Extract characteristics such as garment category, dominant colors, patterns, silhouette, material cues, and other fashion-relevant features.
- Convert visual input into structured fashion data that can be searched, organized, and used by downstream recommendation systems.
- Support a consistent garment-understanding pipeline that can evolve as fashion datasets and models improve.

### 2. Fashion-Specific Machine Learning & Adaptive Intelligence
- Build machine-learning capabilities around fashion data rather than relying on generic image labels alone.
- Use curated and structured fashion datasets to learn garment attributes, compatibility patterns, style relationships, and recommendation signals.
- Develop adaptive learning mechanisms that can use user interactions, preferences, and feedback to improve future recommendations.
- Treat model evaluation, dataset quality, feedback quality, and controlled model updates as core parts of the platform.

### 3. Intelligent Outfit & Compatibility Engine
- Generate complete outfit combinations from a user's own collection.
- Evaluate combinations across color harmony, garment roles, layering, style compatibility, occasion, season, warmth, and weather.
- Combine fashion-domain rules and learned signals into explainable recommendation results.
- Rank alternatives and communicate why an outfit works, not just return a list of clothing items.

### 4. Personalized AI Stylist
- Translate a user's preferences, wardrobe, context, and feedback into tailored styling guidance.
- Support outfit discovery for different occasions, aesthetics, seasons, and practical constraints.
- Make recommendations feel like a coherent personal styling experience rather than a generic product filter.
- Connect stylist interactions to the platform's fashion knowledge and recommendation capabilities.

### 5. Digital Fashion Collection & Wardrobe Management
- Let users build and maintain a structured digital collection of their fashion pieces.
- Organize garments by category, color, brand, season, style, material, fit, and other useful attributes.
- Search, filter, review, and understand a collection as a whole.
- Use the collection as the personal data foundation for recognition, styling, recommendations, and wardrobe insights.

### 6. Connected Fashion Intelligence Platform
These capabilities are intended to work together as one system: visual garment understanding enriches the collection; the collection supplies context to the recommendation engine; fashion datasets and learned models improve compatibility intelligence; and the stylist turns those results into useful guidance. Weather and occasion context make recommendations more practical.

## Current Published Implementation

The complete platform vision describes the intended product scope. The sections below distinguish capabilities verified in the current public `main` branch from the broader product architecture still being developed. The full vision should not be mistaken for a claim that every model, pipeline, or user-facing workflow is already deployed.

## Implemented

- JSON account registration/login, JWT bearer authentication, and owner-scoped
  clothing CRUD in the backend.
- Shared category, brand, color, and material catalog reads. All seven exposed
  catalog mutations currently fail closed: unauthenticated requests receive 401;
  active authenticated users receive 403. There is no administrator bypass.
- Heuristic outfit scoring using garment, color, style, occasion, season, warmth,
  and optional manual or city-based weather context. City weather uses Open-Meteo.
- A Flutter client with login/registration, wardrobe listing/search/filtering,
  outfit recommendations, adaptive navigation, and loading/error/empty states.
- Native secure token storage and browser memory-only sessions. The Flutter UI
  does not yet provide clothing creation/editing/deletion or image uploads.
- An offline research validator and lexical query CLI. It preserves source
  references and uncertainty; it does not establish factual truth or training rights.

Legacy image uploads return **503 before body parsing**. Public `/uploads/` access
returns **404**. Existing local photos remain on disk; private image handling is
unfinished.

## Technology Foundation & Development Scope

The current published application foundation uses Python, FastAPI, SQLAlchemy,
PostgreSQL, Alembic, and Flutter/Dart. Use the root `requirements.txt` for the
backend environment; the older `backend/requirements.txt` does not include every
current dependency. Flutter and browser-tool dependencies have their own lockfiles.

The broader Wardrobe-WiZzz architecture is centered on fashion-specific computer
vision, machine learning, adaptive personalization, a recommendation engine, and
collection intelligence. The current public checkpoint already contains substantial
fashion-domain recommendation logic: color analysis and compatibility, garment-role
matching, style and occasion compatibility, season and warmth suitability, and
weather-aware outfit generation. These implemented components provide a meaningful
fashion-intelligence foundation.

The current published `main` branch does **not**, however, establish a deployed
computer-vision recognition pipeline, trained production recommendation model,
automated model-training/retraining workflow, or feedback-driven self-learning loop.
Those capabilities must be represented as the broader product architecture until
their implementation and integration can be verified in the repository. The offline
fashion research foundation is a separate research/validation tool; it is not itself
a production training pipeline. Native-device validation and release signing also
remain incomplete.

## Local development

See [the Flutter setup guide](frontend/README.md) for client commands, API URLs,
contracts, token behavior, and the loopback preview proxy. The proxy is a development
utility, not a production server. Release builds require an explicit HTTPS API URL.

Backend configuration comes from an ignored local environment file containing
`DATABASE_URL` and `JWT_SECRET_KEY`; [the example](backend/.env.example) contains
placeholders only. Supply your own values locally and restrict file permissions.
Never copy credentials from old commits or place secrets in Flutter defines.

With an existing configured Python environment and an already provisioned database,
the launcher is:

```powershell
backend\venv\Scripts\python.exe -u -B tools/run_backend.py --env-file backend/.env.local --port 8000
```

Choose the environment and a free port deliberately; this command is not an
instruction to interrupt an existing server. Startup does not create tables or run
migrations. Database provisioning, migrations, and data changes need separate review.
The launcher defaults to `.env.local` when no `--env-file` is supplied.

## Verification and integration boundaries

Safe automated suites cover backend routes/ORM against new in-memory SQLite,
Flutter unit/widgets with injected HTTP/storage, mocked proxy I/O, integration
configuration guards, and offline research fixtures. These suites do not modify the
existing PostgreSQL databases.

From `backend/`:

```powershell
venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

From the repository root:

```powershell
backend\venv\Scripts\python.exe -B -m unittest discover -s tools -p 'test_*.py' -v
backend\venv\Scripts\python.exe -B -m unittest discover -s frontend/tool -p 'test_*.py' -v
```

Flutter analysis/test commands are in its setup guide. Local real HTTP/PostgreSQL
and browser flows have also been exercised, but historical milestone results are
not a fresh-clone, production, or native-device certification.

**Write-based integration runners and the database bootstrap are excluded from this
publication.** Their previous guards did not establish the running API's database
before its first write, and local credentials shared superuser access. Safe local
configuration parsing and read-only target checks are retained in separate modules;
they do not authorize fixture writes or prove the API's live database identity.
Reintroducing write runners requires reviewed least-privilege roles and pre-write
attestation. Existing tracked database administration scripts are not startup or
test commands and must not be run without separate authorization.

## Offline fashion research

`tools/fashion_research.py` and its synthetic tests are included. The two local
research JSON collections are deliberately excluded pending redistribution-rights
review. To use separately approved inputs with the required filenames:

```powershell
backend\venv\Scripts\python.exe -B tools/fashion_research.py --research-dir C:\path\to\approved-inputs validate
backend\venv\Scripts\python.exe -B tools/fashion_research.py --research-dir C:\path\to\approved-inputs query "Dior" --kind candidate
```

Without those inputs, corpus queries cannot run; the fixture-based tests still can.
Discovery candidates are not verified brands, and source accessibility is not a
license to redistribute content or train models. See the [research foundation and
proposal](docs/FASHION_INTELLIGENCE_FOUNDATION.md).

## Security and publication status

The previously exposed local database password has been rotated and rejected in
fresh connection checks. The running local API rejects the historical JWT signing
key. That verifies the inspected local instance, not other machines or deployments.
The historical uploaded image was removed from rewritten `main` history at
`0dd5db77bc334b09a96f6c467c5a13df9bdb71a8`. External clones, forks, or GitHub caches
may retain copies. Retired credential literals still exist in historical code;
never reuse them.

Production gaps include mandatory JWT expiration claims, inactive-user login
rejection, registration validation, rate limiting, least-privilege database roles,
integration isolation, private media handling, and recommendation resource bounds.
Do not expose this development checkpoint as a production service.

This README is the current summary of the implementation published on `main`. The
[roadmap](docs/ROADMAP.md) is a planning document that preserves a historical feature
checklist; its unchecked boxes should not be treated as a live inventory of current
functionality. Use the implemented-scope section above as the reference for what this
published checkpoint currently provides. The [engineering principles](docs/ENGINEERING_PRINCIPLES.md)
and [contributor instructions](AGENTS.md) describe the next review gates. Milestone
reports retain their original dated context and may describe superseded local
processes, counts, or blockers.
