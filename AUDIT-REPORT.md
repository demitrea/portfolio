# Final Audit Report: AI Portfolio Website

**Site audited:** https://demitrea.github.io/portfolio/
**Source of truth:** `AI Portfolio: Demitrea Kelley` (.docx), version 2
**Audit date:** December 1, 2026
**Commit audited:** `e1b2196` (live page was byte-identical to this commit at audit time)

## Method

| Check | How it was performed |
|---|---|
| Text fidelity | Parsed the paragraph text straight from the .docx XML (no conversion tool that could alter punctuation). Then ran a two-way comparison: every document line against the site's rendered text, and every visible text block on the site against the document. |
| Punctuation | Compared every non-ASCII character (curly quotes, dashes) and straight-apostrophe count between the document and the site. |
| Subheadings and word counts | Counted the eight numbered subheadings and the words in each entry from the document text. |
| Links | Fetched each external URL from the live site without cookies or login. Opened both Claude artifacts to confirm the project each one shows. |
| Public access | Fetched the live page, stylesheet and script with no credentials, and compared the live HTML byte-for-byte with the repository. |
| Layout | Automated browser tests of the live site at 320, 375, 414, 768, 1024 and 1440 px. Checked horizontal overflow, broken in-page anchors, image loading, the mobile menu (open, navigate, close), landing position for each section with motion on and reduced, skip-link focus order, console errors and tap-target sizes. |

## Corrections made

### Correction 1: Browser tab and sharing title

| | |
|---|---|
| **1. Original content** | Document title line: "AI Portfolio: Demitrea Kelley" |
| **2. Discrepancy identified** | The page `<title>` and `og:title` read "Demitrea Kelley \| AI Portfolio". That reorders and repunctuates the document's title. |
| **3. Correction made** | Both changed to "AI Portfolio: Demitrea Kelley". |
| **4. Final verification** | Live page `<title>` confirmed after redeployment. See "Post-correction verification" below. |

### Correction 2: Entry numbering on the home page

| | |
|---|---|
| **1. Original content** | The document labels the projects "Entry 1", "Entry 2" and "Entry 3". |
| **2. Discrepancy identified** | The home-page project index labelled them with Roman numerals "I", "II", "III". That doesn't match the document, or the "Entry 1/2/3" labels used further down the same page. Screen readers also read them as "I Health Equity…", which is ambiguous. |
| **3. Correction made** | Labels changed to "Entry 1", "Entry 2", "Entry 3", in the site's small-caps label style. |
| **4. Final verification** | Live page confirmed after redeployment. See below. |

### Correction 3: LinkedIn address shortened

| | |
|---|---|
| **1. Original content** | "LinkedIn: https://www.linkedin.com/in/demitreakelley/" |
| **2. Discrepancy identified** | The link target was correct, but the visible text was shortened to "linkedin.com/in/demitreakelley". The document line was therefore not reproduced exactly. |
| **3. Correction made** | Visible text restored to "https://www.linkedin.com/in/demitreakelley/". The mobile layout wraps long words, so the full address can't cause sideways scrolling. |
| **4. Final verification** | Live page confirmed after redeployment. See below. |

### Correction 4: Outdated project notes (repository documentation, not the website)

| | |
|---|---|
| **1. Original content** | `CONTENT-NOTES.md` item 5: "Professional headshot or bio photo. None provided. None used." |
| **2. Discrepancy identified** | No longer accurate. A headshot was shared in chat on Nov 30, 2026, but as an inline image rather than a file. The notes also lacked the word-count results and the LinkedIn verification limit. |
| **3. Correction made** | Item 5 rewritten to state the headshot's actual status. Added item 6 (word counts) and item 7 (LinkedIn). Listed every navigation label added to the site. |
| **4. Final verification** | File content reviewed and committed. |

## Verification results

