## 📘 4.1 Transitions

### 🧠 Definition
**Transitions** let you smoothly change CSS property values over time.  
They make interactions (like hover effects) more fluid and appealing.

---

### ⚙️ Syntax
```css
selector {
  transition: property duration timing-function delay;
}
Property	Description
property	The CSS property to animate (e.g., color)
duration	How long the transition lasts (e.g., 2s)
timing-function	Speed pattern (ease, linear, ease-in, etc.)
delay	Time to wait before starting

✅ Example
html
Copy code
<!DOCTYPE html>
<html>
<head>
<style>
button {
  background-color: lightblue;
  border: none;
  padding: 10px 20px;
  transition: background-color 0.5s ease, transform 0.5s ease;
}
button:hover {
  background-color: orange;
  transform: scale(1.2);
}
</style>
</head>
<body>
  <button>Hover Me</button>
</body>
</html>
🎨 Output
When hovering:

Button changes to orange smoothly.

Button grows slightly larger.

📘 4.2 Transforms
🧠 Definition
Transforms allow elements to be moved, rotated, scaled, or skewed in 2D or 3D space.

⚙️ Common Functions
Function	Description
translate(x, y)	Moves an element
rotate(deg)	Rotates element by degrees
scale(x, y)	Resizes element
skew(x, y)	Tilts element
matrix()	Combines multiple transformations

✅ Example
css
Copy code
.box {
  width: 100px;
  height: 100px;
  background: green;
  transform: rotate(45deg) scale(1.2);
}
🎨 Output
A green box rotated 45° and enlarged by 20%.

📘 4.3 Animations
🧠 Definition
CSS animations allow multiple transitions and complex movements using keyframes.
They’re ideal for continuous or repeating effects.

⚙️ Syntax
css
Copy code
@keyframes animationName {
  0%   { property: value; }
  50%  { property: value; }
  100% { property: value; }
}

selector {
  animation: animationName duration timing-function delay iteration-count direction;
}
✅ Example
html
Copy code
<!DOCTYPE html>
<html>
<head>
<style>
.box {
  width: 100px;
  height: 100px;
  background: red;
  animation: moveBox 3s infinite alternate;
}
@keyframes moveBox {
  0%   { transform: translateX(0); }
  100% { transform: translateX(300px); }
}
</style>
</head>
<body>
  <div class="box"></div>
</body>
</html>
🎨 Output
The red box slides right and left repeatedly.

💡 Animation Properties
Property	Description
animation-name	Name of the keyframes
animation-duration	Time for one cycle
animation-delay	Wait before starting
animation-iteration-count	How many times it repeats (infinite)
animation-direction	Normal, reverse, alternate
animation-timing-function	Speed curve (ease, linear)

📘 4.4 Filters
🧠 Definition
CSS filters add visual effects like blur, brightness, or grayscale to images or elements.

⚙️ Common Filters
Function	Effect
blur(px)	Adds blur
brightness(%)	Adjusts lightness
contrast(%)	Adjusts contrast
grayscale(%)	Converts to black & white
sepia(%)	Adds vintage tone

✅ Example
html
Copy code
<img src="flower.jpg" alt="Flower" style="filter: grayscale(100%) blur(2px);">
🎨 Output
The image appears black & white and slightly blurred.

📘 4.5 CSS Variables (Custom Properties)
🧠 Definition
CSS variables (custom properties) store reusable values, making styling consistent and easier to maintain.

⚙️ Syntax
css
Copy code
:root {
  --main-color: purple;
  --padding-size: 15px;
}
div {
  color: var(--main-color);
  padding: var(--padding-size);
}
🎨 Output
All <div> elements have purple text and 15px padding.

💡 Tip: :root defines global variables accessible throughout your CSS.

📘 4.6 CSS Functions
🧠 Definition
CSS includes mathematical functions to make layouts and typography more responsive and dynamic.

⚙️ Common Functions
Function	Description
calc()	Performs math (e.g., width: calc(100% - 50px))
min() / max()	Picks minimum or maximum values
clamp()	Restricts a value between min and max

✅ Example
css
Copy code
div {
  width: calc(100% - 50px);
  font-size: clamp(16px, 2vw, 24px);
}
🎨 Output
Box width adjusts to screen size.

Font size grows/shrinks responsively between 16px and 24px.

📘 4.7 Combining Effects Example
✅ Example
html
Copy code
<!DOCTYPE html>
<html>
<head>
<style>
.button {
  --main-color: #ff6600;
  background-color: var(--main-color);
  color: white;
  border: none;
  padding: 15px 30px;
  cursor: pointer;
  transition: transform 0.3s ease, background 0.3s ease;
}
.button:hover {
  background: #ff3300;
  transform: scale(1.1) rotate(-3deg);
  filter: brightness(120%);
}
</style>
</head>
<body>
  <button class="button">Hover Effect</button>
</body>
</html>
🎨 Output
When hovered:

Button brightens to a deeper orange

Slightly rotates and enlarges

Changes color smoothly using transition + transform + filter

🧩 Unit 4 Recap
Concept	Description
Transitions	Smooth property changes over time
Transforms	Move, rotate, scale, or skew elements
Animations	Multi-step motion using @keyframes
Filters	Add visual effects (blur, brightness, grayscale)
Variables	Reusable styling values using --var()
Functions	Dynamic layouts using calc(), clamp(), etc.