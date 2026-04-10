# Student Name: [Kannan Venkateswaran]

## 1. My Assigned Work
My assigned work focused on the product details page in [products.html](products.html).

* **Layout:** Designed the product detail structure with a product image section and an information box.
* **Actions:** Implemented functional **Add to Cart** and **Message Seller** buttons.
* **Responsiveness:** Built the layout so desktop shows side-by-side sections, while mobile stacks elements vertically for better readability and usability.

## 2. Bootstrap Implementation
I used Bootstrap components and utility classes to build the product detail page and stayed aligned with the Table 1 plan (image + info panel layout, action buttons, and responsive behavior).
* **Components Used:** Bootstrap Navbar (`navbar`, `navbar-expand-lg`, `navbar-toggler`, `collapse`), Grid system (`container`, `row`, `col-12`, `col-md-6`), Card (`card`, `card-body`), Form Control (`form-control` for search), Buttons (`btn`, `btn-primary`, `btn-outline-secondary`, `btn-lg`), Badge (`badge`), Alert (`alert`, `alert-success`, `d-none`), and spacing/flex utilities (`py-*`, `mb-*`, `d-flex`, `flex-wrap`, `gap-*`, `w-100`).

## 3. Technical Challenges & Solutions
The hardest part was making the product layout feel consistent across screen sizes while keeping the actions clear.

* **Challenge:** Keep image and info side-by-side on desktop, but stacked and readable on mobile.
* **Solution:** I used Bootstrap grid breakpoints (`col-12 col-md-6`) so both sections stack naturally on small screens and split into two columns on medium+ screens.

* **Challenge:** Keep action buttons usable on all devices.
* **Solution:** I used `d-flex flex-column flex-sm-row gap-2` with `w-100` so buttons are full-width and stacked on small screens, then become side-by-side from the `sm` breakpoint onward.

* **Challenge:** Showing user feedback without navigating away.
* **Solution:** I added an alert container (`#actionMessage`) and simple JavaScript click handlers for both buttons to show status messages immediately.

## 4. AI / LLM Usage
Yes, I used an AI tool to speed up implementation and verify Bootstrap patterns.
* **What I asked the AI:** “What is a clean Bootstrap 5 pattern for a responsive product detail page with two columns on desktop, stacked on mobile, plus Add to Cart and Message Seller actions with feedback?”
* **How it helped & What I learned:** It suggested the breakpoint/class structure (`col-12 col-md-6`, `flex-column flex-sm-row`) and a simple event-listener pattern for button feedback. I validated the behavior manually in browser responsive mode and confirmed each class/JS line before finalizing.

## 5. Live Site Link
*Provide the GitHub Pages link to the specific page(s) you built.*
* **Live URL:** https://github.com/VCU-257/ugly-build-with-bootstrap-group-15