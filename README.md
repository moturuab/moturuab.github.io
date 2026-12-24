# Abhishek Moturu — personal website

Static website for https://moturuab.github.io/, hosted with GitHub Pages. It uses plain HTML, CSS, and JavaScript. No package installation or build step is required.

## Preview

Open `index.html` in a browser. For a local server, run this from the repository root:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Check both `index.html` and `cv.html`, including a narrow mobile window, before publishing.

## Files to edit

- `index.html`: introduction, featured event recording, affiliations, selected experience, recent research, and governance resources.
- `cv.html`: detailed web CV, complete citations, teaching, awards, and service.
- `Abhishek_Moturu_CV.pdf`: downloadable CV; replace this file using the same name.
- `assets/css/styles.css`: shared design, responsive rules, and print styles.
- `assets/js/main.js`: navigation, optional publication search and status filters, and print behavior.
- `sitemap.xml`: update `lastmod` when page content changes.

The recent research list is static HTML, so it remains readable with JavaScript disabled. Search and filters are enabled only after their handlers attach. Homepage entries use `data-publication="published"`, `"report"`, or `"preprint"`. The homepage does not display the manuscripts section or its filter. The Reports & frameworks category identifies institutional resources separately from journal and workshop papers. The global framework paper has a `data-search` attribute containing the full author list because its visible citation abbreviates the authors. Update that attribute if the author list changes.

When adding a paper, update both its homepage entry and full citation in `cv.html`. Use publisher records for final titles and publication details, and identify preprints, workshops, and unpublished manuscripts explicitly. The homepage uses the conference/online year for *Pain in 3D* (2026), while the full CV records the publisher's formal proceedings citation year (2027) with an explanation. LiLAW's first public preprint year is 2025, with a 2026 revision.

The current PDF is dated December 17, 2026. Keep the filename `Abhishek_Moturu_CV.pdf` and use `Abhishek_Moturu_CV.pdf?v=2026-12-17` on both pages. When replacing the PDF, update the version in both links to match the date on the new CV. The buttons read “Download CV” and “Download PDF”.

## December 24, 2026 update

- Moved *Population Fidelity* into publications on both pages. The CV lists the International Conference on Learning Representations (ICLR) and links to the [arXiv copy](https://arxiv.org/abs/2609.36253).
- Added the separate *popfidelity* toolkit manuscript to the web CV under submissions. The PDF provides no public link for the toolkit.
- Updated the introduction, affiliations, and structured data. Listed UHN KITE and SickKids separately to show their different start dates.
- Updated the PDF links, both page footers, and both sitemap dates.

## December 4, 2026 update

- Removed the date from both CV download button labels.
- Linked the new paper to its verified arXiv preprint, https://arxiv.org/abs/2612.04885v1, in the homepage and detailed web CV.
- Added “When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses” at the top of the homepage Preprints list, with all eight authors, the year 2026, and the supplied “In submission” status.
- Preserved the existing full citation in the detailed web CV and updated the homepage date and sitemap.

## December 3, 2026 update

- Added manuscripts on postgraduate medical AI education, macular hole surgical outcomes, and demographic representation in synthetic survey responses to the detailed web CV, with their full author lists. Removed the homepage manuscripts section and its filter.
- Updated the dermatology paper's title, author list, and JMIR Dermatology publication status.
- Replaced the governance manuscript entry with the released Healthcare AI Governance Framework under Reports & frameworks, linked to the current framework, overview, and slide resource page.
- Added the OHA presentation/panel, AGE-WELL Ottawa, and International Conference on Residency Education, plus newly listed historical events and media coverage.
- Updated T-CAIREM's international collaboration, research summaries, the MSc co-supervision detail, and Robertson Davies Library donor activity.
- Updated CV download links, visible December labels, page dates, and sitemap. Preserved the October event feature and subsequent user edits.

Sources for public governance resources:
- https://tcairem.utoronto.ca/t-cairem-tahsn-ai-healthcare-community-practice
- https://tcairem.utoronto.ca/news/operationalizing-ai-governance-ontario-hospitals-presentation-panel-nov-27
- https://tcairem.utoronto.ca/news/t-cairem-releases-free-ai-governance-framework-help-hospitals-adopt-ai-safely-and-effectively

## October 12, 2026 update

- Featured the October 8 panel, AI and the Future of Healthcare, directly below the homepage introduction, with a responsive YouTube player and a direct recording link.
- Identified Abhishek as organizer and moderator, named panelists Anna Goldenberg, Muhammad Mamdani, and Fahad Razak, and noted remarks by Vijay Thanigasalam.
- Added an Events navigation link and a web CV entry; preserved the existing site design and prior CV updates.
- Updated the page dates and sitemap. The downloadable CV PDF is unchanged.

Event details: https://masseycollege.ca/events/ai-and-the-future-of-healthcare/
Recording: https://www.youtube.com/watch?v=ZNbU-cyp2ak

The video is loaded lazily from YouTube's privacy-enhanced embed domain, with no autoplay. The direct YouTube link remains available if embedding is blocked. On small screens the video and description stack vertically; printed copies show the recording URL instead of the player. No new JavaScript or build dependencies are required.

## October 8, 2026 update

- Added Population Fidelity with its full author list, arXiv link, and submission status.
- Renamed A Pan-Canadian Plan for AI Education to Towards Sustainable AI Literacy and recorded its intended Nature Communications submission.
- Added the intended npj Digital Medicine submissions and collection names for the governance and literacy frameworks; updated LiLAW's ICLR submission status.
- Added the current AI and Human Societies Group co-chair role (September 2026 onward), clarified TAHSN governance/literacy leadership, and updated both page dates and the sitemap.
- Included the October 7 CV PDF exactly as supplied. Existing awards, design, and publisher-corrected citations are retained.

## Publish

The repository uses the `master` branch. If GitHub Pages deploys from the root of `master`, pushing to that branch publishes the changes.

After copying the updated files into the repository, check the preview and review the changes.

```sh
cd "$HOME/Desktop/moturuab.github.io" &&
git status --short &&
git diff --check &&
git diff -- index.html cv.html sitemap.xml README.md
```

When ready to publish, include the updated PDF alongside the site files.

```sh
cd "$HOME/Desktop/moturuab.github.io" &&
git add -- index.html cv.html sitemap.xml README.md Abhishek_Moturu_CV.pdf &&
git commit --only -m "Sync website with December 17 CV" -- index.html cv.html sitemap.xml README.md Abhishek_Moturu_CV.pdf &&
git push origin master
```

Only commit files you intend to publish. The `.git` directory is repository metadata and should never be copied from a downloaded update bundle into another checkout.
