# Student Name: Devin Veasna

## 1. My Assigned Work
Built **Search & Browse Listings** page with:
- Responsive search input (col-lg-8 desktop, col-12 mobile)
- Collapsible filter sidebar (category checkboxes, price ranges)
- Product grid with multi-breakpoint layout (col-12, col-md-6, col-lg-4)
- Real-time filtering by category, price, and search term

## 2. Bootstrap Implementation
**Components Used:** Grid System, Cards, Form Controls, Buttons, Collapse utility, Responsive utilities (d-lg-none, d-lg-block)

Matches Table 1 plan:
- ✓ Input groups + form controls for search
- ✓ Cards + grid for product listings  
- ✓ Dropdowns/collapse for filtering
- ✓ Buttons for actions

## 3. Technical Challenges & Solutions
**Challenge (Table 4, Risk #2):** Dynamic filtering requires JavaScript to connect filter controls to product display.

**Solution:** Built `applyFilters()` function that:
1. Reads category checkboxes + price radio buttons + search input
2. Filters product array against all three criteria
3. Calls `renderProducts()` to update DOM without page reload
4. Shows "No results" message if needed

Also handled responsive filter visibility: hidden on mobile behind collapsible button (d-lg-none), always visible on desktop (d-lg-block).

## 4. AI / LLM Usage
**Yes**, used Claude AI to review and polish the built page.

**Asked:** "Create Search & Browse Listings with responsive multi-breakpoint grid and dynamic filtering"

**What I learned:** Multi-breakpoint classes (col-12/col-md-6/col-lg-4) are essential for responsive layouts. Tested by resizing browser, clicking all filters, and verifying search updates the grid correctly.

## 5. Live Site Link
* **Live URL:** https://github.com/VCU-257/ugly-build-with-bootstrap-group-15/blob/main/search_browse_listings.html