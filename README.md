# Breaking News

Investment breaking news and event intelligence for US and Korean markets.

## Structure
- `index.html`: searchable event archive and list page
- `data/events.json`: event metadata consumed by the list page
- `events/`: one standalone HTML report per verified event
- `templates/event-template.html`: reusable detail-page template
- `assets/`: independent styles and list-page behavior

## Event data schema
Each item in `data/events.json` should include:
- `id`: stable unique identifier
- `title`, `summary`
- `market`: `US`, `KR`, or `GLOBAL`
- `category`: `semiconductor`, `ai`, `corporate`, `policy`, `supply-chain`, or `other`
- `status`: `NEW`, `ONGOING`, `RESOLVED`, or `WITHDRAWN`
- `occurredAt`, `updatedAt`: ISO 8601 timestamps with timezone
- `tickers`, `keywords`: arrays of strings
- `url`: relative path to the standalone report, e.g. `./events/2026-12-08/example.html`

Only add events after checking material facts and source links. Separate confirmed facts from interpretation and unverified claims. Update an existing event record when its status changes rather than creating duplicate entries for every follow-up.

## GitHub Pages
Publish from the `main` branch, root (`/`).