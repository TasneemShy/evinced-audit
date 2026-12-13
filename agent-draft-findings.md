# Agent draft findings (UNVERIFIED: for human triage)

Standard: WCAG 2.2 A/AA. Tested by agent in Chrome (real browser + Playwright-driven). No screen reader was used.
Pages: `/` (header + menu), `/products/mh40-wireless-silver-metal-navy-coated-canvas`, `/pages/contact` (form).

## Proposed WCAG failures

| ID | Finding | Element | SC | Severity | Confidence | Measured evidence |
|---|---|---|---|---|---|---|
| A1 | Home header logo, nav links and icons are white on near-white | `/` `header a` | 1.4.3 Contrast (Minimum) AA; icons: 1.4.11 Non-text Contrast AA | High | High | #fff on #f4f4f4 = 1.10:1 (needs 4.5:1; 3:1 for large logo text and icons) |
| A2 | Home cart link is pinned off-screen, forcing sideways scrolling | `/` `header a[href="/cart"]` | 1.4.10 Reflow AA | High | High | Inline `position:absolute; left:1350px`. At 320px viewport, page scroll width is 1382px. Also off-screen at 1280px with no zoom |
| A3 | Add to cart drops keyboard focus; the modal opens without receiving it, and closing does not restore it | Product, `cart-notification-drawer` | 2.4.3 Focus Order A | High | High on behaviour, medium on SC | Focus is on BODY 21ms after Enter (button gets disabled), still BODY after dialog opens and after Esc. Mitigation: next Tab does enter the dialog |
| A4 | "Added to your cart!" is not exposed as a status message | Product, `cart-notification-drawer` | 4.1.3 Status Messages AA | High | Medium: needs screen reader | No aria-live/role=status around the text; no live region changed |
| A5 | Main product image alt text is a file name | Product, `.product-gallery img` | 1.1.1 Non-text Content A | High | High | `alt="20230518.jpg"` |
| A6 | "Send message" button has no visible focus indicator | Contact, `main form button[type=submit]` | 2.4.7 Focus Visible AA | High | High | outline none, no shadow, no colour change; looks the same focused/unfocused |
| A7 | "Send message" has a different accessible name | Contact, same button | 2.5.3 Label in Name A | Medium | High | `aria-label="Create a ticket to the customer support"` |
| A8 | Home page has no language at runtime | `/` `<html>` | 3.1.1 Language of Page A | Medium | High | Served HTML has `lang="en"`, live DOM has none. Product and contact keep it |
| A9 | Message field's only visible label is a placeholder, which disappears on typing | Contact, `textarea[name="contact[body]"]` | 3.3.2 Labels or Instructions A | Medium | Medium | No `<label>`; Name and E-mail have one |
| A10 | "Battery" column header is a data cell | Product, comparison table | 1.3.1 Info and Relationships A | Medium | High on markup, scope debatable | `<td class="th-product">` beside three `<th scope="col">` |
| A11 | "Contact Us" looks like a heading but is a paragraph | Contact, title beside the form | 1.3.1 Info and Relationships A | Low | Medium, scope debatable | `<p>` styled as a heading |
| A12 | Dialogs have no accessible name | Mobile menu `navigation-drawer`; cart `cart-notification-drawer` | 4.1.2 Name, Role, Value A | Medium | Medium | role=dialog with no aria-label/labelledby |
| A13 | Form field borders are very faint | Contact inputs; product quantity box | 1.4.11 Non-text Contrast AA | Medium | Low: interpretation | 1.27:1 against background (3:1 if the border is needed to identify the field) |

## Notes, not proposed as WCAG failures

| ID | Note | Why not a failure |
|---|---|---|
| N1 | Skip link is `display:none`, so it can never be focused | 2.4.1 can also be met by landmarks, and `<main>` exists |
| N2 | Enter on quantity +/- changes it by 2 (1 to 3); Space and mouse change it by 1 | Serious keyboard bug, but operable with Space or typing, so a strict 2.1.1 failure is arguable |
| N3 | Changing quantity with +/- triggers no announcement | Value is in a labelled field; check with a screen reader |
| N4 | "Buy it now" is `<a href="#">` and does nothing | Broken for everyone |
| N5 | On home, the cart icon is displayed before search but is last in tab order | Order still makes sense |
| N6 | axe "critical": `aria-controls="search-drawer"` points to a missing element | No user impact expected |

## Checked, no issue found
- Mobile menu: opens with Enter, sets aria-expanded, Tab stays inside, labelled Close button, Esc closes and returns focus.
- Contact empty / invalid email ("abc"): native browser errors, focus moves to the field, text is specific. 3.3.1 looks met.
- Header icons are 22x22px, but spacing meets the 2.5.8 exception.
- Product at 320px: 4px overflow, from the data table only (tables are exempt from 1.4.10).
- Contact form at 320px: no sideways scroll.

## Dropped by the agent
- "E-mail label overlaps invalid text": a mid-animation screenshot; gone after the animation ends.

## Limitations
- "Choose options" could not be tested: none of the 12 products has any options.
- No valid contact message was sent; hCaptcha (third party) loads on the form and was not touched.
- The site returned one HTTP 429 (rate limit); testing was slowed down.
- Scripts named `acc-issues*.js` look like the list of planted defects. The agent did not read them (only counted matches for "lang").
