# Codebase review — 2026-12-06

## Scope and method

Static review of the checked-out portfolio app, its source, package manifests, documentation, and GitHub Pages workflow. Findings below reflect the repository state inspected on 2026-12-06. Follow-up implementation and validation are recorded at the end of this report.

## Project profile

This is a React and TypeScript personal portfolio delivered as a Vite single-page app to GitHub Pages. The page is split into section components, and includes local portrait/architecture images and a downloadable resume PDF. `package.json` declares React/React DOM 19.2.8, Vite 6.4.6, Tailwind CSS 4.3.3, and the React Vite plugin 4.7.0. Dependency versions are exact and a package lock is present. The Pages workflow installs with `npm ci`, builds `dist`, and deploys it.

## Findings

### High — Project image controls and dialogs are not keyboard or assistive-technology accessible

**Evidence:** `src/app/components/projects-section.tsx:175-179` makes the architecture image area clickable with a `div` but no button semantics, focusability, or keyboard handler. The project-spec overlay at lines 223-225 and fullscreen overlay at 279-285 are also generic `div` elements without dialog roles, accessible names, focus management, or focus return. Escape only clears the fullscreen image at lines 151-156, so it does not close the specification dialog.

**Impact:** Keyboard users cannot reliably open image zoom from the card; screen readers do not learn that overlays are dialogs, and keyboard focus can move behind them. The spec modal has no Escape close behavior. This makes a prominent interaction difficult or impossible for some users and can strand focus.

**Actions:** Replace click-only image containers with real buttons; implement dialogs with `role="dialog"`, `aria-modal`, and a labelled heading (or a well-supported dialog primitive); move focus into the open dialog, trap it while open, restore it on close, and handle Escape for both modal states. Add `aria-expanded`/`aria-controls` to the mobile menu toggle and useful active/current state for navigation. Validate with keyboard-only and screen-reader checks.

### Medium — The declared deployment base is fixed to the GitHub repository path

**Evidence:** `vite.config.ts:6-7` sets `base: "/portfolio/"`; `index.html:34` hardcodes the GitHub Pages URL in `og:url`.

**Impact:** Assets and canonical/social metadata assume the project is hosted at `shanukumarm.github.io/portfolio/`. A root-domain/custom-domain deployment or preview at another path can serve broken asset URLs or stale metadata. Conversely, changing the base without respecting the current Pages location can break the existing deployment.

**Actions:** Confirm the intended hosting targets. If GitHub Pages is the sole target, document the path requirement and check generated links in the deployed site. If multiple targets are needed, drive the Vite base and canonical URL from deployment configuration, and add a preview/deploy check for both the Pages path and any root path.

### Medium — TypeScript source has no checked-in type-check configuration or script

**Evidence:** Components use `.tsx` and TypeScript (`src/main.tsx`, `src/app/**`), but `package.json` has only `build` and `dev` scripts and does not declare `typescript`. No `tsconfig*.json` is present in the repository. The Vite build transforms TSX but is not a substitute for TypeScript type checking.

**Impact:** Type errors can land without a compiler check, and the repository's stated TypeScript stack is not reproducible as a checked-in type-check workflow. Runtime assumptions such as browser APIs are not validated by a static type configuration.

**Actions:** Add a compatible TypeScript dev dependency, a strict browser-oriented `tsconfig`, and a `typecheck` script. Add `npm run typecheck` to CI. Introduce strictness in stages if existing source needs cleanup, rather than silently excluding application code.

### Medium — Production asset payload is image-heavy and all project diagrams load eagerly

**Evidence:** `src/assets/images` totals about 3.3 MB in the checked-out tree; the four project diagrams are about 581–825 KB each, and the profile image is about 484 KB. `src/app/components/projects-section.tsx:18-21` imports all four diagrams, and its card images at lines 175-180 do not opt into lazy loading or responsive variants.

**Impact:** The browser downloads all diagram assets even when a visitor never scrolls to Projects. The largest images are also displayed as card thumbnails, increasing initial transfer and decode work on slower mobile connections.

**Actions:** Generate appropriately sized WebP/AVIF variants and thumbnails, preserve a full-resolution image only for the lightbox, and use `loading="lazy"`, `decoding="async"`, explicit dimensions/aspect ratios, and responsive `srcSet`/`sizes`. Consider lazy-loading the project section or its image modules. Track the compressed production payload as a CI budget.

