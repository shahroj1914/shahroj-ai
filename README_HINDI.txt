SHAHROJ AI — FINAL STARTER PACKAGE
==================================

IS PACKAGE MEIN KYA HAI?
- Premium black + red responsive website
- Shahroj ki profile photo Welcome screen, sidebar aur profile par
- AI chat interface (demo mode by default; real AI ke liye backend setup zaroori)
- Voice input aur text-to-speech (browser support/permission par depend)
- Creative prompt / brief studio
- Starter website builder + HTML download
- Tasks/reminders list (browser local storage)
- Settings, task export, PWA install support
- Secure Node.js AI proxy (API key server par rakhta hai)

IMPORTANT — LIVE AI KE BAARE MEIN
Website abhi demo mode mein chalti hai. Real AI responses tabhi milenge jab aap
server.js ko backend host par deploy karke AI provider ki API key server ke
Environment Variables mein set karenge. API key ko app.js, index.html ya GitHub
repository mein kabhi paste NA karein. API provider ki free quota/paid billing
us provider ke rules par depend karti hai; unlimited free AI ka promise nahi hai.

GITHUB PAGES PAR WEBSITE PUBLISH KARNA
1. ZIP extract karein.
2. GitHub par public repository banayein: shahroj-ai
3. Is folder ke ANDAR ki saari files/folders repository ke root mein upload karein.
   index.html root mein hona chahiye, kisi extra nested folder ke andar nahi.
4. Repository Settings > Pages kholein.
5. Build and deployment mein Deploy from a branch select karein.
6. Branch: main, folder: /(root), Save.
7. GitHub Pages ka public URL kuch minute mein milega.

PHONE PAR INSTALL
Android Chrome mein published website kholein > menu (3 dots) > Install app ya
Add to Home screen. HTTPS hosting zaroori hai. iPhone par Share > Add to Home Screen.

LIVE AI BACKEND SETUP (ADVANCED)
1. Node.js 18+ wale backend host par poora project folder deploy karein.
2. server.js start command: node server.js
3. .env.example ke variables ko host ke Environment Variables section mein set karein.
4. AI_API_KEY ko secret variable ke roop mein add karein; GitHub mein commit na karein.
5. AI_BASE_URL aur AI_MODEL ko apne provider ke compatible endpoint/model ke hisaab se set karein.
6. ALLOWED_ORIGIN ko apne exact GitHub Pages URL par set karein.
7. Backend URL ko website > Settings > Backend URL mein save karein.
8. /api/health URL se backend status check karein.

LIMITS / PRIVACY
- Tasks aur backend URL usi browser/device ke local storage mein save hote hain.
- Abhi login/accounts, cloud sync, shared history, payment, admin dashboard,
  push notifications aur multi-user quota system included nahi hain.
- Public launch se pehle authentication, abuse protection, rate limiting, privacy
  notice aur provider billing limits configure karein.
- Voice recognition har browser mein available nahi hoti; microphone permission chahiye.
- Website ke Google Fonts internet connection par load hote hain; fallback fonts included.

LOCAL PREVIEW
Static preview: index.html ko browser mein open karein.
Backend + static server: Node.js 18+ install karke terminal mein `node server.js` chalayein.
Phir http://localhost:8787 kholein. Live AI ke liye environment variables set karein.
