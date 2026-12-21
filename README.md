# Menu — Caldoc's Menu

A static, two-page restaurant website for "Caldoc Foods" / "Caldoc Systems", built with plain HTML, CSS, and Bootstrap 5. It presents a Nigerian menu — jollof rice, plantain and egg, moi moi, semovita and egusi, and more — with photos and prices, in a layout that adapts between desktop grids and mobile carousels.

There is no backend, no ordering system, and no JavaScript of its own: every dish, price, and review is hard-coded in the HTML, and the "Order Now" buttons are visual only (they have no click handlers).

## Pages

### `index.html` — Home

- Navbar (Home / Menu / About, collapsing to a hamburger on small screens)
- Hero: "It's not just Food, It's an Experience." with a jollof rice photo
- "Our Menu Catalogue" preview of three dishes (Plantain and Egg, Jollof Rice, Jollof Spaghetti — each priced `#500` as written in the markup)
- "View Full Menu" button linking to `menu.html`
- "Our Happy Clients" review carousel (three slides; the review text is repeated placeholder copy)
- Footer with an About blurb and social links

### `menu.html` — Full menu

Twelve dishes in four categories of three, each with a photo, a one-line description, and the same `#500` price:

| Category | Dishes |
|---|---|
| Breakfast | Fried Rice, Rice and Vegetable, Plantain and Beans |
| Lunch | Plantain and Egg, Jollof Rice, Jollof Spaghetti |
| Dinner | Moi Moi, Porridge, Semovita and Egusi Soup |
| Desserts & Drinks | Strawberry Parfait, Lemonade Cocktail, Strawberry Milkshake |

## How the responsive layout works

Every menu section is written **twice** in the markup, and Bootstrap display utilities decide which copy renders:

- **Desktop/tablet (`d-none d-md-block`)** — dishes in a three-column grid (`col-lg-4`)
- **Mobile (`d-block d-md-none`)** — the same dishes as a swipeable Bootstrap carousel with prev/next controls

Custom CSS (`style.css` for the home page, `menu.css` for the menu page) adds the circular food photos, antiquewhite cards, dotted dividers, and media queries at the 767px breakpoint that shrink the hero image and centre the text.

```mermaid
flowchart TD
    A[index.html — Home] -->|View Full Menu / nav| B[menu.html — Full menu]
    B -->|nav| A
    A --> C{Viewport width}
    B --> C
    C -->|md and up| D[Desktop grid: d-none d-md-block]
    C -->|below md| E[Mobile carousel: d-block d-md-none]
    D --> F[Hard-coded dishes, photos, #500 prices]
    E --> F
    F --> G[Order Now buttons — visual only, no handler]
```

## Tech stack

- HTML5 + CSS3 (no build step, no framework)
- Bootstrap 5.3.3 CSS/JS and Popper, loaded from the jsDelivr CDN — so an internet connection is needed for the grid, navbar collapse, and carousels to work
- Local JPG photos for every dish

## Project structure

```text
Menu/
├── index.html      # Home page: hero, 3-dish preview, reviews
├── menu.html       # Full menu: 4 categories × 3 dishes
├── style.css       # Home page styles + mobile media queries
├── menu.css        # Menu page styles + mobile media queries
└── *.jpg           # Dish and review photos (jollofrice.jpg, moimoi.jpg, …)
```

## Running it

No install or build step. Either open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Known limitations

- **"Order Now" / "Download App" do nothing** — there is no cart, checkout, or app behind them; this is a presentation site.
- Both pages reference local `css/bootstrap.min.css` and `js/bootstrap.min.js` files that are not in the repo (they 404); the CDN copies are what actually load. Bootstrap JS is also included three times at two different versions (5.0.2 and 5.3.3).
- Footer social links are placeholders (`www.intagram.com/#`, etc. — note the typo and missing scheme).
- Prices are written as `#500` in the markup rather than with the naira sign (₦).
- Dish markup is duplicated for desktop and mobile, so adding or repricing a dish means editing both copies on `menu.html` (and a third copy on `index.html` for the three preview dishes).

## What this project practised

- Building a responsive layout with Bootstrap's grid and display utilities, plus hand-written media queries
- Using Bootstrap carousels (including indicators and fade transitions) as the mobile presentation of a grid
- Structuring a multi-page static site with shared navbar/footer markup and per-page stylesheets
