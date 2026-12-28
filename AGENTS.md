# Working on Zefang Liu’s homepage

This is a personal Jekyll site based on [Academic Pages](https://github.com/academicpages/academicpages.github.io). English is the default language. Keep the Simplified Chinese homepage and publications archive under `/zh/` in sync with their English counterparts.

## Scope

- Treat requests for a review, recommendation, or plan as read-only. Edit files when the user asks for changes.
- Keep template updates separate from publication and profile edits. Use dated branches such as `chore/template-YYYYMM` and `docs/publications-YYYYMM`.
- Check `git status -sb` before editing. Preserve unrelated work. Commit, push, or publish only when requested.

## Template updates

- Compare upstream changes with the local implementation and port relevant fixes. Preserve the site settings, navigation, custom publication layouts, and existing URLs.
- The December 2026 review compared against upstream `c433dbd`. Only selected fixes were applied. Recheck older changes if needed.
- Edit JavaScript sources under `assets/js/` and run `npm run build:js` to regenerate the tracked `main.min.js`. Avoid hand-editing generated files.

## Chinese pages

- Use `lang: zh-CN` on Chinese pages and reciprocal `alternate` paths on translated page pairs. Keep English URLs stable.
- Keep one publication record per paper. Add a short `excerpt_zh` alongside `excerpt` when available. Keep original titles, author names, venues and citations. Use `venue_zh` for Chinese venue names, retaining acronyms and workshop designations. Add a Chinese title and research summary in `_pages/zh/publication/<id>.md` with layout `paper-zh` and `alternate` set to the English permalink. Missing translations fall back to English.
- Maintain dates and both language versions of work and education labels in `_data/experience.yml`.
- Check `/zh/`, `/zh/publications/` and switching languages both ways when changing shared templates or translations.

## Publications

- Both the homepage and the publications archive read from `_publications/`. Follow the existing front matter and highlight Zefang Liu in the author list.
- Verify attribution, author order, and venue against the user's records and primary sources. Distinguish preprints, workshops, and main conferences.
- Update existing entries in place when a paper is published. Preserve permalinks and links to posters, slides, code, and datasets.

## Verification

- Run `bundle exec jekyll build` and `git diff --check`. Keep `_site/` out of version control.
- Check the homepage, `/publications/`, and an affected paper page. For navigation changes, test narrow and wide screens, keyboard controls, and both color themes.