### Medium — Clipboard action ignores failure and does not expose a status message

**Evidence:** `src/app/components/contact-section.tsx:10-14` calls `navigator.clipboard.writeText()` without awaiting or handling rejection, immediately marks the action successful, then resets state with a timer. The button at lines 74-80 has a title but no explicit accessible name or status region.

**Impact:** Clipboard access can fail in unsupported contexts or when permission is denied, while the UI still signals success. Screen-reader users may not be told whether copying worked.

**Actions:** Await the clipboard promise, report success only on fulfillment, handle failure with a visible fallback (for example, select/copy text or show the email), give the button an explicit accessible label, and announce the outcome with a polite live region. Clear the timeout on unmount or replace it with a state mechanism that avoids a stale timer.

### Low — README setup instructions and architecture description have drifted from the manifest

**Evidence:** `README.md` says React 18 in its tech-stack section while `package.json` declares React 19.2.8. It documents `npm run preview`, but `package.json` does not define a `preview` script. README also describes an `npm run preview` command that currently cannot run through npm scripts.

**Impact:** A new contributor may follow the documented setup and encounter a missing command or misunderstand the runtime baseline.

**Actions:** Update the React version description and either add Vite's standard `preview` script or remove/replace the command. Document the Node version used by CI and the Pages base path. Keep setup commands aligned with package scripts.

### Low — Shared image fallback discards caller-provided `onError`

**Evidence:** `src/app/components/figma/ImageWithFallback.tsx:13-14` captures all remaining image props, then line 40 assigns `onError={handleError}` after spreading them at line 39.

**Impact:** Any caller-supplied image error handler is silently replaced. This component currently handles its own fallback, but the general `ImgHTMLAttributes` interface implies callers can pass normal image handlers.

**Actions:** Destructure `onError`, invoke it from the internal handler after setting fallback state, and type the event correctly. Consider using a semantic fallback alternative that does not place the generic alt text “Error loading image” inside an image whose parent already supplies descriptive alternative text.

### Low — Personal contact details are duplicated in page metadata

**Evidence:** `index.html:20-23` publishes contact name, email, and phone as metadata, in addition to contact details in `src/app/components/contact-section.tsx`.

**Impact:** Metadata is public and easily harvested by scrapers. The visible email address may be an intentional contact method, but exposing a phone number in metadata increases discoverability beyond the displayed contact channels.

**Actions:** Confirm that the phone number is intentionally public and remove its metadata entry if not needed. Keep only metadata needed by the page and search/social previews.

### Low — GitHub Actions dependencies are referenced by moving major tags

**Evidence:** `.github/workflows/deploy.yml` uses `actions/checkout@v4`, `actions/setup-node@v4`, `actions/upload-pages-artifact@v3`, and `actions/deploy-pages@v4`.

**Impact:** Major-version tags can move to new action revisions. This is a supply-chain reproducibility consideration for the only checked-in CI/CD workflow.

**Actions:** Pin each action to a reviewed full commit SHA, include the upstream version in a comment, and automate SHA updates with Dependabot or Renovate. Retain the current least-privilege Pages permissions and concurrency cancellation behavior.

## Gaps and optimization opportunities

- No checked-in unit, component, accessibility, or end-to-end test setup was found. Prioritize a few tests for navigation, mobile menu, project modal/lightbox, and clipboard failure/success.
- No lint or formatting script/configuration was found. Add a small, maintained lint setup and run it in CI once TypeScript checking is available.
- `src/app/components/header.tsx:10-14` and `src/app/App.tsx:17-23` each register a scroll listener. If profiling shows unnecessary renders on scroll, share a throttled `requestAnimationFrame`-based scroll state or use an intersection observer for the back-to-top threshold.
- The project list and specs are embedded in the large `ProjectsSection` component (`src/app/components/projects-section.tsx:23-146`). Moving content to typed data and extracting accessible modal/lightbox components would make future portfolio updates easier to review.
- The workflow has deploy-on-push but no pull-request quality gate. Add CI for clean `npm ci`, type checking, linting, and build on pull requests; keep actual Pages deployment on the protected default branch.
- The profile and project images have no width/height attributes in component markup. Explicit intrinsic dimensions reduce layout shifts and help browser scheduling.

## Prioritized action plan

### Quick improvements

