Welcome to the Audio-Visualizer wiki!

This Audio Visualizer (AV) is aimed to be a web based application that is accessed via localhost. 
This page will go through a step-by-step guide on how to open, use and edit the AV (Audio Visualizer). 

!!! Prerequisites
 XAMPP is installed (download here if not).

 Your project files (HTML, CSS, JS, audio files, etc.) are ready in a local folder.

1. Start XAMPP Control Panel
Open XAMPP Control Panel.

Click Start next to:
Apache (required to serve your project)
(Optional) MySQL – only needed if your project interacts with a database.

2. Locate the htdocs Folder
Navigate to the XAMPP installation directory:
Example: C:\xampp\htdocs (on Windows)
This is the root directory for all localhost web content.

3. Place Your Project in htdocs
Create a new folder inside htdocs, e.g.:
C:\xampp\htdocs\visualizer
Move all your project files into this folder:

visualizer/
├── main/
├── └── botteda.html
├── └── bottedb.css
├── └── bottedc.js
└── pls/
    └── *.mp3

All files in this repository look like this: 
botteda.html
bottedb.css
bottedc.js
audio/ (.mp3 music files)

4. Modify Script Paths if Needed
Ensure your index.html correctly links to:
<link rel="stylesheet" href="style.css">
<script src="script.js" defer></script>

If you reference audio files:
const playlist = [
  "audio/song1.mp3",
  "audio/song2.mp3"
];

5. Open in Browser via Localhost
Open your browser.

Go to:

arduino
Copy
Edit
http://localhost/visualizer
Your visualizer should load and initialize.

6. Troubleshooting Tips
404 Errors: Make sure filenames and folders are correctly cased and match paths.

JS Not Running: Use DevTools (F12 → Console) to check for syntax or loading errors.

Canvas Not Showing: Ensure canvas has a width/height or is styled via CSS.

7. Testing Audio Interaction
Click anywhere to start/pause the audio.

Audio should shuffle when playback starts or ends. Refresh the page(F5) to get a new shuffle session. 

Use the browser's DevTools console to verify logs or error output.