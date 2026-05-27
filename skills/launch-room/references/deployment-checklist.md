# Deployment Checklist

## Before Deploy

- Tests pass.
- Environment variables set.
- Database migrations reviewed.
- Backups or rollback path ready.
- Error monitoring configured.
- Analytics configured.
- Security-sensitive routes checked.

## During Deploy

- Deploy from known branch or release.
- Run migrations carefully.
- Verify core flow.
- Check logs.
- Confirm public pages load.

## After Deploy

- Smoke test critical paths.
- Monitor errors.
- Confirm tracking.
- Check mobile.
- Document known issues.

## Rollback

- Know the previous version.
- Know how to revert migration or disable feature.
- Have owner available during launch window.
