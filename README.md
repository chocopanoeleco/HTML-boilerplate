HTML Boilerplate
## 📄 Files Explanation

### 1. `index.html`
- This is the **main file** of the project.
- It contains the basic structure of the webpage (header, content, footer).
- Other files like CSS and JavaScript are linked here.

### 2. `style.css`
- This file contains the **design of the page**.
- It defines colors, fonts, layout, and button styles.
- You can change it to customize the look of the project.

### 3. `script.js` (optional)
- This file adds **interactivity** to the webpage.
- Example: showing an alert when clicking a button.
- If you don’t need JavaScript, you can ignore this file.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the folder in your code editor (e.g., VS Code).
3. Open `index.html` in your browser (double-click it or use Live Server).
4. Customize `style.css` and `script.js` as you like.

---

## 🛠️ Example

When you click the button on the page, JavaScript will show an alert:

```javascript
document.getElementById("btn").addEventListener("click", () => {
  alert("JavaScript is working!");
});