1. Correct README's React version and preview command; document the existing Node and hosting-path assumptions.
2. Add labels and success/failure feedback to the clipboard action; make both dialogs close consistently with Escape.
3. Replace image click `div`s with focusable buttons and add modal roles/names and focus handling.
4. Confirm the public phone-number metadata is intentional.

### Near-term hardening

1. Add TypeScript, a strict `tsconfig`, type-check and lint scripts, and pull-request CI checks.
2. Add accessible interaction tests for navigation, dialogs, and contact copying.
3. Optimize diagram thumbnails and defer non-visible images; define an asset budget.
4. Pin GitHub Actions to commit SHAs and automate safe updates.
5. Make base URL and social metadata configurable for the supported deployment targets.

### Larger upgrade

1. Extract accessible reusable dialog/lightbox primitives and typed project content data.
2. Establish browser-level visual, accessibility, and responsive regression coverage.
3. Track bundle/image performance metrics and test real deployment previews for GitHub Pages and any custom domain.
4. Review whether a static-site/SSR approach would materially improve metadata rendering and SEO; keep the current SPA if analytics show no need to add server complexity.

## Validation notes

## Implementation update — 2026-12-06

- Changed project image launchers to keyboard-operable buttons and replaced both custom overlays with native modal dialogs. The dialogs have labels, close on Escape, and use browser dialog focus behavior; the image dialog also exposes a descriptive label.
- Improved the mobile menu toggle with state/controls labels and Escape handling.
- Updated the contact copy control to wait for clipboard success, expose a live status, and report failures. Its timer is cleaned up on unmount.
- Corrected the README's React and Node versions, added the documented `preview` npm script, and documented the `/portfolio/` Pages base path.
- `npm run build` passed after the UI changes (Vite 6.4.6; production bundle generated). This verifies compilation and bundling only; no browser, screen-reader, or deployed Pages validation was performed.
- The workflow is configured to deploy on pushes to `main`. Current remote deployment/activity could not be checked because GitHub CLI authentication was invalid and the GitHub API hostname was unreachable from this environment.
- Remaining review items include the missing TypeScript type-check configuration, image payload optimization, pull-request quality checks, workflow action SHA pinning, and confirming whether the phone number in metadata should be public.
- Pre-existing edits to `package.json`/`package-lock.json` and the deletion of `resume.tex` were preserved. The `preview` script and README corrections were made as part of this follow-up.

## Implementation update — 2026-12-21

- Added a strict browser TypeScript configuration and `npm run typecheck` using TypeScript 7.1.2. Corrected two type-check issues in the existing source: a type-only React import and an explicit `.tsx` import suffix.
- Added pull-request and `main` CI for dependency installation, type checking, and production build. Updated the Pages workflow to Node.js 26 and pinned Checkout, Setup Node, Pages Artifact, and Deploy Pages to reviewed full commit SHAs.
- Replaced the eager original JPEGs in the project cards with 480×480 WebP thumbnails and the profile photo with a 768×768 WebP. The original JPEG diagrams remain as full-resolution sources for the lightbox. The five optimized assets total 172 KB; the five original images total 3.3 MB. Project thumbnails load lazily and decode asynchronously. Corrected four source-image extensions from `.png` to `.jpg` to match their JPEG bytes.
- Preserved caller `onError` handlers in `ImageWithFallback` and made its fallback alternative text meaningful. Removed duplicate email and phone metadata while leaving visible contact content unchanged.
- Kept the mobile navigation target mounted and hidden while closed, changed the hero scroll indicator to a keyboard-operable button, and kept dialog button contents within the HTML button content model.
- `npm audit` found a moderate `semver` advisory; `npm audit fix` updated the compatible lockfile dependency and the follow-up audit found zero vulnerabilities.
- `npm run typecheck` and `npm run build` passed after these changes. No browser, screen-reader, or deployed Pages validation was performed; the new CI workflow has not run on GitHub yet.

### Remaining work

- The Pages app still assumes the `/portfolio/` base path documented above. A second hosting target would need a separate base and metadata configuration.
- No accessibility, unit, or end-to-end test suite was added. Validate dialog focus behavior, mobile navigation, and clipboard failure/success in browsers and with assistive technology.
- The optimized thumbnail is a single 480-pixel variant. Add responsive image variants and a compressed asset budget if measurement warrants the extra build pipeline.
