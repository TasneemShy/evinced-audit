# My triage log

## My verdicts on the agent's findings

My verdicts after my testing  (Chrome + VoiceOver, macOS) on the first 6 findings and my own since we are short on time:

- **A1** is Accepted. got 1.10 on my color contrast checker (background #f4f4f4, foreground #ffffff). And it is high on severity.
- **A2** is Accepted. The cart icon link moves with the screen when resizing or zooming. And it is high on severity.
- **A3** is Accepted. Yes we lose focus for one iframe, but with the next tab it comes back where it should be. But still, it can be an accidental behavior we can’t trust and it will confuse the user. VoiceOver did say item added to cart.
  - *Update:* severity set to Medium (the task can still be finished; VoiceOver said "item added to your cart").
- **A4** is Accepted. "Added to your cart!" isn't marked up and even though my VoiceOver did announce it, it may not be the case for other screen readers. It is high on severity.
- **A5** is Modified.I checked all the items’s images and this looks like an isolated mistake so I will rate the severity lower. It is Medium severity.
- **A6** is Accepted. Yes "send message" button has no visible focus (more is mentioned on this button in my own findings, so this finding can be modified or mine can be considered as new findings).  This is high on severity.

## New findings from my own testing

- I noticed that the first iframe for pressing tab doesn’t show anything. Only on the second press we see the focus on "Home". It's Low severity.
- "book a Consultation" button in the Home page open a little pop up window but the focus ignores the window and continues with the home page, also esc does not close it. I rate this as high severity.
note: The button is in the home page body, not the header or navigation so it is out od scope. 
- "send message" button in the Contact page has several issues. As stated in findings A6 and A7, but also after pressing the button it does not state clearly whether the message got sent or not. If not it will move the focus back to the Name text field with no explanation and the VoiceOver starts describing the page elements again. And if it did go through the "Your message has been sent" acts just like "Added to your cart" from finding A4, it does not state it and it isn't marked up. And how the VoiceOver acts after, conforms that continuing in the right place is just an accidental behavior since the next tab after the message getting sent, is just describing the whole page. I rate this as high severity.

## VoiceOver Overview
- Skips large sections of text, including headings and descriptions.
- Most of the collapsed buttons were stated as is (VoiceOver: "collapsed, button", without the header of the section or the body if pressed and opened. Same as the pop up windows).
- Success criteria: 1.3.1 A, 2.4.6 AA, 4.1.2 A.

## 400% zoom Overview

- There is overlapping in the Home page with the search bar and the title, the Navigation menu is unreadable and can’t navigate through it, and the Catalog page.
- Scrolling sideways is only an issue on the home page because of the cart icon link (see finding A2).
- Success criterion: 1.4.4 AA, 1.4.10 AA.

---

# Added during the triage session with the agent

My own findings in a table, with the agent's comments from the session.

## My own findings (the agent missed these)

| ID | Finding | Status | My reasoning | Agent comment (to resolve) |
|---|---|---|---|---|
| M1 | Home: first Tab shows nothing; focus only appears on "Home" at the second Tab | Me, confirmed by agent | First tab stop shows no focus. I rated it Low. Not in the top 6. | The first stop is the **logo link** ("Love & Minter"). Its CSS has a focus outline, but none is painted (screenshot `evidence/home-logo-focused-tab1.png`); the agent first reported it as having an outline, which was wrong. This is **2.4.7 Focus Visible (AA)**. Text and focus are both invisible, so I'd say Medium, not Low. |
| M2 | Home: at 400% zoom the navigation menu is unreadable and can't be moved through | Me, confirmed by agent | The menu overlaps and can't be navigated at 400%. My mapping: 1.4.4 AA and 1.4.10 AA. | Confirmed at 378×200 CSS px (400% of your window): the drawer is 150px tall, Home and Catalog scroll out of view, "Contact" is drawn over the top edge and the Close button is cut in half (`evidence/home-menu-400pct-*.png`). Your own screenshot (`evidence/Unreadable-Navigation-menu.jpg`, real Chrome at 400%) shows the same thing: the open menu shows only the Facebook icon and "Account", with no Home / Catalog / Contact, and the Close button is cut off by the top of the window. Use yours as the main evidence. **1.4.10 only**: 1.4.4 Resize Text is about 200% text size, not 400% zoom. High. |
| M3 | Contact: after Send message, no clear result. If invalid, focus returns to Name with no explanation. If sent, "Your message has been sent" isn't marked up (same as A4) | Rejected as a WCAG failure (best-practice note) | In Chrome, VoiceOver gave no explanation when focus jumped back. I re-tested in Safari + VoiceOver with a valid name and an empty/invalid email: focus moved to the E-mail field, VoiceOver said it was invalid, and a popup showed "Enter an email address" / "Fill out this field". The jump can still feel unclear, because the only message is that short popup on one field at a time. | **Errors:** in Safari + VoiceOver the field is identified and the error is described in text (the browser popup), so 3.3.1 Error Identification and 3.3.3 Error Suggestion are met. Not a WCAG failure. Best practice: persistent inline error text under each field, linked with `aria-describedby`, `aria-invalid="true"`, and a summary of all errors at once. **Success message:** it appears after a full page reload, which 4.1.3 does not cover. Best practice: move focus to the message. |
| M4 | Home: "Book a Consultation" popup doesn't take focus, and Esc doesn't close it | Out of scope | High. | The button is in the home page body, not the header or navigation. The brief says to leave everything else out. Keep it out of the report; at most, mention it as out of scope. |
| M5 | Home: at 400%, the search bar overlaps the title | Rejected as a WCAG failure (best-practice note) | Evidence: `evidence/Overlapping-title.png`, taken in a narrow window at 400%. The search icon is drawn over the wrapped "Love & Minter" logo. | **Real overlap, but not a 1.4.10 failure.** The agent measured the search icon against the logo at each width: no overlap from 400px down to 290px wide; overlap starts at about 280px (CSS px) and the logo wraps to two lines at about 240px. 1.4.10 only requires content to work at 320 CSS px (1280px at 400%), and at 320px the icon and logo have 16px between them. Your window was narrower than 1280px, so at 400% it fell below 320px. Worth mentioning as a note (it would affect very narrow screens or zoom beyond 400%). |
| M5 (earlier evidence) | Home at 400%, first screenshot | Moved | My first screenshot (`evidence/Overlapping-in-the-Home-page.jpg`, now renamed `evidence/A1-header-invisible-400pct.jpg`) did not show the overlap; I took it in a full-screen window. | It shows the header icons and logo in white on light grey with no cart icon, so it is evidence for **A1** at 400% (renamed to `A1-header-invisible-400pct.jpg`). The cart screenshot is now `Cart-icon-link-scrolled-far-to-the-right.jpg` (A2). |

## General notes from my testing (not findings)
- **VoiceOver skipped text:** VoiceOver didn't read much of the text, titles and explanations. *Agent:* Tab only moves between controls. Read text with VO+Right Arrow (VO = Control+Option), or jump with the rotor (VO+U), before treating it as a finding.
- **"collapsed, button" with no name:** most collapsed buttons were announced like this, without the section title. *Agent:* this is real (axe button-name, home FAQ accordion), but it's in the home page body, so it's out of scope.
- **400% zoom outside scope:** the Catalog page also had problems at 400%, but it is out of scope. *Agent:* `evidence/Overlapping-in-the-Catalog-page.jpg` shows a floating "Filter and sort" button over the products: out of scope, and a sticky button is usually not a 1.4.10 failure on its own. Still useful as a contrast: on Catalog the header logo and cart icon are dark and stay in place at 400%, which shows that A1 and A2 affect the home page only.
