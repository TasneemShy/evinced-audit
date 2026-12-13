# Findings report: Love & Minter demo store (a11y-audits.com)

**Standard:** WCAG 2.2, Levels A and AA
**Scope:**
1. Home page header and navigation menu.
2. One product page: [MH40 Wireless](https://a11y-audits.com/products/mh40-wireless-silver-metal-navy-coated-canvas) (choose options, change quantity, add to cart).
3. Contact page form, including empty and invalid-email submissions.

**Tested with:** Chrome 158.0.8127.108 (arm64) on macOS, keyboard only, VoiceOver (with Chrome, and Safari for the contact form), browser zoom to 400%, WebAIM Contrast Checker; agent-driven Chrome and Playwright for DOM inspection.
**Limitation:** "Choose options" could not be tested: none of the store's 12 products has selectable options (variants).

| # | Finding | SC | Severity |
|---|---|---|---|
| 1 | Home header logo, links and icons are white on near-white | 1.4.3 Contrast (Minimum) (AA) | High |
| 2 | Home navigation menu is unusable at 400% zoom | 1.4.10 Reflow (AA) | High |
| 3 | Home cart link is pushed off-screen at 400% zoom | 1.4.10 Reflow (AA) | High |
| 4 | Contact "Send message" button has no visible focus indicator | 2.4.7 Focus Visible (AA) | High |
| 5 | Product "Add to cart" loses keyboard focus when the cart dialog opens | 2.4.3 Focus Order (A) | Medium |
| 6 | Product "Added to your cart!" is not exposed as a status message | 4.1.3 Status Messages (AA) | High |

---

## Finding 1: Home header logo, links and icons are white on near-white

| Field | Details |
|---|---|
| **Title** | Home page header: logo, navigation links and icons are white on a near-white background |
| **Page and element** | https://a11y-audits.com/ <br>Header (`header`): logo text `.header__logo-text` ("Love & Minter"), main navigation links `nav[aria-label="main"] a` (Home, Catalog, Contact) and the search, account and cart icon links. |
| **WCAG 2.2 success criterion** | 1.4.3 Contrast (Minimum) (AA). The icon links also fail 1.4.11 Non-text Contrast (AA). |
| **Severity** | **High**: sighted low-vision users can't find the site's main navigation, so key information is lost. |
| **Steps to reproduce** | 1. In Chrome on macOS, open https://a11y-audits.com/. <br>2. Look at the header: the logo, "Home", "Catalog", "Contact" and the icons are almost invisible. <br>3. In DevTools, inspect a header link: text colour `#FFFFFF`, background transparent over the page background `#F4F4F4`. <br>4. In the WebAIM Contrast Checker, enter foreground `#FFFFFF` and background `#F4F4F4`: **1.10:1** (needs 4.5:1 for text, 3:1 for icons). <br>5. Compare with the product or contact page, where the same header uses dark text (`#1A1A1A`). |
| **User impact** | People with low vision, colour-vision deficiency or a bright screen can't see the logo, navigation links or cart icon. They can't tell how to reach the catalog, contact page or cart from the home page. |
| **Recommended fix** | On the home page, use the same dark header colour as the other pages: `#1A1A1A` on `#F4F4F4` = 15.8:1 for text and icons. If the white "transparent header" style is meant to sit over the hero image, it must only appear while it is over that image, and it must still reach 4.5:1 against it. |
| **Evidence** | `evidence/home-header-1280.png` (100% zoom); `evidence/A1-header-invisible-400pct.jpg` (400% zoom, header icons and logo nearly invisible) |
| **Source** | Agent (contrast measured and confirmed by me) |

---

## Finding 2: Home navigation menu is unusable at 400% zoom

| Field | Details |
|---|---|
| **Title** | Home page navigation menu cuts off its links and Close button at 400% zoom |
| **Page and element** | https://a11y-audits.com/ <br>Menu button `header button[aria-controls="header-sidebar-menu"]` ("Open navigation menu") and the drawer it opens, `navigation-drawer#header-sidebar-menu` (`role="dialog"`). |
| **WCAG 2.2 success criterion** | 1.4.10 Reflow (AA) |
| **Severity** | **High**: users who zoom can't see or use the main navigation links. The task can only be finished another way (e.g. typing URLs), and the menu's key information is lost. |
| **Steps to reproduce** | 1. In Chrome on macOS, maximise a window at least 1280px wide and open https://a11y-audits.com/. <br>2. Zoom to 400% (Cmd and + until the zoom shows 400%). The header switches to the mobile layout. <br>3. Press Tab until the menu (hamburger) button is focused, then press Enter. <br>4. The menu opens but shows only the Facebook icon and "Account". Home, Catalog and Contact are not visible, and the round Close button is cut off by the top of the window. <br>5. Keep pressing Tab: focus moves to Home, Catalog and Contact, but they stay out of view or are drawn over the top edge of the panel. <br>Agent measurement: at 378 × 200 CSS px (400% of a 1512 × 800 window), the panel is 150px tall, and its content cannot scroll into view. At 320 × 640 the menu works, so the problem is the short viewport height at 400% zoom. |
| **User impact** | Low-vision users who zoom to 400% can't read or choose the main navigation links (Home, Catalog, Contact), and can hardly see how to close the menu. Keyboard users who zoom can't see where their focus is. |
| **Recommended fix** | Let the drawer fit the viewport and scroll: give the panel `max-height: 100dvh` and `overflow-y: auto` on its content (not fixed heights), and place the Close button inside the panel, at the top of its content. Test at 320 × 256 CSS px, i.e. a 1280 × 1024 window at 400%. |
| **Evidence** | `evidence/Unreadable-Navigation-menu.jpg` (Chrome, 400%); `evidence/home-menu-400pct-open.png` and `evidence/home-menu-400pct-tabbed.png` (378 × 200 CSS px; second image after tabbing, "Contact" drawn over the top edge) |
| **Source** | Me (found at 400% zoom), confirmed and measured by the agent |

---

## Finding 3: Home cart link is pushed off-screen at 400% zoom

| Field | Details |
|---|---|
| **Title** | Home page cart icon link has a fixed position far to the right, forcing horizontal scrolling at 400% zoom |
| **Page and element** | https://a11y-audits.com/ <br>Cart link `header a[href="/cart"]` ("Open cart"), which has the inline style `position: absolute; left: 1350px`. |
| **WCAG 2.2 success criterion** | 1.4.10 Reflow (AA) |
| **Severity** | **High**: zoom users can only reach the cart by scrolling in two directions to find an icon they can't see is there. |
| **Steps to reproduce** | 1. In Chrome on macOS, open https://a11y-audits.com/ in a window about 1280px wide. <br>2. Zoom to 400%. In the header, the cart icon is missing and a horizontal scrollbar appears. <br>3. Scroll right: the cart icon (with its item-count badge) is alone at the far right of an otherwise empty page. <br>4. In DevTools, inspect the cart link: inline style `position: absolute; left: 1350px`. The page is 1382 CSS px wide while the viewport is about 320 CSS px. <br>Also visible without zoom in any window narrower than about 1380px (e.g. at 1280px the cart icon is missing from the header). |
| **User impact** | Low-vision users who zoom can't see the cart in the header. To reach it they must scroll sideways across the whole page and back again, and may never find it. The other pages place the cart correctly, so this inconsistency also confuses people. |
| **Recommended fix** | Remove the inline `position: absolute; left: 1350px` from the cart link so it stays in the header's icon list (`.header__icon-list`) with search and account, as on the other pages. |
| **Evidence** | `evidence/Cart-icon-link-scrolled-far-to-the-right.jpg` (Chrome, 400%, scrolled right); `evidence/home-header-1280.png` (100% zoom at 1280px: no cart icon in the header) |
| **Source** | Agent (confirmed by me) |

---

## Finding 4: Contact "Send message" button has no visible focus indicator

| Field | Details |
|---|---|
| **Title** | Contact page: the "Send message" button shows no focus indicator |
| **Page and element** | https://a11y-audits.com/pages/contact <br>Submit button of the contact form: `main form button[type="submit"]` ("Send message") |
| **WCAG 2.2 success criterion** | 2.4.7 Focus Visible (AA) |
| **Severity** | **High**: it's the only way to send the form, and keyboard users can't see when they are on it. |
| **Steps to reproduce** | 1. In Chrome on macOS, open https://a11y-audits.com/pages/contact. <br>2. Using only the keyboard, press Tab to move through Name, E-mail and Message: each shows a blue dashed outline. <br>3. Press Tab once more to move to "Send message": nothing changes visually. <br>4. In DevTools, the focused button has `outline: none`, no box-shadow and no colour change. The other form fields and the header links use a 2px dashed blue outline. |
| **User impact** | Sighted keyboard users (e.g. people with motor disabilities, or who can't use a mouse) lose track of focus after the Message field. They can't tell whether pressing Enter will send the message, and may give up or press keys blindly. |
| **Recommended fix** | Remove the rule that sets `outline: none` on this button and give it the site's focus style, e.g. `button:focus-visible { outline: 2px dashed #1E6FD2; outline-offset: 3px; }`. With the offset, the outline sits on the form background `#E8E8E8` at 4.0:1, above the 3:1 needed for focus indicators. |
| **Evidence** | `evidence/contact-send-unfocused.png` and `evidence/contact-send-focused.png` (the same button, not focused and focused, look the same) |
| **Source** | Agent (confirmed by me) |

---

## Finding 5: Product "Add to cart" loses keyboard focus when the cart dialog opens

| Field | Details |
|---|---|
| **Title** | Product page: after "Add to cart", focus is lost and the "Added to your cart" dialog never receives it |
| **Page and element** | https://a11y-audits.com/products/mh40-wireless-silver-metal-navy-coated-canvas <br>Button `.product-info__buy-buttons button[type="submit"]` ("Add to cart"), and the dialog it opens, `cart-notification-drawer` (`role="dialog"`, `aria-modal="true"`) |
| **WCAG 2.2 success criterion** | 2.4.3 Focus Order (A) |
| **Severity** | **Medium**: users can still finish the task (VoiceOver announced the result and the next Tab entered the dialog), but focus is lost and they are confused about where they are. |
| **Steps to reproduce** | 1. In Chrome 158 on macOS, turn on VoiceOver (Cmd+F5) and open the product page. <br>2. Press Tab until "Add to cart" is focused, then press Enter. <br>3. The "Added to your cart!" dialog opens at the bottom right, but focus does not move into it. In DevTools, `document.activeElement` is `<body>`. The agent measured focus leaving the button 21 ms after Enter, when the button is disabled while loading. <br>4. Press Esc: the dialog closes and focus stays on `<body>` instead of returning to "Add to cart". <br>VoiceOver (Chrome) said: "item added to your cart". Focus was still on `<body>`. |
| **User impact** | Keyboard and screen reader users lose their place after the most important action on the page. They don't land in the dialog that opened, and after closing it they have to find their way back to the product controls. The next Tab happens to enter the dialog, but that depends on browser behaviour and can't be relied on. The contact form shows the same pattern: after sending, the next Tab starts again from the top of the page. |
| **Recommended fix** | When the dialog opens, move focus into it (e.g. to its message, given `tabindex="-1"`, or to the "View cart" link), and name it with `aria-labelledby` pointing to the "Added to your cart!" text. When it closes, return focus to "Add to cart". While loading, don't set `disabled` on the focused button: use `aria-disabled="true"` and `aria-busy="true"` instead, so focus isn't lost. |
| **Evidence** | `evidence/product-added-to-cart.png` (dialog open after Enter, while focus is on `<body>`); VoiceOver speech (Chrome): "item added to your cart" |
| **Source** | Agent (confirmed by me) |

---

## Finding 6: Product "Added to your cart!" is not exposed as a status message

| Field | Details |
|---|---|
| **Title** | Product page: the "Added to your cart!" confirmation is not marked up as a status message |
| **Page and element** | https://a11y-audits.com/products/mh40-wireless-silver-metal-navy-coated-canvas <br>The "Added to your cart!" text, the first `div` inside `cart-notification-drawer` |
| **WCAG 2.2 success criterion** | 4.1.3 Status Messages (AA) |
| **Severity** | **High**: the page never exposes the confirmation as a status, so whether screen reader users hear that the item was added depends on chance, not on the page. |
| **Steps to reproduce** | 1. In Chrome on macOS, open the product page. <br>2. Press Tab to "Add to cart" and press Enter. "Added to your cart!" appears. <br>3. In DevTools, inspect the message and its parents: there is no `role="status"`, `role="alert"` or `aria-live`, and focus does not move to it (see Finding 5). <br>4. With VoiceOver on, repeat step 2. VoiceOver (Chrome) said: "item added to your cart". It announced it even though the page has no status markup, so other screen readers or browsers may stay silent. |
| **User impact** | Blind and low-vision screen reader users may not learn whether the item was added. They might add it again (ending up with extra items) or leave the page unsure. |
| **Recommended fix** | Put the confirmation in a live region that already exists when the page loads, e.g. `<div role="status" aria-live="polite"></div>`, and insert the text "MH40 Wireless added to your cart" into it after the item is added. If you apply Finding 5's fix (focus moves into a dialog named by this text), the message is announced through focus as well. |
| **Evidence** | `evidence/product-added-to-cart.png` (message markup has no status role or live region); VoiceOver speech (Chrome): "item added to your cart" |
| **Source** | Agent (confirmed by me) |
