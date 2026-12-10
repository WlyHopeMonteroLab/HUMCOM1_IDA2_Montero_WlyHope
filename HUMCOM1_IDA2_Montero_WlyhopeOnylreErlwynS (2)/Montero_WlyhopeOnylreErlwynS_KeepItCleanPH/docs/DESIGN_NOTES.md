# Design Notes: Keep It Clean, PH
MONTERO, WLYHOPE ONYLRE ERLWYN, S. · IDA2

## 1. Target Audience
Two groups: (a) local and foreign visitors to Philippine tourist spots, who may not know local waste rules, and (b) students and residents who want simple, credible steps. Most will read on a phone, so pages are mobile-first and use short, plain-English text.

## 2. Persuasive Goal and Elements
**Goal:** get visitors to take the 3-step Clean Visit pledge. **Benefit stated on the first screen:** cleaner beaches, safer water and better trips.
- **Reduction:** the pledge is broken into 3 easy steps.
- **Tailoring:** separate tips for visitors and residents (Solutions page).
- **Authority / credibility:** RA 9003, DENR, DOT and NSWMC data, each with sources.
- **Commitment and consistency:** the pledge form asks for a personal promise in the visitor's own words.
- **Self-monitoring:** the Clean Visit checklist.
- **Calls to action:** "Take the pledge" buttons on Home, Solutions and other pages.

## 3. POUR Accessibility Findings
- **Perceivable:** all images have descriptive alt text. The chart has a title, units, a source and a full data table. Text is at least 16px and colors were chosen for at least 4.5:1 contrast. (Verify with a contrast checker.)
- **Operable:** everything works with a keyboard. There is a skip link, visible focus outlines, and a CSS-only mobile menu built with a checkbox that stays focusable.
- **Understandable:** every form field has a label, a hint and a plain-language error message. Navigation is identical on every page, and the current page is marked.
- **Robust:** semantic HTML (header, nav, main, footer, table headers with scope, fieldset and legend), and the pages were checked with the W3C validator. (Record your final result.)

## 4. Design Trade-offs
1. **Own SVG illustrations instead of photographs.** They load fast and avoid copyright problems, but they are less realistic than real photos of Philippine places.
2. **CSS-only menu and no JavaScript.** It is simpler and more robust, but it lacks features such as closing the menu when a link is tapped. The quiz and animations from the first version were dropped.

## 5. Ethical Consideration
The site avoids false claims, fake urgency and guilt. It also acknowledges that littering is not only an individual problem: infrastructure and collection systems matter too. The pledge form does not store or share personal data, and the site says so clearly.

## 6. Credits
- Waste composition data: NSWMC (nswmc.emb.gov.ph), via Senate Economic Planning Office, *Philippine Solid Wastes* (2017).
- Boracay 2018 closure and 2019 arrivals: The SDG Communicator, "Save Our Spots!" (2021).
- Republic Act 9003 (LawPhil), UN SDG 12, DENR, DOT "Save Our Spots" campaign.
- Illustrations and the video were created by the author for this project.
