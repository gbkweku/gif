MODELLE & PAUL — "Before You Make Your Final Decision ❤️"
=========================================================

This folder contains everything needed to put Paul's letter for Modelle online:

  index.html
    The full webpage (HTML, CSS, and JavaScript all in one file).

  assets/aistudio/Gyakie-Rent-Free_d43738b5.mp3
    The background song ("Gyakie — Rent Free"). It starts playing as soon as
    Modelle taps the envelope or "Open my letter", with a Mute/Play button at
    the top right.


HOW TO PUT IT ONLINE (NETLIFY DROP)
-----------------------------------
1. Go to https://app.netlify.com/drop
2. Drag and drop THIS entire "modelle-site" folder into the box.
3. Netlify will give you a fresh, separate link (it will NOT touch Cindy's site).
4. Copy that link and send it to Modelle!


HOW TO ADD PAUL'S WHATSAPP NUMBER (OPTIONAL)
--------------------------------------------
1. Open index.html in any text editor (Notepad, VS Code, etc.).
2. Search for: whatsappNumber: ""
3. Put Paul's number with country code, digits only, no + or spaces.
   Example (Ghana): whatsappNumber: "233241234567"
4. Save index.html and re-upload this folder to Netlify.

Now when Modelle taps "Let's talk soon ❤️" or "I need a little time",
WhatsApp will open directly to Paul's chat with her message ready to send.


HOW TO CHANGE THE MESSAGE, NAMES, OR SONG
-----------------------------------------
In index.html, scroll to `const LETTER_CONFIG = { ... }` to edit the title,
recipient name, sender name, message, promises, closing line, or song title.
