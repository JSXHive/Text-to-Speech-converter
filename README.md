# 🗣️ Text-to-Speech Converter

A simple and interactive **Text-to-Speech (TTS)** web application built using **HTML**, **CSS**, and **JavaScript**.  
This project allows users to convert written text into natural-sounding speech with just one click.

---

## 🌟 Features

- 🎤 Converts typed text to speech instantly  
- 🌈 Clean and responsive UI  
- 🔊 Adjustable voice options (based on browser support)  
- ⚡ Lightweight and fast — runs directly in the browser  
- 💻 No external dependencies or server required  

---

## 🧠 Technologies Used

- **HTML5** – Page structure  
- **CSS3** – Styling and layout  
- **JavaScript (Vanilla)** – Speech synthesis functionality (Web Speech API)

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd Text-to-Speech-converter
   ```

2. **Open the app**

   * Simply open the `index.html` file in your browser.

3. **Use the converter**

   * Type any text into the input area.
   * Click the **Speak** button to hear the speech output.

   ---

## 📁 Project Structure

```
Text-to-Speech-converter/
├── index.html        # Main HTML file
├── style.css         # Styling for the UI
├── script.js         # JavaScript logic for TTS
└── README.md         # Project documentation
```

---

## ⚙️ How It Works

This app uses the **Web Speech API** — specifically the `speechSynthesis` interface — available in most modern browsers.
It takes user input text and converts it into audio speech using built-in system voices.

Example:

```javascript
let utterance = new SpeechSynthesisUtterance("Hello, world!");
speechSynthesis.speak(utterance);
```

---

## 💡 Future Enhancements

* Add voice selection and language options
* Include pitch and speed controls
* Add download option for generated speech
* Support for dark/light mode UI

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

✨ **Developed by Sharvari Karmalkar**
Built with ❤️ using HTML, CSS, and JavaScript.
