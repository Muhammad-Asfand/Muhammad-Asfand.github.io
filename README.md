# Muhammad Asfand Hafeez | Academic homepage

A redesigned, self-contained academic website prepared from the supplied profile code and updated CV. It is ready to use with GitHub Pages or another static web host.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete website, including styles, publication data, and interactive features. |
| `assets/Muhammad_Asfand_Hafeez_CV.pdf` | The CV linked by the Download CV button. |
| `.nojekyll` | Keeps this plain HTML site from being processed as a Jekyll site. |
| `README.md` | Setup and editing notes. |

There is no build step, package installation, framework, analytics, or external font dependency. The page uses system fonts and inline SVG graphics.

## Preview the page

Extract the ZIP and open `index.html` in a browser. Keep the `assets` folder beside it so the CV link works. Search, filters, and theme controls work locally. Clipboard access can depend on browser permissions when a file is opened directly; citations also remain available as selectable text.

## Update an existing GitHub Pages website

1. Keep a copy of your existing website before replacing files.
2. In the folder currently used to publish your site, replace `index.html` and add the included `assets` folder and `.nojekyll` file. The publishing folder may be your repository root, a `docs` folder, or the output used by an existing workflow.
3. Keep existing custom-domain settings, `CNAME`, and deployment workflows unless you intend to change them. This package does not need changes to those settings.
4. Commit the updated files and check the deployment in your repository's **Settings > Pages** or its existing Actions workflow.
5. Open the published site and check the CV download and publication links.

Upload the extracted files, rather than the ZIP itself. The `index.html` file belongs at the top level of the folder that GitHub Pages publishes. You may keep this README in the repository or omit it from the published folder.

GitHub's official setup guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

This package prepares the site files. It does not push changes to a repository or publish a live website.

## What changed

- A light layout with navy and teal accents, a dark-mode option, larger typography, and responsive navigation.
- A concise research introduction and dedicated sections for publications, experience, education, teaching, service, training, awards, and contact information.
- All 22 publication entries from the current CV: 15 journal articles, three conference entries, and four preprints. The conference entries include two published papers and one accepted paper. Accepted work and preprints are labeled explicitly.
- Six selected publications for an initial overview, with filters and search for the complete list.
- Expandable, copyable citations, working paper links, and a bundled CV download.
- Corrected appointment dates, including Kansas State University in January through July 2024 and Florida Atlantic University from August 2024.
- Updated academic service, certifications, awards, and the expected Ph.D. completion date of July 2027.
- Keyboard focus indicators, a skip link, reduced-motion support, and a print layout. Core content and all publications remain available without JavaScript.

The page uses the supplied Google Scholar and LinkedIn links. A GitHub profile button has not been added because the old code contained a placeholder rather than a confirmed account URL.

## Update the content later

### Biography, experience, and other sections

Edit the relevant text directly in `index.html`. Each main section has an identifiable ID, such as `research`, `publications`, `experience`, `teaching`, `service`, or `contact`. Keep dates and publication statuses consistent with your CV.

### Publications

Publication entries appear between the `PUBLICATIONS_START` and `PUBLICATIONS_END` comments. Each entry is an `<article>` with a unique ID and these attributes:

- `data-type`: `journal`, `conference`, or `preprint`.
- `data-status`: `published`, `accepted`, or `preprint`.
- `data-selected`: `true` for a featured paper, otherwise `false`.
- `data-tags`: searchable topic words.

To add a publication, copy an existing entry and update its ID, attributes, year, title, author list, venue, link, visible status, and citation text. Keep the citation text consistent with the visible record. Update the publication-count labels and the research-record figures when totals change. If an accepted paper becomes published, update both the status attribute and the visible badge.

The search checks the text and topic tags of every publication. Typing a search opens the full list; choosing a type filter then narrows those results. Clearing filters returns to all publications.

### CV

Replace `assets/Muhammad_Asfand_Hafeez_CV.pdf` with your newer PDF, using the same filename. Alternatively, change the CV links in `index.html` to match your preferred filename.

The bundled CV retains the text and appearance of the supplied PDF. Two link annotations for the APQKE-DR entry were corrected because they pointed to the HDKEM paper. They now lead to https://arxiv.org/abs/2611.32024. The original uploaded PDF was not overwritten.

### Colors and theme

The CSS near the top of `index.html` defines the light theme in `:root` and the dark theme in `[data-theme="dark"]`. Change those color variables to adjust the palette. The theme toggle stores only the visitor's theme preference in the browser.

### Contact and profile links

Search for the existing email address, phone number, Google Scholar URL, or LinkedIn URL in `index.html` to update the corresponding links. Add a GitHub link only after inserting the actual account URL.

## Checks completed

- Browser review on desktop and at phone and tablet layout widths, including a 320-pixel frame.
- Mobile menu, section navigation, publication search, filters, empty results, citation copying, dark mode, and CV download.
- No horizontal overflow at the reviewed widths.
- JavaScript syntax, unique HTML IDs, internal anchor targets, and bundled asset paths.
- Publication counts and statuses checked against the current CV.
- The bundled CV's rendered pages and extracted text match the supplied PDF; only the paper-link destinations described above changed.

External publisher and social-profile availability can change independently of this website.
