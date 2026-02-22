# JavaScript Show/Hide Password Toggle

A lightweight web application that allows users to toggle the visibility of a password field using a checkbox. This project highlights the use of JavaScript **DOM Manipulation** and **Event Listeners**.

## 🚀 Features
- **Real-time Toggle:** Instantly switch between `password` and `text` input types.
- **Event Handling:** Uses the `change` event for efficient interaction.
- **Clean Code:** Written in pure Vanilla JavaScript (no libraries required).

## 🛠️ Technologies Used
- **HTML5:** Structure of the input fields.
- **JavaScript (ES6):** Logic to handle the toggle functionality.

## 📖 How it Works
The script listens for a `change` event on the checkbox. When checked, it switches the `password` input's type attribute to `text`. When unchecked, it reverts it back to `password`.

```javascript
checkbox.addEventListener("change", () => {
    password.type = checkbox.checked ? "text" : "password";
});