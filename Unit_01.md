# 🎨 Unit 1: Introduction to CSS

---

## 📘 1.1 What is CSS?

### 🧠 Definition
**CSS (Cascading Style Sheets)** is a style sheet language used to **describe the presentation of HTML elements** — colors, layouts, fonts, and spacing.  
It separates **content (HTML)** from **design (CSS)** to make web pages easier to maintain and more visually appealing.

### 💡 Key Points
- CSS enhances HTML by adding style and design.  
- One stylesheet can be reused across multiple pages.  
- It improves **website consistency, performance, and responsiveness**.

---

## 📘 1.2 Ways to Apply CSS

There are **three primary methods** to use CSS in a webpage:

---

### 🩵 a) Inline CSS
Used to style a **single element directly** within the HTML tag.

#### ✅ Syntax
```html
<tagname style="property:value;">Content</tagname>
🧩 Example
html
Copy code
<h1 style="color: red;">Hello World</h1>
🎨 Output
Displays a heading “Hello World” in red.

🩷 b) Internal CSS
Used when you want to style a single page by adding a <style> block inside the <head> section.

✅ Syntax
html
Copy code
<style>
selector {
  property: value;
}
</style>
🧩 Example
html
Copy code
<!DOCTYPE html>
<html>
<head>
<style>
  h1 {
    color: blue;
  }
</style>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
🎨 Output
The heading “Hello World” appears in blue.

💚 c) External CSS
Used for large projects — styles are placed in a separate .css file and linked with HTML.

✅ Linking Syntax
html
Copy code
<link rel="stylesheet" href="style.css">
🧩 Example
HTML File

html
Copy code
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
style.css

css
Copy code
h1 {
  color: green;
}
🎨 Output
The heading “Hello World” appears in green.

⚖️ CSS Priority Order
If multiple methods style the same element:

Priority	Type	Example
1️⃣	Inline CSS	<h1 style="color:red;">
2️⃣	Internal CSS	<style> h1 { color:blue; } </style>
3️⃣	External CSS	style.css file

📘 1.3 CSS Syntax
🧠 Definition
A CSS rule consists of a selector followed by a block of one or more property–value pairs.

✅ Structure
css
Copy code
selector {
  property: value;
}
🧩 Example
css
Copy code
p {
  color: purple;
  font-size: 20px;
}
🧾 Explanation
Selector: Targets the element (p)

Property: The style attribute (color, font-size)

Value: How it should appear (purple, 20px)

🎨 Output
All paragraphs display in purple text, 20 px font size.

📘 1.4 Comments in CSS
🧠 Definition
Comments are used to explain or annotate code and are ignored by browsers.

✅ Syntax
css
Copy code
/* This is a CSS comment */
h1 {
  color: orange; /* Changes heading color */
}
🎨 Output
The heading appears orange; the comment is not visible.

🧩 Unit 1 Summary
Concept	Description
CSS	Styles HTML elements
Inline CSS	Inside HTML tag using style attribute
Internal CSS	Inside <style> tag in <head>
External CSS	In a separate .css file linked to HTML
Syntax	selector { property: value; }
Comments	/* comment */ ignored by browser
Priority	Inline > Internal > External