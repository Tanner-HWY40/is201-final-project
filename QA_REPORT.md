# IS 201 quality assurance report

## Local browser results

Headless Chrome loaded the homepage, résumé, and simulator at 375, 768, 1024, and 1440 CSS pixels. The automated pass checked for horizontal viewport overflow, invalid fragment targets, and broken image states. Bootstrap loaded and the mobile menu opened and closed when a section link was clicked. Representative screenshots were reviewed. A dark gradient was added behind desktop navigation to improve text readability over the photograph.

The simulator produced $24,862 of Year 1 cash flow with default assumptions. Its monthly payment was checked against an independently computed amortization formula, and the initial investment matched $155,000. An 18-month zero-interest example produced $250,000 in Year 1 debt service, $125,000 in Year 2, and zero thereafter. The checks also covered a full cash purchase, zero down and zero initial cash, losses, a $1 trillion purchase input, invalid and empty inputs, slider synchronization, optimistic scenario selection, negative cash flow messaging, and reset. The browser reported no uncaught JavaScript exceptions in this run.

A separate temporary HTML fixture confirmed that the REI YouTube embed played and Tableau's Top Ski Resorts workbook emitted its first-interactive event. A worksheet change from Best Week to Best Resort succeeded. The workbook appears wider than the preview area at its default internal layout. Review the final embed at phone width and keep any necessary horizontal scrolling inside the visualization wrapper. The 960 × 720 scratch photograph was checked locally as a JPEG.

## Public progress build

GitHub Pages serves the approved progress build from the root of the main branch. Chrome repeated the checks at all four widths on the public homepage, résumé, and simulator, including the homepage/résumé round trip, mobile navigation, and simulator calculation and input tests. The homepage, stylesheet, navigation script, and masthead image returned HTTP 200. The scratch path returned HTTP 200 with a zero-byte body.

| Page | HTTPS address | Result |
|---|---|---|
| Homepage | [Home](https://tanner-hwy40.github.io/is201-final-project/) | Verified |
| Résumé | [Résumé](https://tanner-hwy40.github.io/is201-final-project/resume.html) | Verified |
| Scratch | [Scratch](https://tanner-hwy40.github.io/is201-final-project/scratch.html) | Blank; awaiting student work |
| Simulator | [Simulator](https://tanner-hwy40.github.io/is201-final-project/app.html) | Verified |

## Pending checks

- Complete the student-authored scratch page and test the linked stylesheet, three styled containers, list nesting, image credit, fragment links and cross-page links.
- Verify the YouTube and Tableau components together in the finished scratch page, including a workbook selection and responsive fit.
- Add and retest the student-selected simulator improvement.
- Publish the scratch and simulator updates, then open all four HTTPS pages from the repository subpath. Repeat anchor, navigation, responsive layout, image, playback, interactive workbook, and representative app smoke tests.
- Record the final scratch-page result and any remaining browser differences.
