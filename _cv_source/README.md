# Public CV download

The download at `assets/pdf/Tugnetti_CV.pdf` is based on the English CV prepared for Fintech Recruits 2026 and selected by Alessandro on 29 October 2026. The public copy removes the phone number and telephone link. It contains the approved photo, three education entries, certificates and three research entries, with no PhD entry or target-role heading. The complete web CV retains its broader background independently.

The editable sources remain in `JobApplication/jobapplication/data/sources/lhoft-fintech-recruits-2026-en/`. The reviewed original is `JobApplication/jobapplication/archive/lhoft-fintech-recruits-2026-en/CV Tugnetti_en.pdf`, relative to the parent `CODEX_projects` folder. `_cv_source/build.json` records this provenance, the PDF hash and structural checks. The archive preserves the original application export.

## Update and verify

Generate and visually review future revisions in JobApplication using its approved one-page CV renderer. Omit the phone number and telephone link from the public export, then import the reviewed PDF without changing its bytes:

```sh
python3 bin/build_public_cv.py --import-pdf "../JobApplication/jobapplication/output/public-cv.pdf"
npm run cv:check
```

The import and CI check require Python with pypdf. Checks pin the exact PDF hash and verify one A4 page, the English CV sections, and the absence of the phone number and telephone links. `npm run cv:build` validates imported mode without overwriting the selected download. Website resume edits cannot regenerate this PDF.

## Previous renderer

The retained local TeX, selection, class and fonts belong to the superseded public-only renderer. They are inactive while `build.json` uses `imported-jobapplication` mode. Git preserves its former PDF and build manifest. The retained YAAC class credits Christophe Roger and includes its LPPL 1.3c-or-later license notice; font notices remain unchanged.
