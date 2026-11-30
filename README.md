# Arpit — Portfolio Website

Ek single-page portfolio (HTML + CSS + JavaScript). Koi build ya install nahi chahiye.

## Folder me kya hai
- `index.html`  → poori website (photo, samples, admin sab isi me hai)
- `samples/`    → 13 annotation sample images (SVG), agar alag se use karni ho
- `README.md`   → ye guide

---

## Step 1: Local me check karo (optional)
1. `index.html` par double-click karo. Browser me site khul jayegi.
2. Admin kholne ke liye address ke aakhir me `#admin` lagao (jaise `file:///.../index.html#admin`).

## Step 2: GitHub par upload karo (bina git install kiye)
1. https://github.com par account banao (ya login karo).
2. Upar right me **+** -> **New repository** par click karo.
3. Repository name: `portfolio` (kuch bhi rakh sakte ho). **Public** chuno. **Create repository** dabao.
4. Naye page par **uploading an existing file** link par click karo.
5. `index.html` ko (aur chaho to `samples` folder ko) drag & drop karo.
6. Neeche **Commit changes** dabao.

(Git commands pasand ho to terminal me:)
```
cd portfolio-site
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/<aapka-username>/portfolio.git
git push -u origin main
```

## Step 3: Render par live karo
1. https://render.com par jao aur **Get Started** -> **GitHub se sign in** karo.
2. Dashboard me **+ New** -> **Static Site** chuno.
3. GitHub account connect karo aur apni `portfolio` repository chuno.
4. Ye values bharo:
   - **Name:** `arpit-portfolio` (jo naam rakhoge wahi URL banega)
   - **Branch:** `main`
   - **Build Command:** khali chhod do
   - **Publish Directory:** `.` (sirf ek dot)
5. **Create Static Site / Deploy Static Site** dabao.
6. 1-2 minute me upar aapka link aa jayega, jaise `https://arpit-portfolio.onrender.com`. Wahi aapka live portfolio hai. Ye link Fiverr/Upwork/LinkedIn me daal sakte ho.

## Step 4: Baad me content badalna (photo, skills, projects, email...)
Ye site static hai, isliye changes ek chhote tareeke se live hote hain:
1. Apni live site kholo aur address ke aakhir me `#admin` lagao (jaise `https://arpit-portfolio.onrender.com/#admin`).
2. Wahan photo, email, phone, skills, projects, services, samples, social links sab badlo. Changes usi page par turant dikhte hain.
3. Upar **Save & download** dabao. Browser `index.html` download karega.
4. GitHub repo kholo -> **Add file -> Upload files** -> naya `index.html` drag karo (purane ko replace kar dega) -> **Commit changes**.
5. Render apne aap 1-2 minute me site update kar dega.

Dhyan do: `#admin` page sabko khul jata hai, lekin wahan kiye changes sirf unke apne browser me dikhte hain. Site tabhi badalti hai jab aap naya `index.html` GitHub par commit karte ho. To koi dusra aapki site nahi badal sakta.

## Contact form kaise kaam karta hai
Form seedha email nahi bhejta. "Send via Gmail" ya "Email app" dabane par visitor ke liye message pehle se likha hua email khul jata hai, aur wo bas Send dabata hai. Isliye Admin me apna **Email** zaroor daalo.

## Custom domain (optional)
Render dashboard -> aapki site -> **Settings** -> **Custom Domains** me apna domain (jaise arpit.com) jodo aur DNS me bataye record daalo. HTTPS free hota hai.

## Common problems
- **Site khali dikhe:** Publish Directory me `.` hona chahiye aur `index.html` repo ke root me hona chahiye (kisi folder ke andar nahi).
- **Purani site dikhe:** Ctrl+F5 dabao, ya Render me **Manual Deploy -> Deploy latest commit**.
- **Photo bhaari ho:** Admin me photo upload par wo apne aap chhoti ho jati hai.
- **Client ya company ka asli data samples me mat daalo.** Sirf apne banaye ya public samples hi rakho.
