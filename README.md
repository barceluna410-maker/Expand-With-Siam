# Expand With Siam — সেটআপ (বাংলা)

## ১) Google Client ID (একবারই)
1. https://console.cloud.google.com → নতুন Project
2. APIs & Services → Library → **Google Drive API** → Enable
3. OAuth consent screen → External → অ্যাপের নাম `Expand With Siam` → নিজের Gmail **Test users**-এ যোগ করুন
4. Credentials → Create Credentials → **OAuth client ID** → Web application
   - Authorized JavaScript origins: `https://আপনার-ইউজারনেম.github.io`
5. যে Client ID পাবেন সেটি `index.html`-এ `PASTE_YOUR_CLIENT_ID.apps.googleusercontent.com` এর জায়গায় বসান

## ২) GitHub Pages
1. GitHub-এ নতুন repo (যেমন `expand-with-siam`) → এই ফোল্ডারের সব ফাইল আপলোড
2. Settings → Pages → Branch: `main` / root → Save
3. লিংক: `https://ইউজারনেম.github.io/expand-with-siam/`

## ৩) ফোনে ইনস্টল
Chrome-এ লিংক খুলুন → ⋮ → **Install app / Add to Home screen**
