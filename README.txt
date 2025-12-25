ADBLOCK PLATFORM - INSTALLATION GUIDE

1. INSTALL NODE.JS
   - Download from nodejs.org
   - Version 18 or higher

2. SETUP PROJECT
   cd C:\Users\Aslam Computer\Desktop\adblock-platform
   npm install
   npm start

3. OPEN WEBSITE
   Open frontened/index.html in browser

4. LOAD EXTENSION
   - Open chrome://extensions/
   - Enable Developer mode
   - Load unpacked -> chrome-extension folder

5. TEST
   - Register on website
   - Get activation code
   - Enter in extension

API ENDPOINTS:
- GET  /                - Server status
- POST /api/register    - User registration
- POST /api/login       - User login
- GET  /api/verify/:code - Verify activation
- GET  /api/filters     - Get filter list


CONTACT FOR HELP: [mubenghouri56@gmail.com]
