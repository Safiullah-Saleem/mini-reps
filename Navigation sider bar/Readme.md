## **HTML — Line-by-Line Explanation**

```html
<!DOCTYPE html>
```

- Declares that this file uses **HTML5**.
- Without this, browsers might switch to _quirks mode_ and interpret code differently.

```html
<html lang="en"></html>
```

- Starts the HTML document.
- `lang="en"` tells browsers, screen readers, and search engines that the page language is **English**.

```html
<head></head>
```

- This section contains **meta information** and **resources** for the page (not visible content).

```html
<meta charset="UTF-8" />
```

- Sets the character encoding to **UTF-8**.
- This ensures your page can display almost all characters and symbols (e.g., emojis ✅).

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

- Makes the layout responsive on mobile.
- `width=device-width` → sets width equal to the device’s screen width.
- `initial-scale=1.0` → sets the default zoom level.

```html
<title>Task Manager Dashboard</title>
```

- Title of the page (shows in the browser tab).

```html
<link rel="stylesheet" href="style.css" />
```

- Connects the **CSS file** so styles apply to the HTML.

```html
</head>
```

- Ends the head section.

```html
<body></body>
```

- Starts the visible part of the webpage.

---

### **Navbar Section**

```html
<!-- Navbar -->
<nav class="navbar"></nav>
```

- `<nav>` → semantic HTML element for navigation.
- `class="navbar"` → so we can style it in CSS.

```html
<div class="logo">TaskManager</div>
```

- A container for the site’s **logo** or name.

```html
<ul class="nav-links"></ul>
```

- Unordered list of navigation links.
- `class="nav-links"` → will help us style it as horizontal.

```html
<li><a href="#">Home</a></li>
<li><a href="#">Tasks</a></li>
<li><a href="#">Settings</a></li>
```

- `<li>` → list item.
- `<a href="#">` → clickable link (currently just a placeholder).

```html
  </ul>
</nav>
```

- Closes the navbar.

---

### **Sidebar Section**

```html
<!-- Sidebar -->
<aside class="sidebar"></aside>
```

- `<aside>` → semantic element for content related to the main content (here, navigation menu).
- `class="sidebar"` for styling.

```html
<ul>
  <li><a href="#">📋 My Tasks</a></li>
  <li><a href="#">✅ Completed</a></li>
  <li><a href="#">⚙️ Settings</a></li>
</ul>
```

- Another unordered list with menu items, including **emojis** for icons.

```html
</aside>
```

- Ends the sidebar.

---

### **Main Content**

```html
<!-- Main Content -->
<main class="content">
  <h1>Welcome to Task Manager</h1>
  <p>Select a menu item to get started.</p>
</main>
```

- `<main>` → holds the main content of the page.
- `class="content"` for styling.
- Contains a heading and paragraph.

```html
</body>
</html>
```

- Closes the body and HTML document.

---

## **CSS — Line-by-Line Explanation**

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  display: flex;
}
```

- `margin: 0;` → removes default browser margin.
- `font-family` → sets the text style.
- `display: flex;` → arranges main layout items (sidebar + content) in a row.

---

### Navbar Styles

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: #1e293b;
  color: white;
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

- `position: fixed;` → navbar stays visible when scrolling.
- `top, left, right: 0;` → sticks to top edge across the full width.
- `background` → dark blue-gray background.
- `color: white;` → text color.
- `padding: 10px 20px;` → spacing inside navbar.
- `display: flex;` → makes items align horizontally.
- `justify-content: space-between;` → pushes logo left, links right.
- `align-items: center;` → centers vertically.

---

### Navbar Links

```css
.nav-links {
  list-style: none;
  display: flex;
  gap: 20px;
}
```

- `list-style: none;` → removes bullets from list.
- `display: flex;` → makes links appear in a row.
- `gap: 20px;` → adds equal space between items.

```css
.nav-links a {
  color: white;
  text-decoration: none;
}
```

- Makes links white and removes underline.

```css
.nav-links a:hover {
  text-decoration: underline;
}
```

- Adds underline on hover for feedback.

---

### Sidebar Styles

```css
.sidebar {
  width: 200px;
  background: #334155;
  color: white;
  height: 100vh;
  padding-top: 60px; /* space for navbar */
  position: fixed;
  top: 0;
}
```

- `width` → sets fixed sidebar width.
- `background` → dark color.
- `height: 100vh;` → full vertical height of viewport.
- `padding-top: 60px;` → pushes content down to avoid overlapping navbar.
- `position: fixed; top: 0;` → stays fixed while scrolling.

---

```css
.sidebar ul {
  list-style: none;
  padding: 0;
}
```

- Removes bullets and default padding.

```css
.sidebar ul li {
  padding: 15px;
}
```

- Adds space around menu items.

```css
.sidebar ul li a {
  color: white;
  text-decoration: none;
}
```

- Makes links white and removes underline.

```css
.sidebar ul li:hover {
  background: #475569;
}
```

- Changes background color on hover.

---

### Main Content Styles

```css
.content {
  margin-left: 200px;
  padding: 80px 20px;
  flex: 1;
}
```

- `margin-left: 200px;` → leaves space for sidebar.
- `padding: 80px 20px;` → space inside the content area (top padding accounts for navbar).
- `flex: 1;` → makes content take all remaining space.

---
