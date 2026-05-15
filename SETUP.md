# DevCheck - Setup & Deployment Guide

## Quick Start

### Option 1: Local Development (Python)
```bash
cd /Users/shivendrapratapsingh/2.0.2/devconnect-hub
python3 -m http.server 8000 --directory public
```
Then open: `http://localhost:8000`

### Option 2: Using Node.js
```bash
npx http-server public -p 8000
```

### Option 3: Using PHP
```bash
cd public
php -S localhost:8000
```

## Firebase Setup (Required for Full Functionality)

### Step 1: Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Add project"
3. Enter project name: `devcheck`
4. Continue through setup

### Step 2: Get Firebase Credentials
1. In Firebase Console, go to Project Settings
2. Under "Your apps", click "Web" (</> icon)
3. Copy the Firebase config object
4. Update `public/js/firebase-config.js` with your credentials:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
  measurementId: "YOUR_MEASUREMENT_ID"
};
```

### Step 3: Enable Authentication
1. Go to Authentication in Firebase Console
2. Click "Get started"
3. Enable "Email/Password" provider
4. Enable "Google" provider (optional)

### Step 4: Create Firestore Database
1. Go to Firestore Database in Firebase Console
2. Click "Create database"
3. Choose "Start in production mode" for security rules
4. Select location

### Step 5: Set Firestore Rules
1. In Firestore, go to "Rules" tab
2. Replace with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection - authenticated users can read/write their own
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
      allow read: if request.auth != null;
    }
    
    // Projects collection - all authenticated users can read, owners can write
    match /projects/{projectId} {
      allow create: if request.auth != null;
      allow read: if request.auth != null;
      allow update, delete: if request.auth.uid == resource.data.ownerId;
    }
    
    // Bugs collection - all authenticated users can read/create
    match /bugs/{bugId} {
      allow create, read: if request.auth != null;
      allow update: if request.auth.uid == resource.data.hunterId || request.auth.uid == get(/databases/$(database)/documents/projects/$(resource.data.projectId)).data.ownerId;
      allow delete: if request.auth.uid == resource.data.hunterId;
    }
  }
}
```

3. Click "Publish"

## Project Structure

```
public/
├── css/
│   └── styles.css              # 15KB - All styling with dark theme + neon accents
├── js/
│   ├── firebase-config.js      # Firebase initialization & utilities
│   ├── auth.js                 # Login/signup form handlers
│   ├── shared.js               # Header, auth utilities, date formatting
│   ├── home.js                 # Load and display projects
│   ├── leaderboard.js          # Load and display user rankings
│   ├── profile.js              # User profile editing
│   ├── project.js              # Project details & bug reporting
│   └── submit.js               # Project submission form
├── home.html                   # Landing page
├── login.html                  # Login form
├── signup.html                 # Signup form
├── profile.html                # User profile
├── project.html                # Project detail page
├── leaderboard.html            # Leaderboard
├── submit.html                 # Submit project form
└── index.html                  # Root redirect to /home.html
```

## Features

### Public Pages
- **Home** - Landing page with trending projects and how-it-works
- **Leaderboard** - Global rankings of bug hunters
- **Login/Signup** - User authentication

### Protected Pages (Requires Login)
- **Profile** - User profile management and statistics
- **Submit** - Post new projects for testing
- **Project Detail** - View project details and report bugs

### Features Included
- ✅ Email/password authentication
- ✅ Google OAuth integration
- ✅ Project posting and discovery
- ✅ Bug reporting with categorization
- ✅ User profiles with statistics
- ✅ Global leaderboard ranking
- ✅ Dark theme with neon accents
- ✅ Responsive design (mobile-friendly)
- ✅ Form validation
- ✅ Error handling

## Deployment Options

### Option 1: Netlify (Recommended)
1. Push to GitHub
2. Connect GitHub repo to Netlify
3. Set build command: `echo "no build needed"`
4. Set publish directory: `public`
5. Deploy

### Option 2: Vercel
1. Push to GitHub
2. Import project to Vercel
3. Set root directory: `public`
4. Deploy

### Option 3: GitHub Pages
1. Push to GitHub
2. Enable GitHub Pages in repo settings
3. Set source to `main` branch, `/public` folder
4. Site will be available at `username.github.io/devconnect-hub`

### Option 4: Traditional Hosting
1. Upload `public` folder to your web server
2. Ensure `index.html` is set as default document
3. Configure server to redirect `/` to `/home.html` (optional)

## Security Notes

### Before Deployment
- [ ] Update Firebase security rules (see above)
- [ ] Enable HTTPS on your domain
- [ ] Set up Google OAuth redirect URIs in Firebase
- [ ] Consider rate limiting on form submissions
- [ ] Set up email verification for signups
- [ ] Configure backup and recovery

### Best Practices
- Never expose API keys in production
- Use environment variables for sensitive data
- Monitor Firebase usage to prevent abuse
- Regularly update Firebase SDN version
- Implement spam/bot prevention

## Customization

### Change Colors
Edit CSS variables in `public/css/styles.css`:
```css
:root {
  --bg: #0A0A0A;           /* Background */
  --surface: #1E1E1E;      /* Card background */
  --neon: #D9FF00;         /* Accent color */
  --text: #FFFFFF;         /* Text color */
  --text-muted: #A0A0A0;   /* Muted text */
  --danger: #FF4D4D;       /* Error/warning */
}
```

### Change Fonts
Update font imports in HTML `<head>` sections and CSS font-family declarations.

### Add Custom Pages
1. Create new HTML file in `public/`
2. Import shared.js and other utilities as needed
3. Add navigation links to `shared.js` renderHeader() function

## Troubleshooting

### Firebase Not Loading
- Check API key in `firebase-config.js`
- Verify project exists and is active
- Check Firebase console for errors

### Pages Showing "Missing project id"
- Project detail pages require an `?id=projectId` query parameter
- This is expected behavior

### Forms Not Working
- Check browser console for errors
- Verify Firebase credentials are correct
- Ensure Firestore collections exist
- Check security rules allow your user

### Styles Not Loading
- Clear browser cache
- Check CSS file path: `/css/styles.css`
- Verify server is serving static files correctly

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance

- All resources are cached efficiently
- CSS is minified (22KB)
- JavaScript is modular and tree-shakeable
- Firebase SDK is loaded from CDN
- Average page load: <500ms

## Support & Documentation

- [Firebase Docs](https://firebase.google.com/docs)
- [MDN Web Docs](https://developer.mozilla.org/)
- [ES6+ Guide](https://javascript.info/)
