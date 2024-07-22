
# HTML in One Video: Development

## Setting Up Your Development Environment

Before diving into HTML coding, you need to set up your development environment. This involves choosing a text editor and a web browser for testing your HTML pages.

### Text Editors

A good text editor makes writing HTML code easier and more efficient. Some popular text editors for HTML development include:

- **Visual Studio Code (VS Code)**: A free, open-source editor with powerful features and extensions.
- **Sublime Text**: A lightweight, highly customizable editor.
- **Atom**: An open-source editor with a strong community and many plugins.

### Browsers for Testing

To see how your HTML code renders, you'll need a web browser. The most commonly used browsers for web development are:

- **Google Chrome**: Known for its developer tools and extensions.
- **Mozilla Firefox**: Offers robust development tools and a focus on web standards.
- **Safari**: The default browser for macOS, with strong performance and developer tools.

## Basic HTML Elements

Now that your development environment is set up, let's dive into some basic HTML elements.

### Headings

Headings are used to define the titles and subtitles on a webpage. HTML provides six levels of headings, from `<h1>` to `<h6>`, with `<h1>` being the highest level and `<h6>` the lowest.

```html
<h1>This is a level 1 heading</h1>
<h2>This is a level 2 heading</h2>
<h3>This is a level 3 heading</h3>
<h4>This is a level 4 heading</h4>
<h5>This is a level 5 heading</h5>
<h6>This is a level 6 heading</h6>
```

### Paragraphs

Paragraphs are defined using the `<p>` tag. They are used to group blocks of text into logical sections.

```html
<p>This is a paragraph of text. It provides a way to separate blocks of content in a readable format.</p>
```

### Links

Links, or hyperlinks, are created using the `<a>` tag. They allow users to navigate between different pages or sections within the same page.

```html
<a href="http://www.example.com">This is a link to example.com</a>
```

### Images

Images are added to HTML documents using the `<img>` tag. This tag requires two attributes: `src` (the source of the image) and `alt` (alternative text for the image).

```html
<img src="image.jpg" alt="A description of the image">
```

### Lists

HTML provides two types of lists: ordered lists and unordered lists.

- **Ordered lists** use the `<ol>` tag and list items are defined using the `<li>` tag.

```html
<ol>
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ol>
```

- **Unordered lists** use the `<ul>` tag and list items are defined using the `<li>` tag.

```html
<ul>
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ul>
```

### Tables

Tables are created using the `<table>` tag. Within a table, you can use the `<tr>` tag to define rows, the `<th>` tag to define headers, and the `<td>` tag to define data cells.

```html
<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>
  <tr>
    <td>Data 1</td>
    <td>Data 2</td>
  </tr>
</table>
```

### Forms

Forms are used to collect user input and are created using the `<form>` tag. Within a form, you can use various input elements like `<input>`, `<textarea>`, and `<button>`.

```html
<form action="/submit-form" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name"><br><br>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email"><br><br>
  <button type="submit">Submit</button>
</form>
```

In the next section, we will cover more advanced HTML elements and their uses, helping you build more complex and functional web pages.