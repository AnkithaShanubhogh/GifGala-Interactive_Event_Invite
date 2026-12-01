# Deploy GIF Gala with Firebase Hosting

Firebase Hosting is configured to publish the existing `Add firebase project/` folder, including its `index.html`, `style.css`, and `script.js`.

## Deploy

1. Install the Firebase CLI and sign in:

   ```bash
   npm install -g firebase-tools
   firebase login
   ```

2. From the repository root, select the Firebase project that owns the Realtime Database URL configured in `Add firebase project/script.js`:

   ```bash
   firebase use --add
   ```

   Choose the matching project in the prompt and set an alias (for example, `default`). This creates a local `.firebaserc` file; don't commit it if you don't want to pin deployments to that project.

3. Deploy the site:

   ```bash
   firebase deploy --only hosting
   ```

Firebase CLI prints the Hosting URL after a successful deploy. The repository changes configure Hosting but cannot deploy to your Firebase account without your authenticated Firebase CLI session and project access.

## Before launch

- Confirm the selected Firebase project is the one intended for this website.
- Configure Realtime Database rules and test RSVP submission and guest-message reads. The Hosting deployment does not configure database access rules.
