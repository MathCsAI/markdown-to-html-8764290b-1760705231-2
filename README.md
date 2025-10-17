# Markdown & Source Viewer with Tabs

This is a single-page web application built with vanilla HTML, CSS, and JavaScript. It provides a simple interface to view Markdown content, allowing users to switch between a rendered HTML view and the raw Markdown source using a tabbed interface. The application is designed to be fully client-side, responsive, and adheres to modern web development best practices.

## Features

*   **Rendered HTML View:** Displays Markdown content parsed and converted into HTML using the `marked.js` library.
*   **Original Markdown View:** Shows the raw Markdown text as it is, preserving its original formatting.
*   **Content Synchronization:** Both views are kept in sync, displaying different representations of the same underlying Markdown content.
*   **Syntax Highlighting:** Code blocks within the rendered HTML are automatically highlighted using `highlight.js`.
*   **Responsive Design:** Built with Bootstrap 5 to ensure a professional and mobile-friendly user experience.
*   **Vanilla JS:** No build tools or complex frameworks, making it lightweight and easy to understand.
*   **CDN-based Libraries:** All external libraries (Bootstrap, Marked.js, Highlight.js) are loaded via CDN links for simplicity and performance.
*   **Error Handling & Loading States:** Basic loading indicators and error messages are included for a better user experience.

## Technologies Used

*   **HTML5:** For the page structure.
*   **CSS3:** For styling and layout (custom styles + Bootstrap).
*   **JavaScript (ES6+):** For all interactive functionality.
*   **[Bootstrap 5](https://getbootstrap.com/):** A powerful, open-source front-end toolkit for building responsive designs.
*   **[Marked.js](https://marked.js.org/):** A fast Markdown parser and compiler.
*   **[Highlight.js](https://highlightjs.org/):** A syntax highlighter for the web.

## Setup and Usage

This application requires no special setup or server. Simply open the `index.html` file in your web browser.

1.  **Clone the repository (or download `index.html`, `README.md`, `LICENSE`):**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```
2.  **Open `index.html`:**
    Navigate to the `index.html` file in your file explorer and open it with your preferred web browser.

The application will load with a default Markdown content displayed in the "Rendered HTML" tab. You can click on the "Original Markdown" tab to view the raw source.

## Code Structure

The entire application is contained within a single `index.html` file:

*   **`<head>`:** Contains metadata, Bootstrap CSS, Highlight.js CSS, and custom CSS styles.
*   **`<body>`:**
    *   A main container `div` for the application content.
    *   `<h1>` for the page title.
    *   `<div id="markdown-tabs">` containing two `<button>` elements for switching views.
    *   `<div id="loading-spinner">` and `<div id="error-message">` for user feedback.
    *   `<div id="markdown-output">` where the rendered HTML from Markdown is displayed.
    *   `<pre id="markdown-source">` where the raw Markdown text is displayed.
    *   CDN links for Bootstrap JS, Marked.js, and Highlight.js.
    *   An embedded `<script>` block containing all the client-side JavaScript logic for tab switching, Markdown rendering, and content synchronization.

## JavaScript Details

The JavaScript code performs the following key actions:

1.  **Element References:** Retrieves DOM elements for the output area, source area, tab buttons, loading spinner, and error message.
2.  **`initialMarkdownContent`:** Defines a default Markdown string that is loaded upon application startup.
3.  **`showLoading()`, `hideLoading()`, `showError()`:** Utility functions for managing the loading spinner and error message display.
4.  **`renderMarkdownToOutput(markdownText)`:**
    *   Uses `marked.parse()` to convert the provided Markdown text into HTML.
    *   Injects the resulting HTML into the `#markdown-output` element.
    *   Calls `hljs.highlightAll()` to apply syntax highlighting to any code blocks within the rendered HTML.
    *   Includes error handling for `marked.js` and `highlight.js` loading issues or parsing errors.
5.  **`updateSourceDisplay(markdownText)`:**
    *   Sets the `textContent` of the `#markdown-source` element to the raw Markdown text.
6.  **`switchTab(tabId)`:**
    *   Manages the active state of the tab buttons (adding/removing `active` class).
    *   Hides both content areas (`#markdown-output`, `#markdown-source`).
    *   Based on `tabId` ('rendered' or 'source'), it shows the corresponding content area and calls the appropriate rendering/display function (`renderMarkdownToOutput` or `updateSourceDisplay`) to ensure content is up-to-date.
7.  **Event Listeners:** Attaches `click` event listeners to the tab buttons to trigger the `switchTab()` function.
8.  **Initialization:** Calls `switchTab('rendered')` on `DOMContentLoaded` to set the initial view.

## Customization

You can easily modify the default Markdown content by editing the `initialMarkdownContent` variable within the `<script>` tag in `index.html`.

## Contributing

Feel free to fork this repository, suggest improvements, or report issues.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.