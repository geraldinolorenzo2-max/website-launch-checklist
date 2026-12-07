# Website Launch Checklist

A practical go/no-go checklist for small-business websites. Copy it into a GitHub issue for each release, assign an owner per section, and record links or screenshots as evidence.

**Site:**  
**Launch owner:**  
**Release date:**  
**Rollback owner and backup location:**  

## Before launch

- [ ] Test the home page, a service page, and the contact page at phone and desktop widths. Check keyboard navigation, visible focus, and heading order.
- [ ] Submit a contact form with test data. Confirm the success message, inbox delivery, and CRM entry. Test an invalid email and a required field.
- [ ] Map retired URLs to their closest replacements and test redirects from the old site’s most visited pages.
- [ ] Confirm the production sitemap lists canonical, indexable URLs only. Keep staging out of search without blocking the live site.
- [ ] Run a mobile performance check on the home page and one landing page. Record the baseline and flag slow images, layout shifts, or delayed interactions.
- [ ] Test HTTPS and the redirect to the preferred hostname. Check for mixed-content warnings.
- [ ] Confirm the backup can be restored. Document the rollback procedure and who can run it.

## At launch

- [ ] Open the live site in a signed-out browser. Recheck navigation, contact buttons, and the real form destination.
- [ ] Confirm public pages return 200, moved pages redirect, and intentionally removed URLs return 404 or 410.
- [ ] Confirm key production pages are not marked noindex. Inspect the preferred URL in Search Console and submit the sitemap if needed.
- [ ] Trigger a test conversion and confirm it appears once. Check that consent settings work where required.

## The next business day

- [ ] Review form delivery, redirects, 404s, and indexing signals. Give each problem an owner and deadline.
- [ ] Close the launch issue only after every blocker is resolved or explicitly accepted by the launch owner.

## Go/no-go

Hold the launch if forms fail, important pages are inaccessible or accidentally noindexed, or the team cannot roll back. Log non-blocking improvements separately.

Prepared by [Mabrook Tech](https://mabrooktech.com/).
