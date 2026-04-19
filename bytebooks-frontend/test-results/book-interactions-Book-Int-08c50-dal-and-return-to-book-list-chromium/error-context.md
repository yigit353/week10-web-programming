# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: book-interactions.spec.ts >> Book Interaction Tests >> should close detail modal and return to book list
- Location: v1/tests/book-interactions.spec.ts:138:3

# Error details

```
Error: page.goto: Target page, context or browser has been closed
Call log:
  - navigating to "http://localhost:5173/", waiting until "load"

```

# Test source

```ts
  1   | /**
  2   |  * Book Interaction Tests
  3   |  *
  4   |  * WHY THESE TESTS MATTER:
  5   |  * Interaction tests verify that users can actually use the application, not
  6   |  * just that it renders. The two core user journeys tested here are:
  7   |  *   1. Clicking a book card to view its full details in a modal overlay.
  8   |  *   2. Dismissing that modal and returning to the book list.
  9   |  * Without these tests, a regression could silently break the ability to view
  10  |  * book details — the most fundamental feature after the list itself.
  11  |  *
  12  |  * KEY ARCHITECTURAL NOTE — MODALS NOT ROUTES:
  13  |  * ByteBooks uses state-based navigation throughout: there is no React Router
  14  |  * and no URL changes. The book detail view is a MODAL rendered conditionally
  15  |  * by the BookList component. When the user clicks a book card, BookList sets
  16  |  * its `selectedBook` state to that book object, which causes BookDetail to
  17  |  * mount as a `.book-detail-overlay` in the DOM. Calling onClose (via the
  18  |  * close button or clicking the overlay background) sets `selectedBook` back
  19  |  * to null, which unmounts BookDetail entirely — it is removed from the DOM,
  20  |  * not merely hidden. This is why we assert `not.toBeVisible()` on close rather
  21  |  * than checking a CSS display property.
  22  |  *
  23  |  * PLAYWRIGHT FEATURES USED:
  24  |  * - test.describe: Groups related tests so they appear together in reports.
  25  |  * - beforeEach: Shared setup that runs before every test in the describe block,
  26  |  *   keeping individual tests focused on their own assertions.
  27  |  * - page.goto / locator / click: Core navigation and interaction primitives.
  28  |  * - waitFor / toBeVisible: Explicit waits for async state changes (the API
  29  |  *   fetch and React re-render) before asserting.
  30  |  * - locator scoping: Calling `.locator()` on an existing locator restricts
  31  |  *   the query to descendants, preventing cross-card matches.
  32  |  * - not.toBeVisible(): Asserts an element is absent or hidden after the modal
  33  |  *   is closed. Playwright retries this assertion automatically until it passes
  34  |  *   or the timeout expires.
  35  |  */
  36  | 
  37  | import { test, expect } from '@playwright/test'
  38  | 
  39  | test.describe('Book Interaction Tests', () => {
  40  |   /**
  41  |    * beforeEach — shared navigation setup
  42  |    *
  43  |    * Every test in this block starts from the Books page. Because the app uses
  44  |    * state-based navigation (no React Router), we must:
  45  |    *   1. Navigate to '/' to load the React app.
  46  |    *   2. Click the "Books" nav item to trigger the internal state change that
  47  |    *      renders the BookList component.
  48  |    *   3. Wait for .book-grid to be visible, confirming the /books API call has
  49  |    *      resolved and at least one book card is present in the DOM.
  50  |    *
  51  |    * Doing this in beforeEach means each test gets a clean, fully-loaded Books
  52  |    * page without needing to duplicate these steps.
  53  |    */
  54  |   test.beforeEach(async ({ page }) => {
  55  |     // Load the React app from the base URL (http://localhost:5173).
> 56  |     await page.goto('/')
      |                ^ Error: page.goto: Target page, context or browser has been closed
  57  | 
  58  |     // The app renders the Dashboard page by default. Click the "Books" nav
  59  |     // item to switch to the book list view. Playwright auto-waits for the
  60  |     // element to be visible and enabled before clicking.
  61  |     await page.locator('.nav-item', { hasText: 'Books' }).click()
  62  | 
  63  |     // Wait for the book grid to appear, which confirms the BookList component
  64  |     // has finished fetching data from the /books API and rendered the cards.
  65  |     await expect(page.locator('.book-grid')).toBeVisible()
  66  |   })
  67  | 
  68  |   // ---------------------------------------------------------------------------
  69  |   // Test 1: Clicking a book card opens the detail modal
  70  |   //
  71  |   // This test verifies the primary interaction path: a user clicks a book card
  72  |   // to view its full details. It confirms that:
  73  |   //   - The .book-detail-overlay modal mounts in the DOM after the click.
  74  |   //   - The .book-detail-card inside the overlay is visible (the card did not
  75  |   //     accidentally close itself via event bubbling).
  76  |   //   - The modal contains meaningful content: a non-empty title and author.
  77  |   // ---------------------------------------------------------------------------
  78  |   test('should click on book card and open detail modal', async ({ page }) => {
  79  |     // Locate the first book card and read its title text so we can verify the
  80  |     // modal shows the same book's data. We scope the title lookup to the card
  81  |     // so we don't accidentally match a title on a different card.
  82  |     const firstCard = page.locator('.book-card').first()
  83  | 
  84  |     // Capture the title text from the card before clicking, so we can confirm
  85  |     // the modal displays the correct book's information afterwards.
  86  |     const cardTitle = await firstCard.locator('.book-title').textContent()
  87  | 
  88  |     // Click on the book title within the card. We target .book-title rather
  89  |     // than the card root to avoid hitting the .btn-edit or .btn-delete buttons
  90  |     // that sit at the bottom of the card. The click bubbles up through the
  91  |     // wrapper div (which carries the onClick handler) to trigger setSelectedBook
  92  |     // in BookList, causing BookDetail to mount.
  93  |     await firstCard.locator('.book-title').click()
  94  | 
  95  |     // Wait for the modal overlay to appear. Because BookDetail is conditionally
  96  |     // rendered (it is mounted when selectedBook is truthy and unmounted when
  97  |     // null), toBeVisible() here also implicitly confirms the component mounted.
  98  |     await expect(page.locator('.book-detail-overlay')).toBeVisible()
  99  | 
  100 |     // Confirm the inner card element is visible. This rules out a scenario
  101 |     // where the overlay rendered but the card content did not.
  102 |     await expect(page.locator('.book-detail-card')).toBeVisible()
  103 | 
  104 |     // Verify the modal title element exists and contains text. Scoping to
  105 |     // .book-detail-card ensures we query inside the modal, not the grid.
  106 |     const detailCard = page.locator('.book-detail-card')
  107 |     const detailTitle = detailCard.locator('.detail-title')
  108 |     await expect(detailTitle).toBeVisible()
  109 | 
  110 |     // The modal title should match the title we read from the card, confirming
  111 |     // the correct book's data was passed to BookDetail via selectedBook state.
  112 |     const detailTitleText = await detailTitle.textContent()
  113 |     expect(detailTitleText?.trim().length).toBeGreaterThan(0)
  114 |     expect(detailTitleText?.trim()).toBe(cardTitle?.trim())
  115 | 
  116 |     // Confirm the author element is present and non-empty inside the modal.
  117 |     // BookDetail renders the author as ".detail-author" in the format "by <name>".
  118 |     const detailAuthor = detailCard.locator('.detail-author')
  119 |     await expect(detailAuthor).toBeVisible()
  120 |     const detailAuthorText = await detailAuthor.textContent()
  121 |     expect(detailAuthorText?.trim().length).toBeGreaterThan(0)
  122 |   })
  123 | 
  124 |   // ---------------------------------------------------------------------------
  125 |   // Test 2: Closing the detail modal returns to the book list
  126 |   //
  127 |   // This test verifies the dismissal path: after opening the modal, the user
  128 |   // clicks the close button and returns to the book list. It confirms that:
  129 |   //   - The .book-detail-overlay is removed from the DOM after clicking close.
  130 |   //   - The .book-grid is still visible, confirming the list view persisted
  131 |   //     underneath the modal and is immediately usable after dismissal.
  132 |   //
  133 |   // NOTE: BookDetail is conditionally rendered, so "closing" means the
  134 |   // component unmounts (selectedBook is set to null in BookList). Playwright's
  135 |   // not.toBeVisible() assertion retries until the element is gone or the
  136 |   // 30-second timeout expires, making it resilient to animation delays.
  137 |   // ---------------------------------------------------------------------------
  138 |   test('should close detail modal and return to book list', async ({ page }) => {
  139 |     // Open the modal by clicking the title of the first book card, using the
  140 |     // same targeting strategy as Test 1 (avoid the action buttons).
  141 |     const firstCard = page.locator('.book-card').first()
  142 |     await firstCard.locator('.book-title').click()
  143 | 
  144 |     // Confirm the overlay is visible before attempting to close it. This makes
  145 |     // the test fail at the right assertion if the open step regresses.
  146 |     await expect(page.locator('.book-detail-overlay')).toBeVisible()
  147 | 
  148 |     // Click the close button rendered by BookDetail. This calls the onClose
  149 |     // prop, which executes () => setSelectedBook(null) in BookList, causing
  150 |     // React to unmount the BookDetail component on the next render.
  151 |     await page.locator('.detail-close-btn').click()
  152 | 
  153 |     // Assert the overlay is no longer visible. Because BookDetail is unmounted
  154 |     // (not just hidden), Playwright will report the element as detached from
  155 |     // the DOM, which satisfies not.toBeVisible(). The assertion retries until
  156 |     // the React re-render completes.
```