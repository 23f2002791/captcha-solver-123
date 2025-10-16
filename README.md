# CAPTCHA Solver Web Application

This is a simple, single-file responsive web application designed to simulate a CAPTCHA solver. It allows users to input text based on an displayed image, either provided via a URL parameter or defaulting to a local `sample.png`.

## Features

*   **Responsive Design**: Built with Tailwind CSS for a mobile-first, responsive user interface.
*   **Dynamic Image Loading**: The CAPTCHA image can be loaded dynamically using a `url` query parameter (e.g., `index.html?url=https://example.com/some-captcha.png`).
*   **Default Image**: If no `url` parameter is provided, it defaults to the `sample.png` image located in the same directory.
*   **User Input**: Provides an input field for users to type the perceived CAPTCHA text.
*   **Frontend Only**: This is a client-side only demonstration. The "solver" functionality here simply echoes the user's input, as real CAPTCHA validation would require a backend component.

## Getting Started

To run this application, you simply need a web browser.

1.  **Save the files**: Save `index.html`, `README.md`, `LICENSE`, and `sample.png` into the same directory.
2.  **Open `index.html`**: Double-click `index.html` in your file explorer, or open it with your web browser.

## Usage

*   Upon opening `index.html`, you will see the default `sample.png` image displayed.
*   Enter the text you believe is shown in the image into the input field.
*   Click the "Submit" button. Your entered text will be displayed below.

### Loading Custom CAPTCHA Images

You can specify a different CAPTCHA image by adding a `url` query parameter to the `index.html` file in your browser's address bar.

**Example:**
`file:///path/to/your/folder/index.html?url=https://example.com/path/to/your/image.png`

Replace `https://example.com/path/to/your/image.png` with the actual URL of the CAPTCHA image you wish to load.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **Tailwind CSS**: For styling and responsive design.
*   **JavaScript (ES6+)**: For dynamic image loading and form handling.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.