| Requirement | Result | Evidence |
|---|---|---|
| All completed entries included | **Pass** | Entries 1–3 present. Entry 4 (SCPI) is excluded on purpose: the document marks it "IN DEVELOPMENT", with results and publication "pending". |
| Eight subheadings per entry | **Pass** | 8/8 in each of Entries 1, 2 and 3, numbered and worded as in the document. |
| 450–650 words per entry | **Entry 3 fails. Entry 2 passes only on the full count.** Not corrected; see "Not corrected" below. | Entry 1: 564 words (516 in sections 1–7). Entry 2: 494 words (445). Entry 3: 434 words (391). |
| Original writing preserved | **Pass** | All narrative paragraphs in Entries 1–3, Focus and How I Work With AI match the document character for character, including straight apostrophes and the one em dash. |
| Credentials accurate | **Pass** | "J.D., MBA, MHA", "Howard University School of Law" and "Master of Laws (LL.M.), Expected 2027" match the document. "LL.M. Candidate" comes from the author's brief. No other credentials appear. |
| Screenshots under correct projects | **Pass** | Entry 1: the briefing screenshot (title mismatch confirmed acceptable by the author). Entry 2: the JusticeAccess AI intake screen. Entry 3: the LuxeLifeOS "Good morning" screen, then the dashboard, in the document's order. |
| External links work | **Pass, with one manual check** | Live site, stylesheet and script: 200. LuxeLifeOS app: 200 (page title "LuxeLifeOS"). Both Claude artifacts: 200, and their titles ("Health Equity & Civil Rights Law Brief — October 1, 2026", "JusticeAccess AI") match their entries. LuxeLifeOS GitHub repository: 200, public (checked by a separate fetch, because this session's proxy blocks github.com web pages). LinkedIn: status 999, its bot block, so check it by hand. |
| No fabrication | **Pass** | The reverse comparison found only navigation labels, button text and the brief's subtitle (all listed in `CONTENT-NOTES.md`). No testing results, accomplishments or functionality were added. The JusticeAccess artifact's governance card states the same test results as the document (6 scenarios; 5 passed, 1 partly correct, 0 fully incorrect). |
| Desktop and mobile layout | **Pass** | 0 px horizontal overflow at all six widths. No broken anchors. All images load. The menu opens, navigates and closes. Each section lands 88 px from the top, just below the fixed header (Contact sits lower because it's at the end of the page). The skip link is the first focusable element. No console errors. The only element under 24 px tall is the inline "Return to top" link in the footer sentence, which WCAG 2.2 target-size rules exempt as an inline link. |
| Publicly accessible | **Pass** | Repository visibility is public. Live page served with no credentials. |

## Not corrected (needs the author)

1. **Entry 3 word count.** 434 words (391 in sections 1–7), below the 450 minimum. Adding text would mean writing new content in the author's voice, which the content-integrity rule forbids. The author needs to add at least 16 words (full count) or 59 (sections 1–7 only).
2. **Entry 2 word count.** 494 words in full, but 445 if only sections 1–7 count. Whether this passes depends on how the requirement is measured.
3. **LinkedIn.** Open it by hand to confirm the profile loads.

(The headshot and the stray-marker decision, open at first audit, were resolved in Revision 3 below.)

## Design iterations

| # | Commit | Change | Reason |
|---|---|---|---|
| 1 | `f5edbea` | **Initial build.** Single page with anchor navigation for the six required sections. Palette set up as colour tokens. Cormorant Garamond for headings, Source Serif 4 for body text. SVG "DK" monogram with a double gold frame. Two-column grid for the eight subheadings. WebP images with JPEG fallback. | Classic luxury direction from the brief. |
| 1a | (before first commit) | **Gold only as decoration on light backgrounds.** Gold is used as text only on espresso. | Contrast measured at 2.38:1 for gold on ivory (fails WCAG) and 5.20:1 for gold on espresso (passes). |
| 1b | (before first commit) | **Removed a rule that displayed the JusticeAccess screenshot at 2× size.** | The 471 px source would have been visibly blurred. |
| 1c | (before first commit) | **Lining numerals,** first for headings, then site-wide. | Cormorant's default old-style "1." read as a Roman "I.", and "2027" looked uneven in the credentials. |
| 2 | `4101a8a` | **Added the Entry 1 screenshot** from document version 2, as responsive 540/1084 px versions shown at 320 px wide. | New image in the updated document. Cut the download from 222 KB to 55 KB on desktop. |
| 3 | `e9e9d80` | **Recorded the author's confirmation** of the Entry 1 screenshot. | Resolved the title-mismatch flag. |
| — | (GitHub settings) | **Repository made public and GitHub Pages turned on** by the author. First deployment succeeded. | This session can only create private repositories and can't change Pages settings. |
| 4 | `e1b2196` | **Replaced the three blurry screenshots** with the author's full-resolution captures. Trimmed the claude.ai viewer bar from the JusticeAccess capture. Added full-width and phone-width image layouts, with sharper versions for high-resolution screens. | The original images were 265–471 px wide and looked blurry. |
| 5 | `1a15b95` | **Audit corrections 1–4** above. Smaller-caps style for the home-page "Entry" labels. | Line-by-line comparison with the document. |
| 6 | `5699c71` | **Line-break points in the LinkedIn address** after each slash. | The full address (Correction 3) broke mid-word at phone widths. |
| 7 | Revision 3 | **Editorial headshot layout.** On the home page, two columns: name and credentials on the left, the full portrait on the right in an offset gold frame. On phones the portrait sits on top. About Me gets a tighter head-and-shoulders crop under "Focus". The DK monogram stays in the header and footer. | Author supplied a headshot and asked for an editorial layout. |
| 8 | Revision 3 | **Entry 3 image order and supplementary evidence.** The dashboard is now first and largest (360 px), then the morning briefing, then the cropped home-screen folder with an italic caption. | Author asked for the dashboard as the primary image and the home-screen screenshot as supplementary evidence. |

## Post-correction verification (live site, after deployment of `1a15b95`)

- Live HTML was byte-identical to the repository commit.
- `<title>` reads "AI Portfolio: Demitrea Kelley".
- Home index reads "Entry 1", "Entry 2", "Entry 3".
- LinkedIn text reads "https://www.linkedin.com/in/demitreakelley/". A follow-up commit adds
  line-break points after its slashes so it doesn't break mid-word on phones. The visible text
  is unchanged.
- Text re-check: all narrative paragraphs match. The only two lines a strict script flagged
  were (a) the "Entry 1:" heading, shown as a label plus title, and (b) the paragraph with the
  italic title, where the script added a space when removing the italics. Once that space is
  removed, it matches exactly.
- Layout re-check at 320, 390, 768 and 1440 px: no horizontal overflow, all images loaded, no
  overflowing contact entries, no script errors.

## Revision 3: Author-requested changes (December 1, 2026)

### R3-1: Stray markers in Entry 3 headings

| | |
|---|---|
| **1. Original content** | "4. How I Tested It[3]", "5. What I Changed[4]", "7. What This Shows[5]" |
| **2. Discrepancy identified** | Checked whether these are citations. The .docx package has no footnotes, endnotes or comments parts. The text has no footnote, endnote, comment or field references. `[3]`, `[4]` and `[5]` appear nowhere else in the document (no reference list). They are plain typed text, so they are formatting artifacts, not substantive citations. |
| **3. Correction made** | None needed on the site: the markers had been left off the published headings since the first build. Confirmed and recorded as a resolved decision. |
| **4. Final verification** | All three published entries use the same eight headings ("1. Summary" through "8. See It"), with no bracketed markers. Entry 4 is not published (in development). |

### R3-2: Professional headshot added

| | |
|---|---|
| **1. Original content** | Headshot supplied by the author (1600 × 2000 px). Not part of the .docx. |
| **2. Discrepancy identified** | Earlier, the headshot arrived as an inline chat image that couldn't be used. It has now arrived as a file. |
| **3. Correction made** | The home page shows the full portrait. About Me shows a tighter crop. Both come in standard and high-resolution versions (14–40 KB). The home-page image loads first, and the About image loads only when scrolled into view. The home-page alt text is "Professional headshot of Demitrea Kelley." The About copy has empty alt text so screen readers don't announce the same photo twice. |
| **4. Final verification** | Both images load on desktop and mobile, with no horizontal overflow. |

### R3-3: Entry 3 screenshots reordered; home-screen screenshot added

| | |
|---|---|
| **1. Original content** | The document places the morning-briefing screenshot first and the dashboard second. The home-screen screenshot isn't in the document; the author supplied it separately. |
| **2. Discrepancy identified** | Not an error. This was an author-requested change: make the dashboard the primary image, and add the home-screen screenshot if it clearly shows the app installed. |
| **3. Correction made** | Dashboard first and largest, then the briefing. The home-screen screenshot was checked: it shows the LuxeLifeOS icon in an iPhone "Health & Fitness" folder alongside native apps, so it shows the app on the home screen. It was cropped to the folder and its title, which removes the personal wallpaper photo; only heavily blurred colour remains behind the frosted folder. It's shown smaller, below a divider, with the caption "Supplementary evidence: LuxeLifeOS installed on an iPhone home screen" (author-requested label, not document text). |
| **4. Final verification** | All three images load in the new order. Entry 3's text is unchanged. |
