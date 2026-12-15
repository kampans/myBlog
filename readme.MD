# Web Development 1 exam practice

This hand-coded blog is my practice project for the CMPU 1031 Web Development 1 exam on 7 January 2027. I use it to learn HTML, CSS and JavaScript by building each feature myself.

## What the past papers emphasize

I reviewed the four papers from 2022/23 through 2025/26 and the course notes in `notes/`. Repeated exam topics include separation of concerns and external CSS, the DOM, the CSS box model, selectors, positioning, paths, responsive design and media queries, JavaScript functions and scope, and accessibility. Other papers ask about HTML lists and document structure, CSS syntax and cascade, prototypes, Bootstrap, and JavaScript output and behavior. The notes add forms and regular expressions, arrays and loops, browser storage and JSON, cookies, tables, and more HTML semantics.

The website features below make me practise writing the code. For each one, I should also be able to explain the relevant choices and predict what the browser or JavaScript will do, since the papers often ask for explanations, diagrams, corrections, or output rather than a finished feature.

## Build in this order

Checklist key: `[x]` done in the website, `[ ]` not done, and `*` means partly present or started.

### 1. Make a clear, semantic multi-page structure

- [ ]* Expand the blog with a consistent header, navigation, `main`, articles, useful `aside` content, and footer across all pages. (You have shared navigation and some semantic elements; `main` is missing, and the home page footer is outside `body`.)
- [ ]* Add a page title, character encoding, viewport metadata, descriptive headings, and meaningful links to each page. (All pages have charset and viewport metadata and headings; two pages still have the generic title “HTML 5 Boilerplate.”)
- [ ]* Add a contents list using nested ordered and unordered lists; practise relative links between pages and assets, and an absolute URL to an external resource. (You have page links, relative stylesheet/image paths and external links, plus an unordered list; nested/ordered lists are missing.)
- [ ]* Add images with accurate `alt` text. Include one decorative image with empty alt text and explain who benefits from text alternatives. (Images have alt text, but one is vague and there is no decorative image example.)
- [ ] Make a small wireframe, then a more detailed page mock-up. Be able to describe the difference between low- and high-fidelity prototypes.

**Practise for:** semantic HTML and accessibility, document structure and metadata, lists, paths, image sources and alt text, and prototyping.

### 2. Build a responsive article layout and style it with CSS

- [ ]* Keep presentation in the shared external stylesheet. Add a small page-specific style using an internal stylesheet and a one-off inline style, then identify each method and explain why the shared external file is useful. (All pages link the shared external CSS; internal and inline examples are missing.)
- [ ]* Create example elements for element, class, ID, descendant and grouped selectors. Use classes for reusable styles and a unique ID where appropriate. (Element, ID and grouped selectors appear in the CSS; class and descendant selector examples are missing.)
- [ ]* Add a styled card and calculate its content, padding, border and margin. Draw and label the box model; demonstrate how `box-sizing` changes the sizing calculation. (Articles have padding, margin and a shadow, but the explicit border and box-sizing examples and diagram are missing.)
- [ ] Add a nested text example using `em` or `rem`, then calculate the resulting font size.
- [ ]* Make the layout work on narrow and wide screens with flexible widths, Flexbox, suitable units and at least one media query. (Flexbox is used for navigation and the page body; fixed-width images and no media queries mean the layout is not yet responsive.)
- [ ] Add a positioned badge or menu detail using `static`, `relative`, `absolute` and `fixed` examples; show how positioning affects normal flow and overlap.
- [ ]* Add link and button states with pseudo-classes such as `:hover`, `:focus` and `:active`; use transitions sparingly and respect reduced-motion preferences. (`:hover` and transitions are present; focus, active and reduced-motion handling are missing.)
- [ ] Add a small Bootstrap-styled component as an optional comparison, and be able to explain what the framework provides and its trade-offs.

**Practise for:** selector syntax, cascade and specificity, CSS errors, box-model diagrams, units, positioning, responsive design, media queries, pseudo-classes and Bootstrap.

### 3. Add an accessible interactive form

- [ ] Add a contact or article suggestion form with associated labels, appropriate input types, required fields and clear instructions.
- [ ] Validate input using built-in HTML constraints and JavaScript. Show useful inline error and success messages, and prevent submission when input is invalid.
- [ ] Use a regular expression for one suitable field (for example, a simple username rule). Explain the pattern and test both accepted and rejected examples.
- [ ] Handle form submission and input events with `addEventListener`; ensure messages are available to keyboard and screen-reader users.

**Practise for:** form controls, events, validation, regular expressions, DOM updates and accessible feedback.

### 4. Add an interactive article list

- [ ]* Add a button to reveal or hide an article section and update its label or state as it changes. (There is an Opinion button and a matching label, but no JavaScript behavior yet.)
- [ ] Store article data as an array of objects. Render it into the page by creating elements and appending them to the DOM.
- [ ] Add a text filter and a category filter. Use loops or `forEach`, conditionals, functions, array methods and string operations.
- [ ] Add a saved/favourite control for each article and update the page when clicked.
- [ ] Add a small live clock or formatted date using the `Date` object and a timer if desired.

**Practise for:** DOM selection and tree structure, `textContent`, element creation, events, arrays and objects, loops, functions, scope, data types, string conversion and predicting output.

### 5. Persist preferences and saved items

- [ ] Add a theme or text-size preference that is saved in `localStorage` and restored when the page loads.
- [ ] Save the favourite article IDs as JSON; parse them on load and keep the interface in sync when a favourite changes.
- [ ] As a separate learning exercise, set and inspect a session cookie and a persistent cookie; explain when each expires and how cookies differ from local storage.

**Practise for:** browser storage, JSON serialization and parsing, persistent preferences, and session versus persistent cookies.

### 6. Present structured data

- [ ] Add a small comparison or reading log using a semantic HTML table with a caption, header cells and data rows.
- [ ] Use `colspan` or `rowspan` only where the data calls for merged cells; style the table with CSS and keep it usable on a narrow screen.

**Practise for:** table elements, headings, rows, cells, spans and accessible data presentation.

## Exam-day check

Before the exam, I should be able to do these without copying an existing solution:

- [ ]* Write a semantic HTML fragment, a nested list, an image path and an external stylesheet link from memory. (The site already uses semantic elements, image paths and a stylesheet link; nested lists are not present.)
- [ ]* Write and explain common CSS selectors, a hover rule, a box-model diagram and a media query. (The site contains some selectors and hover rules; the box-model diagram and media query are missing.)
- [ ] Explain static versus absolute positioning and calculate a nested `em` font size.
- [ ]* Draw a DOM tree and show a small JavaScript DOM change. (The HTML provides material to draw a tree, but `script/scripts.js` is empty, so there is no DOM change yet.)
- [ ] Write a function that accepts arguments and returns a result; explain scope and trace a short snippet's output.
- [ ] Trace form input through validation and explain how the interface reports errors accessibly.
- [ ]* Explain how separation of concerns helps maintainability, reuse and consistency, and how semantic markup and alt text help users and assistive technology. (The site separates HTML and CSS and includes semantic tags and image alt text; being able to explain these benefits needs your own revision.)
- [ ] Explain the purpose of metadata, prototypes, Bootstrap, local storage, JSON, cookies and tables.

The past papers repeat some topics and vary others, so I will use this list alongside the full notes and practise explaining each implementation in my own words.
