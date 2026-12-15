# Web Development 1 exam practice

This hand-coded blog is my practice project for the CMPU 1031 Web Development 1 exam on 7 January 2027. I use it to learn HTML, CSS and JavaScript by building each feature myself.

## What the past papers emphasize

I reviewed the four papers from 2022/23 through 2025/26 and the course notes in `notes/`. Repeated exam topics include separation of concerns and external CSS, the DOM, the CSS box model, selectors, positioning, paths, responsive design and media queries, JavaScript functions and scope, and accessibility. Other papers ask about HTML lists and document structure, CSS syntax and cascade, prototypes, Bootstrap, and JavaScript output and behavior. The notes add forms and regular expressions, arrays and loops, browser storage and JSON, cookies, tables, and more HTML semantics.

The website features below make me practise writing the code. For each one, I should also be able to explain the relevant choices and predict what the browser or JavaScript will do, since the papers often ask for explanations, diagrams, corrections, or output rather than a finished feature.

## Build in this order

### 1. Make a clear, semantic multi-page structure

- [ ] Expand the blog with a consistent header, navigation, `main`, articles, useful `aside` content, and footer across all pages.
- [ ] Add a page title, character encoding, viewport metadata, descriptive headings, and meaningful links to each page.
- [ ] Add a contents list using nested ordered and unordered lists; practise relative links between pages and assets, and an absolute URL to an external resource.
- [ ] Add images with accurate `alt` text. Include one decorative image with empty alt text and explain who benefits from text alternatives.
- [ ] Make a small wireframe, then a more detailed page mock-up. Be able to describe the difference between low- and high-fidelity prototypes.

**Practise for:** semantic HTML and accessibility, document structure and metadata, lists, paths, image sources and alt text, and prototyping.

### 2. Build a responsive article layout and style it with CSS

- [ ] Keep presentation in the shared external stylesheet. Add a small page-specific style using an internal stylesheet and a one-off inline style, then identify each method and explain why the shared external file is useful.
- [ ] Create example elements for element, class, ID, descendant and grouped selectors. Use classes for reusable styles and a unique ID where appropriate.
- [ ] Add a styled card and calculate its content, padding, border and margin. Draw and label the box model; demonstrate how `box-sizing` changes the sizing calculation.
- [ ] Add a nested text example using `em` or `rem`, then calculate the resulting font size.
- [ ] Make the layout work on narrow and wide screens with flexible widths, Flexbox, suitable units and at least one media query.
- [ ] Add a positioned badge or menu detail using `static`, `relative`, `absolute` and `fixed` examples; show how positioning affects normal flow and overlap.
- [ ] Add link and button states with pseudo-classes such as `:hover`, `:focus` and `:active`; use transitions sparingly and respect reduced-motion preferences.
- [ ] Add a small Bootstrap-styled component as an optional comparison, and be able to explain what the framework provides and its trade-offs.

**Practise for:** selector syntax, cascade and specificity, CSS errors, box-model diagrams, units, positioning, responsive design, media queries, pseudo-classes and Bootstrap.

### 3. Add an accessible interactive form

- [ ] Add a contact or article suggestion form with associated labels, appropriate input types, required fields and clear instructions.
- [ ] Validate input using built-in HTML constraints and JavaScript. Show useful inline error and success messages, and prevent submission when input is invalid.
- [ ] Use a regular expression for one suitable field (for example, a simple username rule). Explain the pattern and test both accepted and rejected examples.
- [ ] Handle form submission and input events with `addEventListener`; ensure messages are available to keyboard and screen-reader users.

**Practise for:** form controls, events, validation, regular expressions, DOM updates and accessible feedback.

### 4. Add an interactive article list

- [ ] Add a button to reveal or hide an article section and update its label or state as it changes.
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

- [ ] Write a semantic HTML fragment, a nested list, an image path and an external stylesheet link from memory.
- [ ] Write and explain common CSS selectors, a hover rule, a box-model diagram and a media query.
- [ ] Explain static versus absolute positioning and calculate a nested `em` font size.
- [ ] Draw a DOM tree and show a small JavaScript DOM change.
- [ ] Write a function that accepts arguments and returns a result; explain scope and trace a short snippet's output.
- [ ] Trace form input through validation and explain how the interface reports errors accessibly.
- [ ] Explain how separation of concerns helps maintainability, reuse and consistency, and how semantic markup and alt text help users and assistive technology.
- [ ] Explain the purpose of metadata, prototypes, Bootstrap, local storage, JSON, cookies and tables.

The past papers repeat some topics and vary others, so I will use this list alongside the full notes and practise explaining each implementation in my own words.
