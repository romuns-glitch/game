README - English Learning Game Package

Contents:
- main_menu.html  (launcher)
- quiz_50.html    (50-question quiz)
- listening.html  (listening practice with Web Speech API)
- vocab.html      (illustrated vocabulary, click to hear)
- dragdrop.html   (drag & drop matching)
- wordsearch.html (word search)
- unscramble.html (unscramble)
- crossword.html  (mini crossword)
- manifest.json   (PWA manifest)
- service-worker.js (optional)
- README.txt

Instructions to use:
1. Unzip the package and open main_menu.html in Chrome or Edge.
2. For listening and speech features, use Chrome/Edge on desktop or Android.
3. To make an Android APK:
   - Option A (quick): Use PWABuilder (https://www.pwabuilder.com/) and upload main_menu.html or the site folder.
   - Option B (developer): Use Capacitor or Cordova. Create a Webview app and copy the files into the www/ folder, then build using Android Studio.
4. If you want, I can give a step-by-step guide to generate the APK using PWABuilder and produce keystore instructions.

Notes:
- Audio uses the browser's SpeechSynthesis (no external audio files).
- Illustrations are inline SVGs (cartoon style).
- Crossword/puzzles are simple and editable.

