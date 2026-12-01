# 🎉 GIF Gala – Interactive Event Invitation

[![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/products/realtime-database)

A colorful, responsive event invitation for the **GIF Gala** — a creative celebration of memes and internet culture. Guests can submit an RSVP, respond with a personal message, receive visual confirmation, and view messages saved in Firebase Realtime Database.

> **Event date:** February 21, 2027  
> **Theme:** Dress up as your favorite GIF or meme!

## 📸 Screenshot

> Add a screenshot of the running website at `screenshot.png` in the repository root.

![GIF Gala website preview](screenshot.png)

## ✨ Features

- 🎭 Interactive RSVP form
- ✅ Attending or unable-to-attend response options
- 💬 Conditional guest message field
- 🔥 Firebase Realtime Database integration
- 📝 Live guest-message wall
- 🎊 Dynamic GIF backgrounds after RSVP submission
- 📱 Responsive layout for desktop and mobile
- 🎨 Purple, pink, and gold gala-inspired design

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and RSVP form |
| CSS3 | Styling, layout, animations, and responsiveness |
| JavaScript | Form interactions and Firebase operations |
| Firebase Realtime Database | Store and retrieve guest messages |

## 📂 Project Structure

```text
GifGala-Interactive_Event_Invite/
├── Add firebase project/
│   ├── index.html       # Main GIF Gala invitation page
│   ├── style.css        # Complete responsive styling
│   ├── script.js        # RSVP logic and Firebase integration
│   └── prompts.md       # Original Firebase implementation prompt
├── index.html           # Starter Firebase demo
├── index.js             # Starter Firebase database script
├── style.css            # Starter page styling
├── README.md
└── screenshot.png       # Website preview (add this file)
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AnkithaShanubhogh/GifGala-Interactive_Event_Invite.git
cd GifGala-Interactive_Event_Invite
```

### 2. Open the website

Open `Add firebase project/index.html` in your browser, or serve the project locally:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/Add%20firebase%20project/
```

## 🔥 Firebase Setup

The live implementation is in `Add firebase project/script.js`.

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Open **Realtime Database** and create a database.
3. Under **Realtime Database Rules**, configure access appropriate for development or production.
4. Copy your Realtime Database URL.
5. Replace the existing `databaseURL` in `script.js`:

```javascript
const appSettings = {
  databaseURL: "https://YOUR-PROJECT-ID-default-rtdb.firebaseio.com/"
};

const app = initializeApp(appSettings);
const database = getDatabase(app);
```

The guest-wall data is stored under the `messages` node:

```text
messages/
├── <generated-id>/
├── <generated-id>/
└── <generated-id>/
```

> **Security note:** The example database URL is project-specific. Never share private service-account credentials. For a public website, use Firebase Security Rules and validation to control who can read or write data.

## 💡 How It Works

1. The guest chooses whether they can attend.
2. If attending, a message box appears.
3. Submitting the form saves the message under `messages` in Firebase.
4. `onValue()` listens for database updates and refreshes the guest wall automatically.
5. The page also displays a personalized confirmation message and themed GIF background.

## 🖼️ Adding the Screenshot

1. Open the project in a browser.
2. Capture the full page or main invitation view.
3. Save it as `screenshot.png` in the repository root.
4. Commit and push it:

```bash
git add screenshot.png
git commit -m "Add README screenshot"
git push
```

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Commit your changes.
4. Push to your branch.
5. Open a pull request.

## 📄 License

This project is currently shared without a dedicated license. Add a `LICENSE` file if you plan to define reuse and distribution terms.

## 👩‍💻 Author

**Ankitha Shanubhogh**

- GitHub: [@AnkithaShanubhogh](https://github.com/AnkithaShanubhogh)
