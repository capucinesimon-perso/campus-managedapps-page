# Winter Live Choixpeau Quiz — migration notes

## What is migrated in this version (v1)

- The quiz experience is now a standalone HTML app (`index.html`) hosted on GitHub Pages.
- The result logic maps participants to one of 4 houses:
  - `hippogriffe`
  - `centaure`
  - `chouette`
  - `licorne`
- A scoreboard is included in the page.

The castle and house crests in `assets` are reconstructed from saved captures of the live quiz. They are served locally because the original asset host requires sign-in. The standalone page does not include the Managed Apps account menu.

## Data audit findings

- Original runtime app URL:
  - `https://play.preview.managedapps.cloud.microsoft/apps/da782e73-2d19-424e-afca-50b883977eb7`
- Counter list in SharePoint site `Communication interne`:
  - List name: `resultatsmaisons0b5b70`
  - Display name: `resultats-maisons-0b5b70`
  - URL: `https://microsofteur.sharepoint.com/teams/Communicationinterne349/Lists/resultatsmaisons0b5b70`
- Relevant field:
  - `Maison` (choice): `hippogriffe`, `centaure`, `chouette`, `licorne`

## Why live SharePoint write-back is not in v1

GitHub Pages runs as a static public site and does not provide a trusted backend.
Writing directly to the SharePoint list from the browser requires a dedicated Azure AD app registration, consented Graph permissions, and a robust auth flow.

## Recommended phase 2 (production migration)

1. Add a secured API layer (Azure Function / Power Automate HTTP endpoint) to receive `{ maison }`.
2. Keep SharePoint writes server-side only.
3. Keep the GitHub page as frontend UI.
4. Add optional read endpoint for live leaderboard.
