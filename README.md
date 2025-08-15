# Celina–Prosper Device Repair — Website

A fast, mobile-first static website for a local **cell phone & tablet repair** business serving Celina & Prosper, TX.

![Screenshot of Homepage](assets/hero.svg)

---

## 📋 Features

- **Mobile-first, responsive design**
- **Multi-page layout**:
  - Home (`index.html`)
  - Pricing (`pricing.html`)
  - Booking (`booking.html`)
  - Contact (`contact.html`)
  - About (`about.html`)
  - Privacy Policy (`privacy.html`)
- **SEO-ready**: meta tags, sitemap.xml, robots.txt
- **Optimized assets**: SVG logo & hero graphics
- **Local SEO keywords** for Celina & Prosper, TX
- **Sticky Call-to-Action bar** for quick calls, texts, and booking
- **Forms ready to use**:
  - `mailto:` integration (opens user's email client prefilled)
  - Easily swappable to Formspree, Netlify Forms, or Calendly

---

## 🚀 Quick Start

### 1. Edit Your Info
Update these across the HTML files:
- **Phone:** `(469) 555-0134` → `+1XXXXXXXXXX`
- **Email:** `fix@cpdevicerepair.com`
- **Brand name:** `Celina–Prosper Device Repair`
- **Service area, pricing, business hours**

### 2. Deploy

**Option A — Netlify (free, easiest)**
1. Sign up at [Netlify](https://www.netlify.com/) (free)
2. Drag-and-drop the entire project folder into the dashboard
3. Add your custom domain & enable HTTPS

**Option B — GitHub Pages (free)**
1. Create a new GitHub repository
2. Upload all files
3. Go to **Settings → Pages**
4. Set "Source" to `main` branch, root folder (`/`)
5. Save — site will be live in minutes

**Option C — cPanel / Shared Hosting**
- Upload all files to `public_html` via File Manager or FTP

---

## 🛠️ Customizing the Forms

**Default:** `mailto:` links — works instantly without a backend.

**To capture submissions automatically:**
- **Formspree:** Replace `<form>` `action` with your Formspree endpoint, add `method="POST"`.
- **Netlify Forms:** Add `data-netlify="true"` to `<form>` tags and deploy on Netlify.
- **Calendly / Square:** Embed your scheduling widget into `booking.html`.

---

## 📈 SEO Tips

1. Submit `sitemap.xml` to Google Search Console
2. Fill in **Google Business Profile** with:
   - Same phone, email, and name as the site
   - Photos & posts regularly
3. Ask happy customers for Google reviews — link to your profile from the site

---

## 📄 License
This project is provided **as-is** for your business use. Modify freely.
