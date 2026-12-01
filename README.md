# 🎉 GIF Gala — Interactive Event Invite

A vibrant, responsive event invitation for a GIF and meme-themed celebration. Guests can RSVP, send a message when attending, and watch the guest wall update in real time with Firebase Realtime Database.

## 🌟 Features

- Interactive RSVP form
- Conditional guest-message field
- Personalized attendance confirmation
- Dynamic GIF background for each RSVP response
- Live guest wall powered by Firebase Realtime Database
- Responsive gala-inspired design
- Mobile-friendly layout

## 🛠️ Built With

- HTML5
- CSS3
- JavaScript (ES6)
- Firebase Realtime Database
- Firebase Hosting

## 📂 Project Structure

```text
GifGala-Interactive_Event_Invite/
├── Add firebase project/
│   ├── index.html       # GIF Gala event page
│   ├── style.css        # Responsive page styles
│   ├── script.js        # RSVP and Firebase logic
│   └── prompts.md       # Original implementation prompt
├── firebase.json        # Firebase Hosting configuration
├── DEPLOYMENT.md        # Firebase deployment instructions
├── index.html           # Starter Firebase demo
├── index.js             # Starter demo database script
├── style.css            # Starter demo styles
└── README.md
```

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/AnkithaShanubhogh/GifGala-Interactive_Event_Invite.git
cd GifGala-Interactive_Event_Invite
```

### 2. Start a local server

```bash
python -m http.server 8000
```

### 3. Open the website

Visit:

```text
http://localhost:8000/Add%20firebase%20project/
```

## 🔥 Firebase Setup

The deployed invitation uses Firebase Realtime Database. Configure your own Firebase project before using the guest wall.

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Open **Build → Realtime Database** and create a database.
3. Copy the database URL.
4. Replace the `databaseURL` value in `Add firebase project/script.js`:

```javascript
const appSettings = {
  databaseURL: "https://YOUR-PROJECT-ID-default-rtdb.firebaseio.com/"
};

const app = initializeApp(appSettings);
const database = getDatabase(app);
```

Attending guests submit their message to the `messages` node:

```text
messages/
├── <generated-id>/
├── <generated-id>/
└── <generated-id>/
```

When a message is added or removed, `onValue()` refreshes the guest wall automatically.

> ⚠️ **Security:** Keep database credentials and service-account private keys out of source files. Use Firebase Security Rules to restrict access and validate public submissions. Never share service-account JSON files or private credentials.

## 🌐 Firebase Hosting Deployment

This repository includes Firebase Hosting configuration for the `Add firebase project/` directory.

Install the Firebase CLI and sign in:

```bash
npm install -g firebase-tools
firebase login
```

Select a Firebase project:

```bash
firebase use --add
```

Deploy:

```bash
firebase deploy --only hosting
```

See [DEPLOYMENT.md](DEPLOYMENT.md) for additional deployment details.

## 💡 How It Works

1. The guest chooses whether they are attending.
2. Selecting **Yes** reveals the message field.
3. Submitting the form saves the message only when attendance is `yes`.
4. Firebase notifies the page whenever database messages change.
5. The guest wall displays the latest messages as list items.
6. A personalized confirmation and themed GIF background appear after submission.

## 🤝 Contributing

Contributions are welcome.

```bash
git checkout -b feature/your-feature
# Make your changes
git add .
git commit -m "Add your feature"
git push origin feature/your-feature
```

Then open a pull request.

## 📄 License

No license has been specified. Add a `LICENSE` file if you want to define how others may reuse or modify this project.

## 👩‍💻 Author

**Ankitha Shanubhogh**

- GitHub: [@AnkithaShanubhogh](https://github.com/AnkithaShanubhogh)
