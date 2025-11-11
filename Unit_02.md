# 🎨 Unit 2: CSS Selectors & Styling Basics

---

## 📘 2.1 CSS Selectors

### 🧠 Definition
**Selectors** are patterns used to **target and style specific HTML elements**.  
They tell the browser *which elements* the CSS rules apply to.

---

### 🩵 a) Universal Selector
Selects **all elements** on the page.

#### ✅ Syntax
```css
* {
  property: value;
}
🧩 Example
css
Copy code
* {
  font-family: Arial, sans-serif;
}
🎨 Output
All elements use the Arial font.

💚 b) Type (Element) Selector
Selects all elements of a specific type (tag).

✅ Syntax
css
Copy code
tagname {
  property: value;
}
🧩 Example
css
Copy code
p {
  color: blue;
}
🎨 Output
All paragraph text (<p>) is blue.

💜 c) Class Selector
Selects elements with a specific class attribute (can be reused multiple times).

✅ Syntax
css
Copy code
.classname {
  property: value;
}
🧩 Example
html
Copy code
<p class="note">This is important text.</p>
css
Copy code
.note {
  color: red;
}
🎨 Output
Only paragraphs with the note class appear red.

🩷 d) ID Selector
Selects an element with a specific unique ID.

✅ Syntax
css
Copy code
#idname {
  property: value;
}
🧩 Example
html
Copy code
<h1 id="main-title">Welcome</h1>
css
Copy code
#main-title {
  color: green;
}
🎨 Output
The heading with ID main-title is green.

💛 e) Grouping Selector
Apply the same style to multiple elements.

✅ Syntax
css
Copy code
h1, h2, p {
  color: purple;
}
🎨 Output
All <h1>, <h2>, and <p> elements become purple.

📘 2.2 Advanced Selectors
🧩 a) Attribute Selectors
Select elements based on attribute names or values.

✅ Syntax & Example
css
Copy code
input[type="text"] {
  background-color: lightyellow;
}

a[target="_blank"] {
  color: orange;
}
🎨 Output
Text boxes get a light yellow background.

Links that open in a new tab appear orange.

💫 b) Pseudo-classes
Used to style elements based on their state or position.

✅ Examples
css
Copy code
a:hover {
  color: red;
}
input:focus {
  border: 2px solid blue;
}
p:first-child {
  font-weight: bold;
}
🎨 Output
Links turn red on hover.

Focused input fields get a blue border.

The first paragraph in a section becomes bold.

🧩 c) Pseudo-elements
Used to style specific parts of an element.

✅ Examples
css
Copy code
p::first-line {
  color: green;
}
p::first-letter {
  font-size: 30px;
  color: red;
}
p::after {
  content: " [Read more]";
  color: blue;
}
🎨 Output
The first line of a paragraph is green.

The first letter is red and large.

A blue “[Read more]” appears after each paragraph.

📘 2.3 Colors & Backgrounds
💠 a) Colors
CSS supports multiple color formats:

Named colors: red, blue

HEX: #ff0000

RGB: rgb(255, 0, 0)

RGBA: rgba(255, 0, 0, 0.5) (adds transparency)

HSL: hsl(0, 100%, 50%)

🧩 Example
css
Copy code
h1 {
  color: rgba(0, 128, 0, 0.8);
}
🎨 Output
Heading appears in semi-transparent green.

🌈 b) Backgrounds
Used to style the element’s background.

✅ Properties
background-color

background-image

background-repeat

background-size

background-position

background-attachment

🧩 Example
css
Copy code
body {
  background-color: lightblue;
  background-image: url("bg.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center;
}
🎨 Output
Page has a light blue background and a centered full-screen image.

📘 2.4 Borders
🧠 Definition
Borders are lines drawn around elements.

✅ Common Properties
border-width

border-style (solid, dotted, dashed, double)

border-color

border-radius (rounded corners)

🧩 Example
css
Copy code
div {
  border: 3px solid black;
  border-radius: 10px;
}
🎨 Output
A box with a solid black border and rounded corners.

📘 2.5 Text & Font Styling
✨ a) Text Properties
css
Copy code
h1 {
  color: darkblue;
  text-align: center;
  text-decoration: underline;
  text-transform: uppercase;
}
🎨 Output
Headings are centered, uppercase, and underlined in dark blue.

🖋️ b) Font Properties
css
Copy code
p {
  font-family: "Arial", sans-serif;
  font-size: 18px;
  font-weight: bold;
  font-style: italic;
  line-height: 1.5;
  letter-spacing: 2px;
}
🎨 Output
Paragraphs appear bold, italicized, with good line spacing and letter spacing.

💎 c) Web Fonts
You can import fonts from Google Fonts.

✅ Example
html
Copy code
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
css
Copy code
body {
  font-family: 'Poppins', sans-serif;
}
🎨 Output
Text is displayed in the Poppins font.

🧩 Unit 2 Recap
Concept	Description
Selectors	Target HTML elements for styling
Class Selector	Uses .classname
ID Selector	Uses #idname
Attribute Selector	Matches based on HTML attributes
Pseudo-classes	Style based on state (hover, focus, etc.)
Pseudo-elements	Style part of an element (::before, ::after)
Colors & Backgrounds	Add visual design and depth
Borders	Define outlines and corners
Fonts & Text	Control typography and text effects