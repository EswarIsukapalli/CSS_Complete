# 🧱 Unit 3: CSS Box Model & Layouts

---

## 📘 3.1 CSS Box Model

### 🧠 Definition
Every HTML element is treated as a **rectangular box** in CSS.  
The **Box Model** describes how the size of this box is determined by:

1. **Content** – The actual text or image inside.  
2. **Padding** – Space between content and border.  
3. **Border** – The visible edge around padding.  
4. **Margin** – Space outside the border (distance from other elements).

---

### 💡 Box Model Diagram

+---------------------------+
| Margin |
| +---------------------+ |
| | Border | |
| | +---------------+ | |
| | | Padding | | |
| | | +---------+ | | |
| | | | Content | | | |
| | | +---------+ | | |
| | +---------------+ | |
| +---------------------+ |
+---------------------------+

php-template
Copy code

---

### ✅ Example
```html
<!DOCTYPE html>
<html>
<head>
<style>
div {
  width: 200px;
  padding: 20px;
  border: 5px solid red;
  margin: 30px;
  background-color: lightyellow;
}
</style>
</head>
<body>
  <div>This is a box.</div>
</body>
</html>
🎨 Output
A yellow box with:

20px space inside (padding)

Red 5px border

30px gap outside (margin)

📘 3.2 Width & Height
🧠 Definition
width and height define the content box size.

You can control how large or small an element should appear.

⚙️ Additional Properties
max-width / min-width

max-height / min-height

✅ Example
css
Copy code
div {
  width: 300px;
  min-height: 100px;
  max-height: 200px;
  border: 2px solid blue;
}
🎨 Output
The box height will not go below 100px or exceed 200px.

📘 3.3 Overflow
🧠 Definition
Specifies what happens when content exceeds the box size.

💡 Values
Property Value	Description
visible	Default, content overflows
hidden	Overflowed content is clipped
scroll	Adds scrollbars always
auto	Adds scrollbars only when needed

✅ Example
css
Copy code
div {
  width: 150px;
  height: 100px;
  border: 2px solid black;
  overflow: scroll;
}
🎨 Output
If content is too large, scrollbars appear inside the box.

📘 3.4 Outline vs Border
Feature	Border	Outline
Space	Takes up space	Does not take space
Location	Inside box area	Outside border
Rounded Corners	Supports border-radius	Doesn’t support it

✅ Example
css
Copy code
div {
  border: 2px solid red;
  outline: 3px dashed blue;
}
🎨 Output
A red-bordered box with a blue dashed outline around it.

📘 3.5 Display Property
🧠 Definition
Controls how an element is displayed in the document.

💡 Common Values
Value	Description
block	Starts on new line (e.g. <div>, <p>)
inline	Sits beside others (e.g. <span>, <a>)
inline-block	Inline but allows width/height
none	Hides the element

✅ Example
css
Copy code
span {
  display: block;
  color: red;
}
🎨 Output
The <span> appears on a new line like a block element.

📘 3.6 Positioning
🧠 Definition
Specifies how elements are positioned in the document flow.

💡 Position Values
Value	Description
static	Default position
relative	Moves relative to its original spot
absolute	Positioned relative to its parent
fixed	Stays in place while scrolling
sticky	Sticks when scrolling past a point

✅ Example
css
Copy code
.box1 {
  position: relative;
  top: 20px;
  left: 30px;
}
🎨 Output
Moves the box 20px down and 30px right from its normal position.

📘 3.7 Float & Clear
🧠 Float
Moves elements to left or right so text wraps around them.

css
Copy code
img {
  float: left;
  margin-right: 20px;
}
➡ Image moves to the left, text flows beside it.

💧 Clear
Stops elements from floating beside floated elements.

css
Copy code
p {
  clear: both;
}
➡ Paragraphs start below floated elements.

📘 3.8 Flexbox (Flexible Box Layout)
🧠 Definition
A 1D layout system that aligns items horizontally or vertically with ease.

🧩 Container Properties
Property	Description
display: flex;	Activates flexbox
flex-direction	row, column
justify-content	Horizontal alignment
align-items	Vertical alignment
flex-wrap	Allows items to wrap

🧩 Item Properties
Property	Description
flex-grow	How much item expands
flex-shrink	How much item shrinks
flex-basis	Default size of item

✅ Example
html
Copy code
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
css
Copy code
.container {
  display: flex;
  justify-content: space-around;
  align-items: center;
}
.item {
  background: lightgreen;
  padding: 20px;
}
🎨 Output
Boxes “1”, “2”, “3” line up horizontally and evenly spaced.

📘 3.9 CSS Grid Layout
🧠 Definition
Grid is a 2D layout system — lets you design rows and columns easily.

✅ Example
html
Copy code
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
</div>
css
Copy code
.container {
  display: grid;
  grid-template-columns: 200px 200px auto;
  grid-template-rows: 100px auto;
  gap: 10px;
}
.item {
  background: lightcoral;
  border: 2px solid black;
}
🎨 Output
Items are arranged in a grid with 3 columns and 2 rows with a 10px gap.

🧩 Unit 3 Recap
Concept	Description
Box Model	Defines structure of content, padding, border, margin
Width/Height	Controls box size
Overflow	Manages content overflow
Outline vs Border	Outline doesn’t occupy space
Display	Defines element behavior (block, inline, etc.)
Positioning	Controls element position
Float & Clear	Aligns content left/right and manages wrapping
Flexbox	1D layout (row/column)
Grid	2D layout (rows & columns)