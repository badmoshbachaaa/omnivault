OMNIVAULT - SIMPLE GITHUB PAGES + FIRESTORE
===========================================

This package keeps the original HTML app and its existing Redox/Reacher login.
It does NOT add Firebase Authentication, Firebase UIDs, or Firebase Storage.
The HTML already connects to Firestore project: omnivault-6a499.

1) ASSETS
Copy your original asset folders/files into this package, keeping names and paths:
- images/  (all image files, including images/portraits/)
- sounds/  (core_ready.mp3, omnitrix_calibrated.mp3, omnitrix_transform.mp3)
The uploaded HTML file did not include these binary assets, so they must be added
from your original files. Keep filenames unchanged.

2) FIRESTORE
In Firebase Console for project omnivault-6a499:
- Open Firestore Database.
- If the database has not been created, create it.
- Open the Rules tab.
- Publish the contents of firestore.rules from this package.

IMPORTANT SECURITY NOTE:
The original app's Redox/Reacher passcode screen is an in-page login, not server-side
Firebase authentication. To sync without Firebase UIDs, these Firestore rules allow
public read/write access to the app's report and config documents. This means the
passcode screen does NOT protect the Firestore data from someone who knows the
Firebase project details. Do not store private or sensitive information in this app.

3) GITHUB PAGES
- Create/open your GitHub repository.
- Upload index.html, firestore.rules, README-SETUP.txt, and the images/, sounds/,
  portraits/ folders with their actual files.
- In repository Settings > Pages, choose Deploy from a branch.
- Select branch main and folder /(root), then Save.
- Open the published GitHub Pages URL after deployment.

4) TEST SYNC
- Open the published URL on both laptops.
- Sign in using the existing Redox/Reacher login.
- Save a test report on one laptop and check whether it appears on the other.

No Firebase UID, Firebase Auth account, Storage bucket, or billing setup is required
for this simple Firestore-only version.
