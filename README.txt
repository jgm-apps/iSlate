THINKING BOARD — web version
============================

Files in this folder
  index.html             the app
  sw.js                  lets the app work offline after the first visit
  manifest.webmanifest   lets Chrome/Edge install it as an app
  icon.svg, icon-192.png, icon-512.png   app icons

Put it online for free with GitHub Pages
  1. Make a free account at https://github.com and sign in.
  2. Click "+" (top right) > New repository. Name it: thinking-board
     Choose Public, then click "Create repository".
  3. On the new page click "uploading an existing file".
     Drag ALL the files from this folder into the box, then click "Commit changes".
  4. Go to Settings > Pages. Under "Branch" choose "main" and "/ (root)", click Save.
  5. Wait 1–2 minutes. Your app is at:
        https://YOUR-GITHUB-NAME.github.io/thinking-board/

Install it on your laptop
  Open that address in Chrome or Edge and click the Install icon in the address bar
  (or menu > "Install iSLATE"). After the first visit it also works offline.

Add it to Google Sites
  - As a button/link: Insert > Button, paste your GitHub Pages address.
  - As a page: Pages > + > Full page embed > By URL, paste the address.
    (Inside Google Sites some features may be limited by the site frame — for
    example full screen, microphone and saving files. Use "Open in new window"
    for those.)

Notes
  - Your work is saved in the browser on each device. Use Save > Download session /
    Upload session to move work between devices or versions.
  - From Google Slides, choose File > Download > Microsoft PowerPoint (or PDF)
    and open that file in iSLATE.
  - Voice control needs an internet connection.


LIVE CLASS (students join on their own devices)
- Open the board from your GitHub Pages address (not the downloaded file), with internet.
- Click "Live class" > Start live class. Show the join screen: students scan the QR code or open the link and type the code.
- Let each student in from the People tab. Keep your tab open during the lesson - your laptop connects everyone.
- Questions tab: add true/false, multiple choice, fill in the blank, drag and drop, draw, picture or voice questions.
- On a question slide, click "Responses" to see answers, give +1 points, delete answers, hide names and show answers to the class.
- Answers are kept only while the class is running; points go into your Scores and participation records.
- Some strict school Wi-Fi networks block these direct connections - try it once at school before the lesson.

POLLS AND SURVEYS
- Live class > Questions: "Add a poll", "Add a rating" (1-3 up to 1-10 scale) or "Add an open question" (word cloud).
- Tick "Anonymous" so names are never recorded. Several poll slides in a row make a survey.

VOICE CONTROL ("next" / "back") ON GITHUB
- Use Google Chrome or Microsoft Edge (Firefox and Brave don't support it). The page must be the https GitHub address, with internet.
- The first time, click Voice and choose Allow for the microphone. If you clicked Block: lock icon in the address bar > Site settings > Microphone > Allow, then reload.
- While it listens, the hint at the top shows "Heard: ..." so you can see what it understood.

NOISE SENSOR
- Click Noise once: the board asks for the microphone, then listens. A small "Noise sensor" box shows the live level.
- Click "Set from room" while the class works at a normal voice: the board measures for 3 seconds and sets the limit just above it. You can also move "Too loud above" by hand (watch the "Now" number).
- The noise sensor works in the GitHub version, not inside Claude (Claude's page viewer blocks the microphone).
- Move "Too loud above" to set the limit. If the class stays above it for about 1.5 seconds, the "Voices down, please" reminder appears with the bell.
- When the room has been quiet for a few seconds, the reminder closes by itself. Click Noise again (or Stop listening) to turn it off.
- Nothing is recorded or sent anywhere - it only measures loudness.

MICROPHONE CHECK
- If the noise sensor or voice control doesn't work: Save > "Check microphone & voice" (or the Check button in the Noise sensor box). Run it, then "Copy results" and send them to Claude.
- Always open the GitHub address directly in Chrome or Edge - not inside Google Sites or another page.

PHONES JOINING A LIVE CLASS
- Students scan the QR code on the join screen with the phone camera.
- Best: phones and your laptop on the same Wi-Fi. If a phone keeps saying "connecting", switch that phone to mobile data (or the other way round).

SHORTER JOIN LINKS
  iSLATE join links look like:  yourname.github.io/islate/?j=K7M2QP
  Students can also open your address and type the code on the join screen
  (the welcome screen has "I'm a student - join a class").

  Even shorter, free:  rename your GitHub repository to  yourname.github.io
    (Settings > General > Repository name). Your address becomes
    https://yourname.github.io/  and links become  yourname.github.io/?j=K7M2QP

  Your own short address (about $10-15 a year):
    1. Buy a domain, e.g. islate.app or joinislate.com (Namecheap, Porkbun,
       Cloudflare, etc.).
    2. In your GitHub repository: Settings > Pages > Custom domain - type the
       domain and Save. Tick "Enforce HTTPS" when it appears.
    3. At the domain seller, add the DNS records GitHub shows you
       (4 "A" records for the bare domain, or a "CNAME" to yourname.github.io).
    4. Open iSLATE from the new address. Join links then look like
       islate.app/?j=K7M2QP  automatically.
