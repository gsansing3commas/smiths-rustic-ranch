# 🌾 Smith's Rustic Ranch — Website

A multi-page website for **Smith's Rustic Ranch, LLC** & **Country Grill Kitchen**, a generational homesteading farm in Otterbein, Indiana.

**Live chat widget:** PayMeGPT Country Helper · Widget ID `22413088`

---

## 📁 What's in here

```
site/
├── index.html        ← Homepage
├── honey.html        ← Honey & Bees
├── farm.html         ← Farm Fresh
├── bakery.html       ← The Bakery (Country Grill Kitchen)
├── shop.html         ← The Mercantile (online shop)
├── about.html        ← Our Story
├── contact.html      ← Visit Us
├── assets/
│   ├── styles.css    ← Shared design system
│   └── script.js     ← Mobile nav + scroll fade-ins
└── README.md         ← This file
```

Every page shares the same header, footer, and PayMeGPT chat widget. The CSS (`assets/styles.css`) is the single source of truth for colors, fonts, and spacing — change a CSS variable there, and every page updates.

---

## 🚀 Quick Deploy to GitHub Pages

GitHub Pages is **free, fast, and gives you a custom URL**. You can have this live in about 5 minutes.

### Step 1 — Create a GitHub account (if you don't have one)
Go to [github.com](https://github.com) and sign up. It's free.

### Step 2 — Create a new repository
1. Click the **+** in the top right → **New repository**
2. **Repository name:** `smithsrusticranch` (or whatever you'd like)
3. Set it to **Public**
4. ✅ Check **"Add a README file"**
5. Click **Create repository**

### Step 3 — Upload the website files
1. In your new repo, click **Add file → Upload files**
2. Drag the entire contents of the `site/` folder (all the `.html` files **and** the `assets/` folder) into the upload area
3. Scroll down → write a commit message like *"Initial site upload"* → click **Commit changes**

### Step 4 — Turn on GitHub Pages
1. Go to your repo → **Settings** (top right of the repo)
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Under **Branch**, select **main** and **/ (root)** → click **Save**
5. Wait about 30 seconds, then refresh — you'll see:
   > ✅ Your site is live at `https://YOUR-USERNAME.github.io/smithsrusticranch/`

That's it! Your site is live.

### Step 5 (optional) — Use your own domain (`smithsrusticranch.com`)
If you own the domain `smithsrusticranch.com` and want to use it:

1. In the GitHub Pages settings, type your domain into **Custom domain** → click **Save**
2. Go to your domain registrar (GoDaddy, Namecheap, Google Domains, wherever you bought the domain) and add these DNS records:

   | Type  | Name | Value                |
   | ----- | ---- | -------------------- |
   | A     | @    | 185.199.108.153      |
   | A     | @    | 185.199.109.153      |
   | A     | @    | 185.199.110.153      |
   | A     | @    | 185.199.111.153      |
   | CNAME | www  | YOUR-USERNAME.github.io |

3. Wait 10–60 minutes for DNS to propagate. ✅ **Enforce HTTPS** in GitHub Pages settings once it's working.

You'll need to redirect from the existing Wix site or replace it — talk to whoever handles the current domain.

---

## ✏️ Editing the Site

### To change text or images
Open the relevant `.html` file in any code editor (or even Notepad). Change what you need, save, then upload the new file to GitHub (or use **Edit this file** inside GitHub directly — pencil icon in the top right of any file).

### To change colors site-wide
Open `assets/styles.css` and edit the variables at the very top:

```css
:root {
  --honey:    #D4A017;   ← Honey gold
  --saddle:   #8B5A2B;   ← Warm brown
  --barn-red: #A8453A;   ← CTA red
  --cream:    #FAF4E8;   ← Background cream
  ...
}
```

Save, upload, done.

### To swap a logo or hero image
1. Upload your new image to the `assets/` folder
2. Find the `<img src="...">` for the image you want to replace in the relevant page
3. Replace the URL with `assets/your-image.jpg`

---

## 💬 Chat Widget — already configured

Every page loads the PayMeGPT chat widget with this script tag (right before `</body>`):

```html
<script src="https://paymegpt.com/widget.js" data-widget="22413088" async></script>
```

The widget is **folksy + upbeat**, knows the farm inside and out, and captures contact info **naturally through conversation** — no forms, no pushy lead capture. Visitors who chat will be saved as contacts in your PayMeGPT dashboard for follow-up.

**To edit the chat personality, products, or pricing it knows about:**
Log in to PayMeGPT → Dashboard → Agents → "Smith's Rustic Ranch Country Helper" → edit the system prompt.

---

## 🛒 Webstore — LIVE 🎉

The shop is up and running:

- **Live shop URL:** https://paymegpt.com/shop/smiths-rustic-ranch
- **Store ID:** 91
- **Linked widget:** 22413088 (chat customers and shop customers sync)
- **Payment:** Stripe (currently in **sandbox mode** — switch to live mode in PayMeGPT → Settings → Payments when ready to take real orders)
- **Backed by Google Sheet:** [open the sheet](https://docs.google.com/spreadsheets/d/158FZa9BznAAzpQ3nIsqb1urkvbWo3N39FPioj2sj4IY/edit) to edit prices, add/remove products, or update stock — changes sync automatically to the storefront.

The website's `shop.html` page is a beautiful "browse the catalog" experience that links every product to the live PayMeGPT checkout. Customers stay in your branded site until they're ready to pay — then they go to the secure Stripe-backed checkout.

### To switch from sandbox to live Stripe
1. Log into PayMeGPT → **Settings → Payments**
2. Disconnect the sandbox/test Stripe account
3. Connect your live Stripe account (you'll need a Stripe.com account — takes ~10 min to set up)
4. The store automatically uses the live connection. No code changes needed.

### To add or edit products
**Easiest:** Open the [Google Sheet](https://docs.google.com/spreadsheets/d/158FZa9BznAAzpQ3nIsqb1urkvbWo3N39FPioj2sj4IY/edit) and edit any row — Name, Description, Price, Image URL, Category, SKU, In Stock. Changes go live instantly.

**Also works:** PayMeGPT dashboard → Web Shop → Smith's Rustic Ranch → Edit.

---

## 🎨 Design System

- **Aesthetic:** "Heritage Almanac" — vintage farmer's almanac meets modern artisan brand
- **Display font:** [Fraunces](https://fonts.google.com/specimen/Fraunces)
- **Body font:** [Lora](https://fonts.google.com/specimen/Lora)
- **Script accent:** [Caveat](https://fonts.google.com/specimen/Caveat)
- **Mono accent:** JetBrains Mono
- **Layout:** asymmetric magazine-style feature rows, polaroid-tilted images, hand-drawn underlines, EST. 1837 stamp

---

## 📞 Contact

| Who | What | Phone | Email |
| --- | --- | --- | --- |
| **Greg Smith** | Honey, bees, farm | (765) 977-1525 | smithsrusticranch@gmail.com |
| **Marietta Smith** | Country Grill Kitchen | (765) 459-1216 | countrygrillac@gmail.com |
| **S.R.R. Business Services** | Bookkeeping & consulting | (765) 459-1216 | srrllcbooks@gmail.com |

**📍 Farm:** 9682 N 875 E, Otterbein, IN 47970

---

*Built with love. Hosted free on GitHub Pages. Powered by PayMeGPT for chat & commerce.*
