# Tanner Wagstaff | IS 201 final website project

The professional homepage and HTML résumé use the existing Start Bootstrap Grayscale 7.0.6 theme with an additional stylesheet. The simulator is a standalone HTML page with vanilla CSS and JavaScript. The scratch HTML and CSS started as empty files for Tanner to author.

## Preview locally

Run `python3 -m http.server 8000 --bind 127.0.0.1` from this directory and open `http://127.0.0.1:8000/`. Open `resume.html`, `scratch.html`, and `app.html` under the same address. An internet connection is needed for Bootstrap’s hosted bundle and the scratch media embeds.

## Write the scratch page

1. Start in the empty [scratch.html](scratch.html). Add a doctype and the `html`, `head`, and `body` elements. In the head, set the page title, add the mobile viewport meta tag, and use a stylesheet link whose `href` is `css/scratch.css`.
2. Give the page your title and write a paragraph about why you ski and a paragraph connecting resort operations or tourism to business. Use at least three `div` wrappers with classes you choose. For example, wrap the introduction, gear, and media blocks separately. A class lets CSS apply the same rule to multiple elements.
3. Make an equipment list with an `ol`. Write a category inside each `li`; before closing that `li`, put a nested `ul` with the corresponding gear as its own list items. Test that the bullets appear inside their numbered categories.
4. Put an `id="top"` on an element near the beginning. A link with `href="#top"` points to that element. Add regular links to `index.html`, `resume.html`, and `app.html`. All three paths are relative to the current page.
5. Use `assets/img/ski-thyon.jpg` with descriptive alternative text such as “A skier on a slope above the clouds at Thyon-Les Collons.” Credit the photographer and link the license. [Skier dans les nuages by Wysa](https://commons.wikimedia.org/wiki/File:Skier_dans_les_nuages.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This is a resized copy.
6. For the video, write an `iframe` with a descriptive `title`, `allowfullscreen`, and the embed source `https://www.youtube.com/embed/n-UBie4Ioqo`. Use the responsive container you style in the next step. [REI’s How to Ski](https://www.youtube.com/watch?v=n-UBie4Ioqo).
7. Add a Tableau `script` with `type="module"` and source `https://public.tableau.com/javascripts/api/tableau.embedding.3.latest.min.js`. Add a `tableau-viz` element with source `https://public.tableau.com/views/TopSkiResorts/BestWeek` and `toolbar="bottom"`. The module registers the element, which loads an interactive view within your page. Add a credit under the visualization and check how its controls fit at phone width. [Top Ski Resorts by Greg Emmerich](https://public.tableau.com/app/profile/greg.emmerich/viz/TopSkiResorts/BestWeek), [Tableau embedding guide](https://help.tableau.com/current/api/embedding_api/en-us/docs/embedding_api_basic.html).
8. In the empty [css/scratch.css](css/scratch.css), start with four rules. Style `body` with a background, text color and font family, then write a separate selector for each of your three wrapper classes. Set a readable max-width, use auto inline margins to center content, and add padding. Use `max-width: 100%` and `height: auto` for the image. Give the video `width: 100%` and `aspect-ratio: 16 / 9`. Give Tableau a width that fits its wrapper and test enough height for the controls. Reduce padding or stack columns with a media query where needed.
9. Refresh, click the anchor and links, play the video, and try an actual Tableau selection. Share the two files for review so any fixes preserve the code you wrote.

## Simulator

The simulator amortizes a fixed-rate monthly loan, deducts scheduled debt payments and recurring operating costs, and projects cash flow over five years. The base scenario and two alternatives are editable. The comparison shows Year 1 cash flow and cash-on-cash return, plus total modeled cash flow over five years. Loan balances stop generating payments after the entered term. Taxes and resale are outside the model. Negative starting profits use the stated convention shown beside the growth input.

### Creative decisions

Tanner’s brief selected the small-business acquisition topic, the finance inputs and metrics, and the five-year scenario comparison. A student-selected enhancement, its rationale, and feedback on the first implementation are pending. Potential refinements include comparing deals, seller financing, multiple funding sources, valuation sensitivity, break-even pricing, a debt payoff chart, risk indicators, target returns, maximum purchase price, and a shareable summary.

## Deployment and submission

The progress build is live on GitHub Pages. The [homepage](https://tanner-hwy40.github.io/is201-final-project/), [résumé](https://tanner-hwy40.github.io/is201-final-project/resume.html), and [simulator](https://tanner-hwy40.github.io/is201-final-project/app.html) were tested over HTTPS. The [scratch path](https://tanner-hwy40.github.io/is201-final-project/scratch.html) currently serves the empty starter. [GitHub repository](https://github.com/Tanner-HWY40/is201-final-project).

- Finish and review the scratch page, local media tests, and student-selected app enhancement.
- Push updates to the main branch. GitHub Pages serves the committed HTML and assets from the branch root as a static site. Verify updates under the actual repository path.
- Run the hosted checks in [QA_REPORT.md](QA_REPORT.md). Record the four verified HTTPS URLs and copy the scratch URL from the deployed site.
- Tanner independently reviews the public site on another device, verifies the video and Tableau interactions, completes the self-assessment, and submits the assignment.

Grayscale theme and its bundled assets come from the provided starter. [Start Bootstrap Grayscale](https://startbootstrap.com/theme/grayscale/).
