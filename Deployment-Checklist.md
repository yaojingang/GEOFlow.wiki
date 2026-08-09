# Deployment Checklist

This page is not the full deployment manual. It is the practical checklist to run before and after going live.

## 0. Version and upgrade source

Before deploying or upgrading, confirm:

- the target version matches the repository `version.json`, GitHub Release, and Wiki changelog
- the release notes and upgrade guidance have been reviewed
- the database, uploads, and environment configuration are backed up, and the current commit is recorded
- the installation type is clear: fresh v2.3.0 installations may import the reference package, while existing sites retain their active theme, settings, authors, categories, and articles
- `php artisan migrate --force` and `php artisan geoflow:security-audit` will run after the code update, followed by a queue worker restart
- upgrades from earlier security releases include managed-image readiness and deletion-gate checks

## 1. Base environment

Confirm these conditions first:

- PHP version matches current public requirements
- PostgreSQL is reachable
- core extensions such as `curl` and `pdo_pgsql` are enabled
- Web, Scheduler, and Worker are all wired correctly
- server timezone is confirmed

For Docker-based deployment, also confirm:

- `docker compose` works normally
- container networking is healthy
- `postgres / redis / init / app / queue / scheduler / reverb` are running as needed

## 2. Environment variables and security items

Before production, check at least:

- Laravel `APP_KEY` has been generated and is not empty
- the default admin password has been changed
- `APP_URL` matches the real domain
- `ADMIN_BASE_PATH` has been reviewed; do not keep a predictable admin path if the site is public
- ports, reverse proxy, and HTTPS are configured correctly
- no real API keys are exposed in the repository or public pages

## 3. Database and runtime state

Confirm:

- database tables are initialized
- admin login works
- model, task, and material pages can read and write correctly
- Scheduler can enqueue jobs
- Worker can execute jobs
- public storage link works (`php artisan storage:link`)
- uploaded article images can be accessed under `/storage/uploads/...`
- logs do not show repeated runtime errors

## 4. AI model and generation pipeline

Before going live, verify at least one full generation chain:

1. model configuration saves successfully
2. at least one enabled chat model has a valid API key
3. if RAG is required, at least one enabled embedding model is configured and set as default
4. title generation works
5. body generation works
6. content lands in draft
7. review / publish workflow works

If you use reasoning models or smart failover, also verify:

- timeout rules match the model response profile
- fallback to secondary models actually works

## 5. Frontend output

Check at least these page types:

- homepage
- category page
- article page
- archive page

Also verify:

- `title / description / keywords`
- Open Graph
- structured data
- article images and list summaries
- Markdown output, especially headings, lists, tables, and images
- theme switching does not break the data contract

## 6. Admin and update reminders

Confirm:

- admin language switching persists across pages
- the first-login welcome page does not appear after dismissal unless a new version requires it
- GitHub version update checks are enabled or intentionally disabled
- notifications show a visible indicator when `version.json` reports a newer version

## 7. Content quality and knowledge assets

At the business level, verify:

- the knowledge base is real and reviewable
- prompts do not encourage false or empty content
- task goals are clear
- output has a review or spot-check process

The threshold is not “it generates.” The threshold is “it generates something worth trusting.”

## 8. Monitoring and rollback readiness

Before launch, prepare:

- how to inspect logs
- how to trace task failures
- how to pause tasks
- how to disable a problematic model
- how to switch back to the default frontend

If you use theme packages:

- keep the default frontend available
- keep preview routes available
- confirm that admin can switch back quickly

## 9. Recommended rollout order

The safest order is:

1. validate locally or in staging
2. run a small real-content validation cycle
3. then expose the production domain
4. only then increase task volume and automation scope

Do not start with:

- large concurrent task volume
- many providers at once
- multiple template switches at once
- large batches of unreviewed content

Stability should come before scale.
