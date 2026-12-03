# Awesome Web Accessibility: The 2027 Guide to a11y, WCAG 2.2, Checklists and Testing Tools

> A curated, practical list of web accessibility (a11y) guides, WCAG checklists, testing tools, screen readers, laws and learning paths, for designers, developers, QA and product teams.

**Last reviewed: December 2026**

Web accessibility means people with disabilities can perceive, understand, navigate and interact with your website or app. This guide collects the best free web accessibility resources: the WCAG 2.2 standard explained, a working accessibility checklist, automated and manual testing tools, screen reader testing guides, accessible component patterns, and what the law currently requires in the US, EU and UK. Every link was checked in December 2026. Paid items are marked **(paid)**.

---

## Table of contents

- [Why it matters (the numbers)](#why-it-matters-the-numbers)
- [Start here: a 4-week learning path](#start-here-a-4-week-learning-path)
- [Standards and specifications](#standards-and-specifications)
- [WCAG 2.2 in plain words](#wcag-22-in-plain-words)
- [The practical checklist](#the-practical-checklist)
- [Guides and tutorials](#guides-and-tutorials)
- [Accessible components and patterns](#accessible-components-and-patterns)
- [Automated testing tools](#automated-testing-tools)
- [Testing in CI and code](#testing-in-ci-and-code)
- [Manual testing and screen readers](#manual-testing-and-screen-readers)
- [Design and color tools](#design-and-color-tools)
- [Mobile app accessibility](#mobile-app-accessibility)
- [Content, documents and media](#content-documents-and-media)
- [Laws and regulations (2026 status)](#laws-and-regulations-2026-status)
- [Why accessibility overlays are not a fix](#why-accessibility-overlays-are-not-a-fix)
- [Courses and certifications](#courses-and-certifications)
- [Books](#books)
- [Blogs and people to follow](#blogs-and-people-to-follow)
- [Code patterns: right and wrong](#code-patterns-right-and-wrong)
- [Exercises and projects](#exercises-and-projects)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Why it matters (the numbers)

- The [WebAIM Million 2026 report](https://webaim.org/projects/million/) found detectable WCAG 2 failures on **95.9%** of the top one million home pages, with an average of **56.1** errors per page. That is automated detection only, so the real figure is worse.
- The six most common failures were the same simple problems as in previous years: low contrast text (83.9% of pages), missing image alt text (53.1%), missing form labels (51%), empty links (46.3%), empty buttons (30.6%) and missing document language (13.5%). Fixing just these would transform the web.
- In WebAIM's [Screen Reader User Survey #11](https://webaim.org/projects/screenreadersurvey11/) (July-August 2026), **67.8%** of respondents said they first navigate a long page by its headings. Real heading structure is not optional.
- The WHO estimates about [1.3 billion people](https://www.who.int/news-room/fact-sheets/detail/disability-and-health) experience significant disability, roughly 1 in 6 people worldwide.
- Accessibility is now enforced law in more places than ever: see [Laws and regulations](#laws-and-regulations-2026-status).

Accessibility also helps everyone else: captions in noisy places, keyboard power users, people with a broken arm, older users, slow connections, bright sunlight, and search engines and AI agents that read your HTML.

---

## Start here: a 4-week learning path

| Week | Focus | Do this | Resource |
|---|---|---|---|
| 1 | Why and what | Read the WAI introduction and the "how people with disabilities use the web" stories | [W3C WAI: Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/), [How People with Disabilities Use the Web](https://www.w3.org/WAI/people-use-web/) |
| 1 | Quick wins | Run the WAI Easy Checks on a site you know | [Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/) |
| 2 | Semantic HTML | Work through the free web.dev course | [web.dev: Learn Accessibility](https://web.dev/learn/accessibility) |
| 2 | Keyboard | Unplug your mouse for an hour and use your own site | - |
| 3 | WCAG | Read the quick reference, filtered to Level A and AA | [How to Meet WCAG 2.2](https://www.w3.org/WAI/WCAG22/quickref/) |
| 3 | Screen readers | Learn 10 commands for NVDA or VoiceOver and test one page | [Deque screen reader shortcuts](https://dequeuniversity.com/screenreaders/) |
| 4 | ARIA, carefully | Read "No ARIA is better than bad ARIA", then the APG patterns you use | [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) |
| 4 | Testing workflow | Add axe to your tests and do one full manual audit | [axe-core](https://github.com/dequelabs/axe-core) |

After 4 weeks you will catch the majority of common issues. Mastery (complex widgets, audits, legal conformance reports) takes months of practice.

---

## Standards and specifications

| Standard | What it is | Status (Dec 2026) |
|---|---|---|
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Web Content Accessibility Guidelines, the global baseline | W3C Recommendation (October 2023). The version to target today. |
| [WCAG 2.1](https://www.w3.org/TR/WCAG21/) | Previous version | Still the level named in many laws (e.g. ADA Title II rule, current EN 301 549 citation) |
| [WCAG 3](https://www.w3.org/WAI/WCAG3/) | Next-generation guidelines with a new structure and scoring | Working Draft only. W3C says it will not be complete for a few years and does not replace WCAG 2. Do not claim WCAG 3 conformance. |
| [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/) | Roles, states and properties for custom widgets | W3C Recommendation |
| [ARIA in HTML](https://www.w3.org/TR/html-aria/) | Which ARIA you may use on which HTML elements | W3C Recommendation |
| [Accessible Name and Description Computation](https://www.w3.org/TR/accname-1.2/) | How browsers calculate an element's accessible name | Spec used by browsers and testing tools |
| [ATAG 2.0](https://www.w3.org/TR/ATAG20/) | Guidelines for authoring tools (CMSs, editors) | W3C Recommendation |
| [ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/) | Shared test rules so tools agree on results | Ongoing |
| [EN 301 549](https://www.etsi.org/standards) (ETSI) | European ICT accessibility standard (web, software, documents, hardware) | v4.1.1 (published September 2026) moves the web baseline to WCAG 2.2; check the EU Official Journal for when it becomes the cited version |

**Best pick:** build and test to **WCAG 2.2 Level AA**. It includes everything in 2.1 AA (except the obsolete 4.1.1 Parsing), so meeting 2.2 AA also covers laws that name 2.1 AA.

See [What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) for the nine new success criteria.

---

## WCAG 2.2 in plain words

WCAG is organised by four principles, **POUR**:

| Principle | Means | Examples |
|---|---|---|
| **Perceivable** | People can sense the content | Alt text, captions, contrast, content that reflows at 400% zoom |
| **Operable** | People can use the controls | Keyboard access, no keyboard traps, enough time, no flashing, visible focus, adequate target size |
| **Understandable** | People can understand content and behaviour | Page language, predictable navigation, clear labels and error messages |
| **Robust** | Works with assistive technology | Proper names, roles and values; status messages announced |

Levels: **A** (minimum), **AA** (the usual legal target), **AAA** (enhanced, not expected site-wide).

### What changed in WCAG 2.2 (A and AA)

| Criterion | Level | In one line |
|---|---|---|
| 2.4.11 Focus Not Obscured (Minimum) | AA | Sticky headers, cookie banners and chat widgets must not completely hide the focused element |
| 2.5.7 Dragging Movements | AA | Anything done by dragging also works with a single click/tap (e.g. sortable lists get move buttons) |
| 2.5.8 Target Size (Minimum) | AA | Targets at least 24x24 CSS px, or enough spacing around them (with exceptions) |
| 3.2.6 Consistent Help | A | Help links or contact options appear in the same place across pages |
| 3.3.7 Redundant Entry | A | Do not make people re-type information they already gave in the same process |
| 3.3.8 Accessible Authentication (Minimum) | AA | No cognitive tests (like remembering or transcribing a code) to log in, unless there is an alternative; allow paste and password managers |
| 2.4.12 Focus Not Obscured (Enhanced) | AAA | Focused element not hidden at all |
| 2.4.13 Focus Appearance | AAA | Strong, measurable focus indicator |
| 3.3.9 Accessible Authentication (Enhanced) | AAA | No object or personal-content recognition tests either |

4.1.1 Parsing was removed in WCAG 2.2 because modern browsers and assistive technology handle it.

---

## The practical checklist

A short list you can actually use on every release. It is not a substitute for full WCAG testing, but it catches most real-world failures.

### Structure

- [ ] `<html lang="...">` set correctly; language changes marked with `lang` on the element
- [ ] One clear `<h1>`; headings form a logical outline, no skipped levels for styling
- [ ] Landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`; only one `<main>`
- [ ] Unique, descriptive `<title>` per page
- [ ] Skip link to main content on sites with repeated navigation

### Keyboard and focus

- [ ] Every interactive element reachable and usable with Tab, Shift+Tab, Enter, Space, arrows, Escape
- [ ] Visible focus indicator on everything (never `outline: none` without a replacement)
- [ ] Focus order matches visual order
- [ ] Modals trap focus while open and return focus to the trigger when closed
- [ ] Focused elements not hidden behind sticky headers or banners (WCAG 2.2)
- [ ] No keyboard traps

### Images and media

- [ ] Informative images have meaningful `alt`; decorative images have `alt=""`
- [ ] Icon-only buttons have an accessible name
- [ ] Videos have captions; audio has transcripts; pre-recorded video has audio description where needed
- [ ] No auto-playing audio; motion can be paused; respects `prefers-reduced-motion`

### Forms

- [ ] Every input has a visible `<label>` programmatically associated
- [ ] Required fields and formats explained before input, not only after an error
- [ ] Errors identified in text, linked to the field, and announced
- [ ] `autocomplete` attributes on personal data fields
- [ ] Paste allowed in all fields, including passwords and one-time codes

### Color and visual

- [ ] Text contrast at least 4.5:1 (3:1 for large text)
- [ ] UI components and meaningful graphics at least 3:1 against adjacent colors
- [ ] Color is never the only way information is conveyed
- [ ] Content reflows at 320 CSS px wide (400% zoom) without horizontal scrolling
- [ ] Text spacing can be increased without loss of content

### Interaction

- [ ] Targets at least 24x24 CSS px or well spaced
- [ ] Dragging has a click alternative
- [ ] Time limits can be extended or turned off
- [ ] Status messages ("Saved", "3 results") announced via live regions
- [ ] Custom widgets follow the ARIA APG keyboard patterns

### Testing

- [ ] Automated scan passes (axe, WAVE or Lighthouse)
- [ ] Keyboard-only walkthrough of key journeys
- [ ] Screen reader walkthrough of key journeys (at least one desktop and one mobile reader)
- [ ] 200% and 400% zoom check
- [ ] Windows High Contrast / forced colors check

More complete checklists:

- [The A11Y Project Checklist](https://www.a11yproject.com/checklist/) - WCAG-mapped and readable
- [WebAIM's WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist) - concise WCAG checklist
- [GOV.UK: Making your service accessible](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction) - process-level guidance
- [W3C WCAG-EM](https://www.w3.org/WAI/test-evaluate/conformance/wcag-em/) - the formal methodology for evaluating a whole site

---

## Guides and tutorials

| Resource | Best for | Cost |
|---|---|---|
| [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) | Developers: HTML, ARIA and CSS reference | Free |
| [web.dev: Learn Accessibility](https://web.dev/learn/accessibility) | Structured beginner-to-intermediate course | Free |
| [W3C WAI Tutorials](https://www.w3.org/WAI/tutorials/) | Images, tables, forms, menus, carousels, page structure | Free |
| [W3C WAI: Designing for Web Accessibility](https://www.w3.org/WAI/tips/designing/) | Designers | Free |
| [W3C WAI: Writing for Web Accessibility](https://www.w3.org/WAI/tips/writing/) | Content writers | Free |
| [W3C WAI: Developing for Web Accessibility](https://www.w3.org/WAI/tips/developing/) | Developers | Free |
| [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) | Intent, examples and failures for every criterion | Free |
| [WebAIM articles](https://webaim.org/articles/) | Deep, readable explainers on every topic | Free |
| [The A11Y Project](https://www.a11yproject.com/) | Community-written posts and resources | Free |
| [Microsoft Inclusive Design](https://inclusive.microsoft.design/) | Inclusive design methods and toolkit | Free |
| [GOV.UK accessibility blog](https://accessibility.blog.gov.uk/) | Real-world public-sector lessons | Free |
| [Practical Accessibility](https://practical-accessibility.today/) by Sara Soueidan | In-depth video course for designers and developers | **Paid** |
| [Deque University](https://dequeuniversity.com/) | Large curriculum, often used to prepare for certification | **Paid** |

**Best pick:** web.dev Learn Accessibility for a structured start, then MDN and the WAI tutorials as references.

---

## Accessible components and patterns

| Resource | What you get |
|---|---|
| [ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/patterns/) | Official keyboard and ARIA patterns for tabs, menus, dialogs, comboboxes, trees, grids. Treat examples as patterns, not production code. |
| [Using ARIA](https://www.w3.org/TR/using-aria/) | The five rules of ARIA, starting with "use native HTML first" |
| [Inclusive Components](https://inclusive-components.design/) by Heydon Pickering | Thoughtful write-ups of toggles, menus, tabs, cards, notifications |
| [GOV.UK Design System](https://design-system.service.gov.uk/) | Heavily user-tested accessible components and patterns |
| [U.S. Web Design System](https://designsystem.digital.gov/components/overview/) | Accessible components for US government sites |
| [a11ysupport.io](https://a11ysupport.io/) | Which screen readers actually support which HTML and ARIA features |
| [HTMHell](https://www.htmhell.dev/) | Real bad-markup examples, explained (and an advent calendar of good practice) |
| [Radix Primitives](https://www.radix-ui.com/primitives) | Unstyled accessible React components |
| [React Aria](https://react-spectrum.adobe.com/react-aria/) | Adobe's accessible hooks and components for React |
| [Headless UI](https://headlessui.com/) | Unstyled accessible components for React and Vue |
| [Reach out to native HTML: `<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) | Native modal dialog with built-in focus handling |

**Rule of thumb:** native HTML (`<button>`, `<a href>`, `<label>`, `<select>`, `<details>`, `<dialog>`) beats a custom widget almost every time. When you must build custom, follow the APG keyboard model and test with real screen readers.

---

## Automated testing tools

Automated tools typically find only a portion of WCAG issues; Deque, the maker of axe, reports its rules catch a majority of issues *by volume* on real audits, but many criteria (meaningful alt text, logical focus order, clear error messages) need a human. Use automation as a floor, not a finish line.

### Browser extensions and online checkers

| Tool | Type | Cost | Notes |
|---|---|---|---|
| [axe DevTools](https://www.deque.com/axe/devtools/) | Browser extension | Free core; **paid** Pro | Built on axe-core, low false positives |
| [WAVE](https://wave.webaim.org/) | Extension and online | Free | Visual overlay of issues on the page; great for learning |
| [Accessibility Insights for Web](https://accessibilityinsights.io/) | Extension | Free (Microsoft) | FastPass plus a guided full assessment |
| [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) | Built into Chrome DevTools | Free | Accessibility score uses a subset of axe rules |
| [IBM Equal Access Accessibility Checker](https://github.com/IBMa/equal-access) | Extension and engine | Free, open source | Different rule set; good second opinion |
| [ARC Toolkit](https://www.tpgi.com/arc-platform/arc-toolkit/) | Chrome extension | Free (TPGi) | Strong on ARIA and structure |
| [Chrome DevTools accessibility pane](https://developer.chrome.com/docs/devtools/accessibility/reference) | Built in | Free | Inspect the accessibility tree and computed names |
| [Firefox Accessibility Inspector](https://firefox-source-docs.mozilla.org/devtools-user/accessibility_inspector/) | Built in | Free | Accessibility tree, simulators, tab order overlay |
| [Polypane](https://polypane.app/) | Developer browser | **Paid** | Many viewports at once plus accessibility overlays |

### Site-wide scanners

| Tool | Cost | Notes |
|---|---|---|
| [Pa11y](https://pa11y.org/) | Free, open source | CLI and dashboard; runs HTML_CodeSniffer or axe |
| [Unlighthouse](https://unlighthouse.dev/) | Free, open source | Runs Lighthouse across an entire site |
| [Siteimprove](https://www.siteimprove.com/) | **Paid** | Enterprise monitoring |
| [Level Access](https://www.levelaccess.com/) | **Paid** | Enterprise platform and audits |

**Best pick:** axe DevTools for daily development, WAVE for teaching and quick visual reviews, Accessibility Insights for its guided manual assessment.

---

## Testing in CI and code

| Tool | Stack | Link |
|---|---|---|
| axe-core | Any JS environment | [dequelabs/axe-core](https://github.com/dequelabs/axe-core) |
| @axe-core/playwright | Playwright | [Playwright accessibility testing docs](https://playwright.dev/docs/accessibility-testing) |
| cypress-axe | Cypress | [component-driven/cypress-axe](https://github.com/component-driven/cypress-axe) |
| jest-axe | Jest / unit tests | [nickcolley/jest-axe](https://github.com/nickcolley/jest-axe) |
| Storybook accessibility addon | Component libraries | [Storybook accessibility tests](https://storybook.js.org/docs/writing-tests/accessibility-testing) |
| eslint-plugin-jsx-a11y | React / JSX linting | [jsx-eslint/eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) |
| Testing Library `getByRole` | Unit tests that query like assistive tech | [Testing Library: ByRole](https://testing-library.com/docs/queries/byrole) |
| Pa11y CI | CI pipelines | [pa11y/pa11y-ci](https://github.com/pa11y/pa11y-ci) |

Example Playwright test (JavaScript):

```js
// tests/a11y.spec.js
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('home page has no detectable WCAG A/AA violations', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

Tip: query elements in tests by role and accessible name (`getByRole('button', { name: 'Save' })`). If your test cannot find the button that way, neither can a screen reader user.

---

## Manual testing and screen readers

### Screen readers to test with

| Screen reader | Platform | Cost | How to start |
|---|---|---|---|
| [NVDA](https://www.nvaccess.org/) | Windows | Free, open source | Install, then use with Firefox or Chrome |
| [JAWS](https://www.freedomscientific.com/products/software/jaws/) | Windows | **Paid** (40-minute demo mode) | Common in enterprise and government |
| [VoiceOver for Mac](https://support.apple.com/guide/voiceover/welcome/mac) | macOS | Built in | Cmd+F5 to toggle; test with Safari |
| VoiceOver for iPhone/iPad | iOS, iPadOS | Built in | Settings > Accessibility > VoiceOver |
| [TalkBack](https://support.google.com/accessibility/android/answer/6283677) | Android | Built in | Settings > Accessibility > TalkBack |
| Narrator | Windows | Built in | Ctrl+Win+Enter to toggle |
| [Orca](https://help.gnome.org/users/orca/stable/) | Linux (GNOME) | Free, open source | Super+Alt+S to toggle |

JAWS and NVDA remain the most used desktop screen readers in WebAIM's surveys; VoiceOver dominates on mobile. A good minimum test matrix: **NVDA + Chrome or Firefox**, **VoiceOver + Safari (macOS)**, **VoiceOver + Safari (iOS)**, **TalkBack + Chrome (Android)**.

Learn the commands: [Deque's screen reader keyboard shortcuts](https://dequeuniversity.com/screenreaders/) and [WebAIM: Using NVDA to Evaluate Web Accessibility](https://webaim.org/articles/nvda/) and [Using VoiceOver to Evaluate Web Accessibility](https://webaim.org/articles/voiceover/).

### A 20-minute manual test

1. **Keyboard:** Tab through the page. Can you see focus? Is the order logical? Can you open and close every menu and modal? Can you escape?
2. **Zoom:** Browser zoom to 200%, then set the window to 320 px wide. Is anything cut off or overlapping?
3. **Headings and landmarks:** Use a screen reader's headings list (NVDA: Insert+F7; VoiceOver: rotor). Does the outline make sense alone?
4. **Forms:** Submit empty, then with errors. Are errors announced and easy to fix?
5. **Images:** Turn on WAVE or inspect alt text. Is it meaningful or just "image123"?
6. **Motion and media:** Turn on "reduce motion" in your OS. Do animations calm down? Are videos captioned?
7. **Forced colors:** Turn on Windows contrast themes (or emulate `forced-colors` in DevTools). Are focus and icons still visible?

### Helpful manual-testing aids

- [HeadingsMap](https://chromewebstore.google.com/detail/headingsmap/flbjommegcjonpdmenkdiocclhjacmbi) browser extension - shows the heading outline
- [Colour Contrast Analyser](https://www.tpgi.com/color-contrast-checker/) by TPGi - free desktop app with an eyedropper
- [Accessibility Insights tab stops visualiser](https://accessibilityinsights.io/docs/web/getstarted/fastpass/) - draws focus order
- Browser DevTools rendering panel - emulate vision deficiencies, `prefers-reduced-motion`, `forced-colors`

---

## Design and color tools

| Tool | Cost | Use |
|---|---|---|
| [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) | Free | Quick WCAG 2 contrast ratios |
| [Who Can Use](https://www.whocanuse.com/) | Free | Shows which vision types can read a color pair |
| [Accessible Palette](https://accessiblepalette.com/) | Free | Build color scales with consistent contrast |
| [Leonardo](https://leonardocolor.io/) | Free, open source (Adobe) | Generate palettes by target contrast ratio |
| [Stark](https://www.getstark.co/) | Free tier; **paid** | Contrast, vision simulation and focus order in Figma and other tools |
| [Figma: accessibility features](https://help.figma.com/hc/en-us/articles/360040449513-Figma-s-accessibility-features) | Free | Figma's own accessibility notes |
| [Coblis color blindness simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/) | Free | Simulate color vision deficiencies on an image |

Designers: annotate headings, landmarks, focus order, labels and alt text in your files before handoff. Many teams use a community annotation kit in Figma for this. For much more on color and type, see the companion repo [awesome-color-typography](https://github.com/Ralpberry-Labs/awesome-color-typography).

---

## Mobile app accessibility

| Resource | Platform |
|---|---|
| [Apple: Accessibility for developers](https://developer.apple.com/accessibility/) | iOS, iPadOS, macOS, visionOS |
| [Apple HIG: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) | Apple platforms, design |
| [Android: Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility) | Android |
| [Jetpack Compose accessibility](https://developer.android.com/develop/ui/compose/accessibility) | Android Compose |
| [Flutter accessibility](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility) | Flutter |
| [React Native accessibility](https://reactnative.dev/docs/accessibility) | React Native |
| [BBC Mobile Accessibility Guidelines](https://www.bbc.co.uk/accessibility/forproducts/guides/mobile/) | Cross-platform guidance with code examples |
| [Accessibility Scanner](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor) | Android app that suggests fixes |
| [Xcode Accessibility Inspector](https://developer.apple.com/documentation/accessibility/accessibility-inspector) | iOS and macOS |

WCAG applies to mobile apps too; the W3C note [Guidance on Applying WCAG 2.2 to Non-Web ICT](https://www.w3.org/TR/wcag2ict-22/) explains how.

---

## Content, documents and media

- [W3C: Images tutorial and alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) - decide what alt text an image needs
- [W3C: Making Audio and Video Media Accessible](https://www.w3.org/WAI/media/av/) - captions, transcripts, audio description
- [Add WebVTT captions to HTML video](https://kit.chcbz.net/caption-preflight/webvtt-for-html-video.html) - a worked SRT-to-WebVTT example with checks for track configuration, MIME type and cross-origin loading
- [WebAIM: Writing clearly and simply](https://webaim.org/techniques/writing/) - plain-language guidance
- [Plain Language guidelines (US)](https://www.plainlanguage.gov/guidelines/) - federal plain language guidelines
- [WebAIM: PDF accessibility](https://webaim.org/techniques/acrobat/) - PDFs are a major barrier; in WebAIM's 2026 screen reader survey, 85.6% of respondents said PDFs are likely to cause significant problems. Prefer HTML.
- [Microsoft: Make your Word documents accessible](https://support.microsoft.com/en-us/office/make-your-word-documents-accessible-to-people-with-disabilities-d9bf3683-87ac-47ea-b91a-78dcacb3c66d)
- [Link text guidance (WebAIM)](https://webaim.org/techniques/hypertext/link_text) - avoid "click here"

---

## Laws and regulations (2026 status)

This is a plain summary, not legal advice. Laws change; check the official source and, for real compliance decisions, a qualified lawyer.

| Region | Law / rule | Technical standard | Status as of December 2026 |
|---|---|---|---|
| EU | [European Accessibility Act (Directive 2019/882)](https://eur-lex.europa.eu/eli/dir/2019/882/oj) | EN 301 549 (harmonised standard) | Applies since **28 June 2025** to many consumer products and services, including e-commerce, banking, e-books, transport ticketing and communications. Enforcement is by each member state. EN 301 549 v4.1.1 (WCAG 2.2-based) was published in September 2026. |
| EU | [Web Accessibility Directive (2016/2102)](https://eur-lex.europa.eu/eli/dir/2016/2102/oj) | EN 301 549 | Public-sector websites and apps |
| US (state and local government) | [ADA Title II web rule](https://www.ada.gov/resources/2024-03-08-web-rule/) | WCAG 2.1 AA | A Department of Justice interim final rule (April 2026) extended compliance dates to **26 April 2027** (populations 50,000+) and **26 April 2028** (smaller entities and special districts). The standard did not change. |
| US (federal agencies) | [Section 508](https://www.section508.gov/) | WCAG 2.0 AA (via the Revised 508 Standards) | In force |
| US (private businesses) | ADA Title III | No regulation names a standard; courts and DOJ guidance commonly point to WCAG | Frequent lawsuits; see [ADA.gov web guidance](https://www.ada.gov/resources/web-guidance/) |
| UK | Equality Act 2010; Public Sector Bodies Accessibility Regulations 2018 | WCAG 2.2 AA for public sector | See [GOV.UK: Understanding accessibility requirements for public sector bodies](https://www.gov.uk/guidance/accessibility-requirements-for-public-sector-websites-and-apps) |
| Canada (Ontario) | [AODA](https://www.ontario.ca/page/how-make-websites-accessible) | WCAG 2.0 AA | In force for many organisations |
| Global overview | [W3C WAI: Web Accessibility Laws & Policies](https://www.w3.org/WAI/policies/) | Varies | Country-by-country list |

**Accessibility Conformance Reports (ACRs):** if you sell software to governments or large companies, expect to provide a VPAT-based ACR. The template is published by the [Information Technology Industry Council (ITI)](https://www.itic.org/policy/accessibility/vpat).

---

## Why accessibility overlays are not a fix

"Overlay" widgets promise one-line-of-JavaScript compliance. They do not deliver it, and they can make sites harder to use for people who rely on their own assistive technology.

- In April 2025 the US Federal Trade Commission finalized an order requiring accessiBe to pay $1 million (search ftc.gov for "accessiBe") and barring it from claiming its automated product can make any website WCAG-compliant without evidence.
- The [Overlay Fact Sheet](https://overlayfactsheet.com/) is signed by hundreds of accessibility practitioners and disabled users explaining the problems.

Fix the source code instead. It is cheaper over time and actually works.

---

## Courses and certifications

| Course | Provider | Cost | Notes |
|---|---|---|---|
| [Digital Accessibility Foundations](https://www.w3.org/WAI/courses/foundations-course/) | W3C WAI (via edX) | Free to audit; certificate **paid** | Official W3C course; great overview for any role |
| [web.dev: Learn Accessibility](https://web.dev/learn/accessibility) | Google | Free | Developer-focused |
| [Practical Accessibility](https://practical-accessibility.today/) | Sara Soueidan | **Paid** | Deep, hands-on, widely respected |
| [Deque University](https://dequeuniversity.com/) | Deque | **Paid** | Large catalogue and certification prep |
| [W3C WAI course list](https://www.w3.org/WAI/courses/list/) | Many | Mixed | Searchable directory of courses |

### Certifications

The [International Association of Accessibility Professionals (IAAP)](https://www.accessibilityassociation.org/certification) offers the most recognised certifications (**paid** exams):

- **CPACC** - Certified Professional in Accessibility Core Competencies (foundational, non-technical)
- **WAS** - Web Accessibility Specialist (technical)
- **CPWA** - Certified Professional in Web Accessibility (CPACC + WAS)

Certification is useful for consulting and audit roles; for most developers and designers, demonstrated skill in a portfolio matters more.

---

## Books

All paid unless noted.

| Book | Author | Best for |
|---|---|---|
| Inclusive Components | Heydon Pickering | Developers building accessible widgets (the [blog version](https://inclusive-components.design/) is free) |
| Form Design Patterns | Adam Silver | Accessible, usable forms |
| Accessibility for Everyone | Laura Kalbag | Short, friendly introduction |
| A Web for Everyone | Sarah Horton, Whitney Quesenbery | Designers and product teams |
| Mismatch: How Inclusion Shapes Design | Kat Holmes | Inclusive design thinking |
| Practical Web Inclusion and Accessibility | Ashley Firth | Practical guide from a large-company perspective |

Free and online:

- [Inclusive Design Principles](https://inclusivedesignprinciples.info/)
- [Microsoft Inclusive Design toolkit](https://inclusive.microsoft.design/)

---

## Blogs and people to follow

- [Adrian Roselli](https://adrianroselli.com/) - detailed, opinionated testing of patterns and ARIA
- [Sara Soueidan](https://www.sarasoueidan.com/blog/) - accessible front-end deep dives
- [Scott O'Hara](https://www.scottohara.me/) - ARIA and HTML semantics
- [Léonie Watson (tink.uk)](https://tink.uk/) - screen reader user and standards contributor
- [Manuel Matuzović](https://www.matuzo.at/blog/) - HTML and accessibility
- [Eric Bailey](https://ericwbailey.website/) - accessibility and inclusive design essays
- [Hidde de Vries](https://hidde.blog/) - accessibility standards and the web
- [Ben Myers](https://benmyers.dev/blog/) - semantics and the accessibility tree
- [TPGi blog](https://www.tpgi.com/blog/) - industry practice
- [Deque blog](https://www.deque.com/blog/) - tools, law updates, testing
- [WebAIM blog](https://webaim.org/blog/) - research and surveys
- [Smashing Magazine: accessibility](https://www.smashingmagazine.com/category/accessibility/) - long-form tutorials
- [GOV.UK accessibility blog](https://accessibility.blog.gov.uk/) - public-sector practice

---

## Code patterns: right and wrong

### Buttons vs divs

```html
<!-- Wrong: not focusable, no role, no keyboard support -->
<div class="btn" onclick="save()">Save</div>

<!-- Right: focusable, announced as a button, works with Enter and Space -->
<button type="button" onclick="save()">Save</button>
```

### Icon-only buttons

```html
<!-- Wrong: announced as "button" with no name -->
<button><svg>...</svg></button>

<!-- Right -->
<button type="button" aria-label="Close dialog">
  <svg aria-hidden="true" focusable="false">...</svg>
</button>
```

### Labels

```html
<!-- Wrong: placeholder is not a label and disappears while typing -->
<input type="email" placeholder="Email">

<!-- Right -->
<label for="email">Email address</label>
<input id="email" type="email" autocomplete="email">
```

### Error messages

```html
<label for="postcode">Postcode</label>
<p id="postcode-hint">For example, SW1A 1AA</p>
<input id="postcode" aria-describedby="postcode-hint postcode-error" aria-invalid="true">
<p id="postcode-error">Enter a postcode in the correct format</p>
```

### Status messages

```html
<!-- Announced politely without moving focus -->
<div role="status">3 results found</div>
```

### Focus styles

```css
/* Never remove focus without a replacement. Show it for keyboard users. */
:focus-visible {
  outline: 3px solid #1a5fb4;
  outline-offset: 2px;
}
```

### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### Visually hidden text (for screen readers only)

```css
.visually-hidden {
  position: absolute !important;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  border: 0;
}
```

### Native modal dialog

```html
<button type="button" id="open">Delete account</button>
<dialog id="confirm" aria-labelledby="confirm-title">
  <h2 id="confirm-title">Delete your account?</h2>
  <p>This cannot be undone.</p>
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="confirm">Delete</button>
  </form>
</dialog>
<script>
  document.getElementById('open').addEventListener('click', () => {
    document.getElementById('confirm').showModal(); // traps focus, Escape closes
  });
</script>
```

---

## Exercises and projects

1. **Audit your own site.** Run axe and WAVE, then do the 20-minute manual test. Log every issue with the WCAG criterion it fails.
2. **Keyboard-only day.** Do one real task (book something, file an expense) with no mouse. Write up what broke.
3. **Screen reader shopping.** Use NVDA or VoiceOver to buy a test item on three e-commerce sites. Compare the experience.
4. **Fix the top six.** On a demo site, fix contrast, alt text, labels, empty links, empty buttons and page language. Re-run the scan.
5. **Build an accessible tabs component** from the APG pattern. Test it with two screen readers.
6. **Add axe to CI** for a project with Playwright or Cypress, and make the build fail on new violations.
7. **Write an ACR** (using the ITI VPAT template) for a small app you built.
8. **Annotate a Figma design** for headings, landmarks, focus order and alt text, and hand it to a developer.
9. **Contribute** an accessibility fix to an open-source project. Many repos label issues "accessibility" or "a11y".

---

## FAQ

**What is web accessibility?**
Making websites and apps usable by people with disabilities: visual, hearing, motor, cognitive and speech. In practice, it means following WCAG and testing with real assistive technology.

**What does a11y mean?**
A numeronym: "a", then 11 letters, then "y" = accessibility.

**Which WCAG version should I follow in 2026?**
WCAG 2.2 Level AA. It covers WCAG 2.1 AA requirements used in many laws, plus the newer criteria.

**Is WCAG 3 out?**
No. WCAG 3 is still a Working Draft. W3C says it will take a few more years, and WCAG 2 will not be deprecated for years after that.

**Can automated tools make my site compliant?**
No. They catch a useful share of issues, but many WCAG criteria need human judgement. Combine automated scans, manual keyboard and screen reader testing, and ideally testing with disabled users.

**Do accessibility overlays work?**
They do not make sites compliant, and the FTC has acted against misleading overlay claims. Fix the code.

**What is the European Accessibility Act deadline?**
It has applied since 28 June 2025 for covered products and services. Some existing service contracts and products have transition periods, so check the national law in each country you sell to.

**When must US state and local governments comply with the ADA web rule?**
After the April 2026 extension: 26 April 2027 for entities serving 50,000 people or more, and 26 April 2028 for smaller entities and special district governments. The standard is WCAG 2.1 AA.

**What contrast ratio does WCAG require?**
4.5:1 for normal text and 3:1 for large text (at least 18pt, or 14pt bold) at Level AA; 3:1 for UI components and meaningful graphics.

**What is the minimum target size in WCAG 2.2?**
24 by 24 CSS pixels at Level AA, with exceptions (for example, when targets have enough spacing, are inline in text, or are browser-controlled).

**Should I use ARIA?**
Only when native HTML cannot do the job. Incorrect ARIA is a common cause of failures.

**Which screen reader should I test with?**
At least NVDA (free, Windows) and VoiceOver (built into macOS and iOS); add TalkBack for Android. JAWS if your users are in enterprise or government.

**Is accessibility good for SEO?**
Many accessibility practices (semantic HTML, headings, alt text, descriptive links, captions and transcripts) also help search engines understand your content. Do it for users first.

**How do I write good alt text?**
Describe the purpose of the image in context, briefly. Decorative images get `alt=""`. Use the [W3C alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/).

---

## Where to go next

- **Specialise:** accessible design systems, mobile accessibility, cognitive accessibility, document remediation, or auditing.
- **Get certified:** IAAP CPACC, then WAS, if you want an audit or consulting career.
- **Test with real people:** recruit disabled participants for usability testing, and pay them fairly. Organisations like [Fable](https://makeitfable.com/) (**paid**) can help.
- **Follow standards work:** [W3C WAI news](https://www.w3.org/WAI/news/) for WCAG 3 drafts and other updates.
- **Related repos in this collection:**
  - [how-to-master-ui-ux](https://github.com/Ralpberry-Labs/how-to-master-ui-ux) - full UI/UX learning roadmap
  - [awesome-color-typography](https://github.com/Ralpberry-Labs/awesome-color-typography) - color contrast, palettes and type
  - [awesome-figma-resources](https://github.com/Ralpberry-Labs/awesome-figma-resources) - Figma plugins including accessibility tools

---

## Contributing

Pull requests are welcome. Please:

- Add only resources you have checked, with a one-line description in your own words.
- Mark paid resources as **(paid)**.
- Do not add accessibility overlays or tools that claim automatic compliance.
- For legal changes, link the official source (government site, official journal or regulator).

If this helped you, a star helps others find it.

## License

Content is licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
