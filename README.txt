PREMIUM GATE — DEPLOY (2 min)

Files (repo ke ROOT me hone chahiye, kisi folder ke andar NAHI):
  index.html
  vercel.json
  api/start.js
  api/gate.js


STEP 1 — GitHub
1. Naya repo banao (public/private koi bhi).
2. "Add file" -> "Upload files".
3. ZIP ko extract karo, aur andar ki SAARI files select karke upload karo.
   IMPORTANT: zip file ko khud upload MAT karo. index.html repo ke top pe
   dikhna chahiye, kisi folder ke andar nahi.
4. Commit.

Sahi structure GitHub pe aisa dikhega:
  index.html
  vercel.json
  README.txt
  api/start.js
  api/gate.js

GALAT (isse 404 aata hai):
  premium-gate/index.html      <- folder ke andar
  premium-gate.zip             <- zip upload kar diya


STEP 2 — Vercel
1. vercel.com -> Add New -> Project -> repo import karo.
2. Framework Preset = Other
   Build Command   = (khali chhodo)
   Output Directory= (khali chhodo)
   Install Command = (khali chhodo)
   Root Directory  = (khali chhodo)
3. Deploy.

Agar pehle se project bana hua hai:
  Project -> Settings -> General -> Framework Preset = Other,
  Build & Development Settings me teeno command khali,
  Root Directory khali -> Save -> Deployments -> ... -> Redeploy
  (Rebuild bina cache wala option chuno).


STEP 3 — Env vars (optional lekin recommended)
Project -> Settings -> Environment Variables:
  DEST_URLS   = https://vplink.in/3dBm
  GATE_SECRET = koi lamba random string (30+ characters)

Set na karo to bhi chalega (default built-in hai), par GATE_SECRET lagana better hai.
Env var add karne ke baad REDEPLOY karna zaroori hai.


STEP 4 — Test
1. Site ka root kholein -> premium page dikhna chahiye.
2. Continue dabayein -> verify screen -> phir vplink khule.
3. yoursite.vercel.app/api/gate seedha kholein -> "Link expired" aana chahiye.
   (agar ye page aata hai to server side chal raha hai = sab theek)


404 NOT_FOUND ka matlab
----------------------
Deployment ban gaya par usme index.html root pe nahi mila.
99% cases me wajah:
  - zip khud upload ho gaya (extract nahi kiya)
  - files kisi folder ke andar chali gayi
  - Framework Preset "Other" nahi tha (Vite/Next selected tha)
  - Root Directory kisi folder pe set tha
  - galat branch deploy ho rahi hai (main vs master)
Upar ke 4 steps dobara check karo, cache ke bina redeploy karo.


NOTE
----
- Destination URL page ke source me kahin nahi hai, sirf server pe hai.
- Pass 120 second me expire hota hai.
- Address bar me last hop (vplink) dikhega — ye browser ka behaviour hai,
  HTML/JS se chhupaya nahi ja sakta.
