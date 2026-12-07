# Spokane Asbestos Testing

City-specific asbestos testing referral website for Spokane, Washington.

This project uses a reusable, configuration-driven build process. City-specific settings are maintained in `site.config.json`, while shared website templates, assets and enquiry functionality remain in the project source.

## Project structure

- `site.config.json` — public site identity and city-specific configuration.
- `scripts/build-site.mjs` — native Node.js static-site build generator.
- `*.html` — source HTML pages.
- `assets/` — shared CSS and JavaScript.
- `functions/api/enquiries.js` — enquiry API endpoint.
- `migrations/` — D1 database schema migrations.
- `dist/` — generated website output; do not edit manually.

## Requirements

- Node.js 24 or a compatible modern Node.js release.
- No npm dependencies are required for the build process.

## Site configuration

Edit `site.config.json` to configure the website.

| Setting | Purpose |
|---|---|
| `siteName` | Public website name |
| `city` | City served |
| `state` | Full state name |
| `stateCode` | State abbreviation used in metadata |
| `domain` | Production hostname, without protocol or path |
| `publicPhone` | Public telephone number in E.164 format |
| `showPublicPhone` | Controls whether the public phone link appears |
| `analyticsId` | Google Analytics measurement ID |
| `turnstileSiteKey` | Cloudflare Turnstile public site key |
| `privacyEmail` | Public privacy contact email |

The public phone link appears in the navigation of all seven pages only when `showPublicPhone` is `true`. In that case, `publicPhone` must be a valid E.164 number. When the flag is `false`, the public phone link is omitted entirely.

The enquiry form's optional phone field is independent of this setting.

## Building the website

Generate a local preview:

```bash
node scripts/build-site.mjs --mode=preview
```

The preview build permits unfinished production settings. It omits domain-dependent files and removes unavailable analytics, Turnstile and privacy-contact elements where their configuration is blank.

Generate a production build:

```bash
node scripts/build-site.mjs --mode=production
```

Production builds validate the required domain, Turnstile site key and privacy email. Missing or invalid required settings cause the build to fail.

Both modes generate the website in `dist/`. Deploy the generated output, not the unprocessed source HTML.

The build process uses native Node.js modules and requires no installation step.

## Enquiry backend configuration

The enquiry API uses these Cloudflare runtime bindings and environment variables:

| Name | Purpose |
|---|---|
| `ENQUIRIES_DB` | D1 database binding for this site's enquiries |
| `TURNSTILE_SECRET_KEY` | Private Turnstile verification key |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account identifier |
| `CLOUDFLARE_EMAIL_API_TOKEN` | Private token used for email notifications |
| `ENQUIRY_NOTIFICATION_TO` | Enquiry notification recipient |
| `ENQUIRY_NOTIFICATION_FROM` | Configured notification sender |

Each city website should use its own D1 database while retaining the standardized `ENQUIRIES_DB` binding name.

Keep private credentials out of source control. Local development secrets belong in `.dev.vars`, which is excluded by `.gitignore`.

## Generated and local files

The following are intentionally excluded from version control:

- `dist/`
- `node_modules/`
- `.dev.vars`
- `.dev.vars.*`

The source HTML, configuration, build script, backend and migrations remain the maintained project files.

## Deployment status

The reusable build process and preview generation are implemented and tested. Production configuration, Cloudflare resources and deployment are still to be completed.
