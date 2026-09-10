# Kitchen Privacy Policy

*Last updated September 10, 2026*

Kitchen is a household cookbook app. It is a client for a server that you,
or someone in your household, run — there is no company behind it
collecting your data, no ad network, and no analytics pipeline. This policy
explains what the app handles, and where it goes.

## Who this is

Kitchen (the mobile app) connects to a Kitchen server — open-source
software that a household deploys and operates for itself. This
installation's server is operated by the household that set it up; the
contact for questions about it is vrsr.dev@freemail.hu. Nobody else has
access to it, and nothing you enter in the app is sent anywhere except to
that server.

## Data the server stores

- **Account** — a username, a password (stored hashed, never in plain
  text), and an email address only if you choose to add one for account
  recovery.
- **Recipes and photos** — whatever your household types in, imports from a
  web page, or photographs: titles, ingredients, steps, tags, and any
  picture attached to a recipe.
- **Meal plans and cook history** — what was planned for which day and
  meal, and a record of what was actually cooked, used to build the
  household's own insights dashboard.
- **An AI API key, if you add one** — a Gemini API key you bring yourself,
  encrypted at rest. It is used only to call Google's Gemini API on your
  behalf when you use the cooking assistant — see below.

## What this app does not do

- No analytics or usage tracking of any kind — nothing about how you use
  the app is recorded or reported anywhere.
- No advertising, and no advertising identifiers are read or sent.
- No data is sold, shared, or licensed to anyone. It is not a business
  asset — it stays in your household's own database.
- No third-party crash reporting or fingerprinting SDKs are bundled with
  the app.

## The one third party: Google's Gemini API

If your household adds a Gemini API key, using the assistant sends your
message and the relevant recipe text to Google's Gemini API, under
Google's own terms and privacy policy, in order to answer you. This only
happens when you actively use the assistant, and only if a key has been
added — a household with no key has no assistant to use. Nothing else in
the app talks to Google or to any other outside service.

## Where it's kept, and for how long

Everything lives in the Postgres database and object storage that the
server operator runs, for as long as the household keeps it there. A full
export of the household's cookbook — recipes, tags, and everything else —
can be downloaded as a single file at any time from inside the app, and an
account or a whole household can be deleted by its operator, which removes
its data from the server.

## Children

Kitchen is a household organizing tool, not a service aimed at children,
and account creation on this installation is invite-only — by the
household that runs it, not by us.

## Changes

If what the app collects changes, this page will be updated and the date
above will change with it. Since the app is self-hosted, there is no
mailing list to notify — check back here if you want to know what changed.

## Contact

Questions about this policy or this installation: vrsr.dev@freemail.hu
