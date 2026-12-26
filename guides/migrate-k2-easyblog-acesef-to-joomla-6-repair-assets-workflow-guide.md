# Migrate K2, EasyBlog & AceSEF to Joomla 6: Repair #__assets & Missing Workflows Safely

> Step-by-step guide to repairing broken Joomla #__assets nested-set trees, restoring #__workflow_associations rows, and moving K2, EasyBlog, and AceSEF

Upgrading a long-running Joomla 3 or 4 site to **Joomla 6** often runs into two separate headaches at the same time: abandoned third-party content tools like **K2, EasyBlog, AceSEF, and sh404SEF**, and subtle database corruption inside `#__assets` and `#__workflow_associations`. Fixing both cleanly in one repeatable workflow keeps your editorial backend healthy and protects your organic search traffic.

## Quick Answer: Safe Cutover Order

  - Audit `#__assets` nested-set bounds (`lft`, `rgt`, `level`, missing parents, duplicate roots) and check for articles missing `#__workflow_associations` rows first.

  - Run a **dry-run preview** against live legacy tables or a SQL `INSERT` dump before writing any articles to `com_content`.

  - Create linked `#__assets` and `#__workflow_associations` entries for every imported item so backend saving and ACL inheritance work immediately.

  - Backfill AceSEF / sh404SEF metadata and publish permanent **301 redirects** in Apache `.htaccess`, Nginx, or core `#__redirect_links`.

## Why #__assets Corruption Stops Joomla 6 Upgrades

Joomla tracks permissions and hierarchy using a nested-set tree in `#__assets`. If a single older component left a duplicate `parent_id = 0` root, a missing parent ID, or inverted `lft >= rgt` bounds, category permissions start leaking or throwing SQL errors when saving articles.

A safe rebuild never drops asset rows. Instead, it selects the canonical `root.1` node, breaks cycles and self-loops by attaching broken nodes safely back to root, and recalculates sequential `lft`, `rgt`, and `level` values inside a database transaction.

## Moving K2, EasyBlog, AceSEF & sh404SEF Without Installing Legacy Code

Installing outdated Joomla 3 extensions on a Joomla 5 or 6 staging site just to export content creates PHP 8.4 fatal errors and leaves extra clutter behind. Parsing exported SQL `INSERT` statements in pure PHP lets you inspect titles, aliases, intros, full text, meta descriptions, and old SEF paths without executing untrusted SQL or loading legacy plugins.

Once migrated, verify your remaining extensions with [FlexExt Upgrade Guard Pro](https://flexext.dev/en-gb/product/joomla-upgrade-guard-compatibility-scanner-pro) before turning off `plg_behaviour_compat`, and handle abandoned contact forms with [FlexExt Forms & Migrator Pro](https://flexext.dev/en-gb/product/joomla-forms-breezingforms-rsform-migrator-pro).

## Automated Tooling: Free Audit vs. Pro Repair & Migration

We built [FlexExt Assets Migrator (Free Starter)](https://flexext.dev/en-gb/product/joomla-assets-legacy-migrator-free) and [FlexExt Assets Migrator Pro](https://flexext.dev/en-gb/product/joomla-assets-legacy-migrator-pro) to handle the full audit, migration, and 301 redirect pipeline natively on Joomla 4, 5, and 6:

| Feature | Free Starter ($0) | Pro ($29 Special / $39 Reg.) |
| --- | --- | --- |
| #__assets & workflow doctor | Read-only audit | 1-click transactional rebuild & repair |
| Orphan article reassignment | Read-only list | 1-click bulk category reassign |
| K2 & EasyBlog migration | Unlimited dry-run, 3 items/run | Unlimited items + #__assets & workflows |
| AceSEF & sh404SEF recovery | Preview & max 5 CSV rules | Meta backfill + unlimited .htaccess, Nginx, CSV |
| Core #__redirect_links sync | Not included | 1-click duplicate-safe sync |

Try the seeded K2, EasyBlog, and AceSEF sandbox live on [j6-demo.flexext.dev](https://j6-demo.flexext.dev/administrator/index.php?option=com_flexext_legacymigratorpro&view=dashboard) (`demo` / `demo`), or review our [Joomla 5 to 6 pre-flight audit guide](https://flexext.dev/en-gb/blog/joomla-5-to-joomla-6-preflight-compatibility-scanner-bc-php-85-guide).

## Frequently Asked Questions

### Why do migrated K2 or EasyBlog articles not appear in Joomla 6 Articles Manager?

Joomla 4, 5, and 6 require every com_content article to have a matching record in #__workflow_associations with extension set to com_content.article. If a migration script inserts rows only into #__content, the backend list stays empty until those workflow rows are added.

### What causes broken lft and rgt values in the Joomla #__assets table?

Interrupted upgrades, direct SQL imports, or uninstalled legacy components can leave duplicate root nodes, missing parent_id references, or overlapping lft/rgt bounds. When that happens, Joomla fails to save articles, categories, or ACL permissions properly.

### Should I back up the database before rebuilding #__assets?

Yes. Always export a full SQL backup before modifying #__assets on a live site. Rebuilding inside a database transaction prevents partial writes, and testing the rebuilt tree on staging gives you an extra safety net.

### How does K2 migration handle trashed items?

Items marked with trash = 1 in #__k2_items should be skipped during migration so old deleted drafts do not clutter your Joomla 6 content categories or generate unnecessary 301 redirects.

### Can I migrate from a SQL dump without installing K2 or EasyBlog on Joomla 6?

Yes. A pure-PHP SQL INSERT parser reads exported #__k2_items, #__easyblog_post, #__acesef_urls, and #__sh404sef_urls dumps safely without installing unmaintained extensions or running untrusted SQL directly.

### How do I keep Google rankings after retiring K2 or AceSEF URLs?

Generate permanent 301 redirects mapping every old /item/{id}-{alias}, /blog/{permalink}, or legacy SEF URL to its new com_content URL. Export them to Apache .htaccess, Nginx return 301 blocks, or sync them into Joomla core #__redirect_links.

### What metadata can be recovered from AceSEF and sh404SEF tables?

You can extract historic URL pairs along with saved meta titles and meta descriptions, backfill metadesc and metakey fields on matching com_content articles, and retain the redirect map for crawlers.

### What is the difference between Assets Migrator Free and Pro?

Free Starter runs read-only #__assets and workflow audits, previews unlimited dry-runs, migrates up to 3 items per run, and exports up to 5 CSV redirects. Pro adds 1-click transactional repairs, unlimited migrations, metadata backfill, .htaccess and Nginx exports, core #__redirect_links sync, and run history.

### Does Assets Migrator Pro handle orphan articles pointing to deleted categories?

Yes. DB Doctor detects every com_content row whose catid no longer exists in #__categories and lets you reassign all orphaned articles to a valid category in one click.

### Which Joomla and PHP versions work with Assets Migrator?

Both Free and Pro run natively on Joomla 4.4, 5.x, and 6.x with PHP 8.1 through 8.4+. They use pure PSR-4 architecture without requiring the Backward Compatibility plugin or jQuery.

---

## Recommended CMS & E-Commerce Extensions

- **Secure Encrypted Downloads & Expiration Manager (OpenCart):** [https://flexext.dev/en-gb/product/secure-downloads-expiration-manager-opencart](https://flexext.dev/en-gb/product/secure-downloads-expiration-manager-opencart)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/migrate-k2-easyblog-acesef-to-joomla-6-repair-assets-workflow-guide](https://flexext.dev/en-gb/blog/migrate-k2-easyblog-acesef-to-joomla-6-repair-assets-workflow-guide)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

