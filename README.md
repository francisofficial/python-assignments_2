# Enhanced HTML5 Form — README

## Project Overview

This project is a single HTML file (`enhanced-form.html`) that demonstrates the use of **semantic HTML5 structure**, **well-structured content elements**, and a **fully featured form** with validation and accessibility best practices.

It was created as part of a Week 2 learning assignment.

## Features

* **Semantic layout**: Uses `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, and `<footer>`.
* **Structured content**:

  * Unordered and ordered lists.
  * Tables with `<caption>`, `<thead>`, `<tbody>`, `<th scope>` for accessibility.
  * Embedded media (`<img>`, `<video>` inside `<figure>` with `<figcaption>`).
* **Complete HTML5 form**:

  * Input types: `text`, `email`, `password`, `tel`, `url`, `number`, `date`, `time`, `color`, `range`, `file`.
  * Form helpers: `datalist`, `select`, `radio`, `checkbox`, `textarea`, `output`.
  * Attributes: `placeholder`, `required`, `autocomplete`, `readonly`, `pattern`, `minlength`, `min`/`max`/`step`, `accept`.
  * Built-in HTML5 validation with hints and `title` messages.
* **Accessibility**:

  * Proper `<label>` pairing.
  * Use of `<fieldset>` and `<legend>` for grouped fields.
  * `aria-describedby`, visible required indicators, and skip link for screen readers.
  * High contrast color scheme and focus styles.
* **Responsive styling**: Layout adjusts to different screen sizes.

## How to Run

1. Download or copy the file: **`enhanced-form.html`**.
2. Open it in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Explore the sections:

   * About & Quick Facts (with lists and table).
   * Pricing Tiers (table with lists).
   * Media (image + video preview).
   * Registration Form (all form elements).
4. Try submitting the form with missing or invalid inputs to see **native HTML5 validation**.

## File Structure

* `enhanced-form.html` — single self-contained HTML file with inline CSS and form.

## Notes

* The form uses `action="#"` (no backend). Submissions will not be stored.
* File upload input is restricted to PDFs but has no client-side size enforcement.
* Password requires **at least 8 characters with one letter and one number**.

## Author / Assignment

Prepared for **Week 2 Web Assignment** as a demonstration of **enhanced HTML5 form design**.
