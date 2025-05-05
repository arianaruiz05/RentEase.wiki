# Purpose:
The purpose of this document is to detail the configuration and usage of key backend services integrated into the app to support authentication, data storage, security, and analytics. The app relies on Firebase and Google services to manage user accounts, secure user data, and collect metrics that inform performance and user engagement. This ensures the app is scalable, secure, and provides insight into how users interact with its features.
# Authentication. 
We implemented Google Sign-In and regular email/password authentication using Firebase Authentication. Users can register and log in either with their Google account or by creating an account with their email and password. No additional custom rules or third-party integrations beyond Firebase’s default behavior were used for authentication. Authentication status is checked to manage access to user-specific data across the app.
# Database Security. 
We used Firebase Firestore as the database, with security rules applied to control access:

`rules_version = '2';`
`service firebase.storage {`
  `match /b/{bucket}/o {`
    `match /{allPaths=**} {`
      `allow read, write: if false;`
    `}`
    `match /users/{userId}/{allPaths=**} {`
      `allow read: if true;`
      `allow write: if request.auth.uid == userId;`
    `}`
  `}`
`}`

These rules restrict general access to deny all read and write requests by default, except for specific user files under /users/{userId}/, where reads are allowed publicly, but writes are only allowed if the user is authenticated and writing to their own user folder.

However, due to issues integrating FlutterFlow with Firebase Storage during development, we temporarily opened up full read and write access to storage to allow proper functionality. This was a necessary workaround while troubleshooting connection problems and will need to be secured properly before production.
# Metrics/Analytics.  
We integrated Firebase Analytics (Google Analytics for Firebase) to track app usage and user engagement. Metrics collected include key events such as:

User sign-in and sign-out events
Screen views across different sections of the app
Button taps for login and account creation
Property listings views and interactions
screen_view is the most frequent event with 967 occurrences across 97 users.
SIGN_OUT, ACCOUNT_LOGIN_SIGNUP_loginButton_ON_TAP, and loginButton_auth each show consistent user activity (~50% of users performing these actions).
We track backend calls and page state updates to monitor performance and app health.
All metrics are automatically collected and can be viewed within the Firebase Console under the Analytics > Events section.
No additional third-party metrics tools were integrated; all insights rely on Firebase’s native analytics suite.