# Website maintenance

## Keep related content synchronized

The site owner requires additions, removals, and edits to be synchronized across
all relevant representations. Do not treat an update to one page as completion.

For publication changes, check and update as applicable:

- `publication/index.html`: paper entry, authors, venue, year, presentation labels,
  PDF link, and Cite button.
- `index.html`: the corresponding homepage news item.
- `post/index.html`, news pagination, and the corresponding `post/` detail page:
  paper lists, announcement titles, counts, labels, and congratulations.
- Existing publication detail pages, `cite.bib` files, and source records.
- Existing search-index, RSS, sitemap, and structured metadata records affected
  by the change. Do not add sitemap URLs for nonexistent detail pages.

Apply the same principle to member and resource changes wherever their content
is repeated. Preserve consistent visibility when hiding or restoring content.

Before committing, verify the affected pages agree, counts and links are correct,
and additions are not duplicated or removals left visible elsewhere. Check both
Publications and news explicitly even when the request names only one of them.

The site is maintained as static HTML. Update the actual files in this checkout.
Keep user-provided originals in the untracked `tmp/` directory out of commits.
