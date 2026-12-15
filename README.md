![Session 09 – Facebook Login Page Layout](banner.jpg)

# Session 09 – Facebook Login Page Layout

**Rebuilding the Facebook sign-in screen with plain HTML and CSS, using floats.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-09/](https://gaber111.github.io/Session-09/)

## 📖 1. Project Overview

This session was about laying out a real screen without any framework: take the Facebook login page and rebuild it with pure HTML and CSS.

The page has a blue header with the logo, a left block holding the tagline and the logo image, and a right block holding the login form (email, password, a login button, a forgotten-password link and a create-account button). The two blocks sit side by side, which in this session is done the classic way: `float` plus a clearing element.

## 📁 2. Project Structure

```text
📦 Session-09
 ┣ 📜 NOTES.pdf
 ┣ 📜 OUTPUT.pdf
 ┣ 📜 index.html
 ┣ 📂 css/
 ┃ ┗ 📜 Style.css
 ┣ 📂 img/
 ┃ ┗ 📜 4lCu2zih0ca.svg
```

### File Description

| File / Folder | Description |
| --- | --- |
| `NOTES.pdf` | Written notes for the session. |
| `OUTPUT.pdf` | Rendered output of the page. |
| `index.html` | Page markup. |
| `css/` | Stylesheets. |
| `img/` | Images used by the page. |

## 🛠️ 3. Concepts Used

### 3.1 Float layout

The two halves of the page are placed next to each other with `float`. The left block floats left and the right block floats right, each with its own width, so they share the row without Flexbox or Grid.

| Tag / Property | Description |
| --- | --- |
| `float` | Moves the element to the left or right and lets the following content wrap around it. |
| `width` | Gives each floated block a fixed share of the page. |
| `margin` | Adds the space between the two blocks. |

```css
.left-side {
    float: left;
}
```

### 3.2 Clearing the floats

A floated element is taken out of the normal flow, so the parent can collapse around it. The page ends with a small clearing element that pushes the parent back down to contain both columns.

| Tag / Property | Description |
| --- | --- |
| `clear` | Stops the element from sitting beside a float, so it starts below it. |
| `.clear` | The helper class that carries `clear: both`. |

```css
.clear {
    clear: both;
}
```

### 3.3 The login form

The form is plain HTML: two inputs and the buttons, styled only with padding, borders and radius. No JavaScript is involved, so nothing is validated or submitted anywhere.

| Tag / Property | Description |
| --- | --- |
| `<form>` | Wraps the login fields. |
| `<input>` | The email and password fields. |
| `border-radius` | Rounds the corners of the fields and buttons. |

```html
<div class="right-side">
            <form>
                <input type="text" name="email" placeholder="Email address or phone number">
                <br>
                <input type="password" name="pass" placeholder="Password">
                <br>
                <input type="submit" value="Log in">
                <br>
                <a href="#">Forgotten Password</a>
                <hr>
                <a href="#">Create new account</a>
            </form>
        </div>
```

### 3.4 Typography and colour

The blue brand colour and the type scale are set once in CSS and reused, which keeps the two halves of the page looking like one screen.

| Tag / Property | Description |
| --- | --- |
| `font-family` | One type stack for the whole page. |
| `background-color` | The blue header and the button fills. |
| `letter-spacing` | Small tracking on the headings. |

```css
.left-side p {
    margin-left: 29px;
    font-size: 18px;
    font-family: sans-serif;
    line-height: 1.5;
    letter-spacing: 1px;
}
```

## ✅ 4. What I Learned

- How `float` actually behaves, and why the parent needs clearing afterwards.
- That a two-column layout is possible without Flexbox, and what it costs.
- Styling form controls from scratch: padding, border, radius.
- Keeping one colour and one type scale across a page.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure |
| CSS3 | Styling and float layout |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | ![Mobile](mobile.jpg) |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
