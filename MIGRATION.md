# al-folio migration

This preview migrates this site's bundled al-folio layout/runtime to the [al-folio v1.2 release](https://github.com/alshedivat/al-folio/releases/tag/v1.2), using `al_folio_core` 1.0.15 and the plugin versions pinned by the upstream release. The reproducible Ruby dependency set is checked in as `Gemfile.lock`.

## Site-specific behavior retained

- The custom domain, homepage, profile and student pages, BibTeX and citation snapshot, PDFs, images, and content collections are retained. The standalone CV is still unpublished and the homepage continues to offer the existing English résumé PDF.
- The publications query continues to select only `@article[cui_role]`; the current output has 54 records. The Scholar badges still use the site's last saved Google Scholar data.
- The existing citation-update workflow and Python script are retained, not replaced by the upstream workflow. The upstream v1.2 updater still uses the same Google Scholar script and 90-second timeout; updating the theme does not solve upstream availability.
- Old copies of gem-owned layouts, includes, Sass, plugins, and runtime assets have been removed. The temporary upstream Bootstrap compatibility layer is enabled for existing page markup. Audit the markup before upgrading past the compatibility window.

## Validation

Run `bundle exec al-folio upgrade audit`, `bundle exec al-folio upgrade overrides audit`, `bundle exec jekyll build`, and `npm exec -- prettier . --check`. Run the site link check against the generated HTML. Keep the preview separate from the public deployment until it has been approved.
