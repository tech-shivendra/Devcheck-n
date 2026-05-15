# DevCheck - Community QA Platform

A lightweight community-driven quality assurance platform where developers post their projects and bug hunters earn reputation by breaking them.

## Project Structure

```
public/
├── css/
│   └── styles.css         # Main stylesheet
├── js/
│   ├── auth.js           # Authentication logic
│   ├── firebase-config.js # Firebase configuration
│   ├── home.js           # Home page logic
│   ├── leaderboard.js    # Leaderboard page logic
│   ├── profile.js        # User profile page logic
│   ├── project.js        # Project detail page logic
│   ├── shared.js         # Shared utilities
│   └── submit.js         # Project submission logic
├── home.html             # Home page
├── login.html            # Login page
├── signup.html           # Signup page
├── submit.html           # Project submission page
├── profile.html          # User profile page
├── project.html          # Project detail page
└── leaderboard.html      # Leaderboard page
```

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS variables and flexbox/grid
- **JavaScript (ES6+)** - Vanilla JavaScript with ES modules
- **Firebase** - Backend for authentication and database

## Getting Started

### Local Development

1. Start a local HTTP server in the project directory:
   ```bash
   python3 -m http.server 8000 --directory public
   # or use any other HTTP server
   ```

2. Open your browser to `http://localhost:8000`

3. Navigate to `/home.html` to access the application

### Features

- **User Authentication** - Email/password and Google OAuth sign-in
- **Project Posting** - Users can post projects for testing
- **Bug Reporting** - Community members can file and track bugs
- **Leaderboard** - Global ranking based on points earned
- **User Profiles** - Customizable hunter profiles with statistics

## Styling

The application uses a dark theme with neon accents. CSS variables are defined for easy customization:

- `--bg` - Background color (#0A0A0A)
- `--surface` - Surface color (#1E1E1E)
- `--neon` - Primary accent color (#D9FF00)
- `--text` - Primary text color (#FFFFFF)
- `--text-muted` - Secondary text color (#A0A0A0)

## Firebase Setup

To use the full functionality:

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
2. Update the `firebaseConfig` in `public/js/firebase-config.js` with your credentials
3. Enable Email/Password and Google authentication
4. Create Firestore collections: `users`, `projects`, `bugs`

## License

MIT
