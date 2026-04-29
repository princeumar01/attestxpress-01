# Attest Xpress – Next.js Website

Pakistan's trusted attestation & visa services website built with **Next.js 14**, **TypeScript**, and **CSS custom properties**.

## 🚀 Getting Started

### 1. Install dependencies
```bash
npm install
```

### 2. Run the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for production
```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
attestxpress/
├── app/
│   ├── components/
│   │   ├── Navbar.tsx         # Fixed navigation bar with mobile menu
│   │   ├── Footer.tsx         # Footer with links & contact info
│   │   └── WhatsAppFloat.tsx  # Floating WhatsApp button
│   ├── sections/
│   │   ├── Hero.tsx           # Hero section with country cards
│   │   ├── TrustBar.tsx       # Trust indicators bar
│   │   ├── Services.tsx       # 9 service cards
│   │   ├── Process.tsx        # 4-step process
│   │   ├── Visa.tsx           # Visa services section
│   │   ├── WhyUs.tsx          # Why choose us + feature panel
│   │   ├── Testimonials.tsx   # Client reviews
│   │   ├── Contact.tsx        # Contact form + details
│   │   └── CTABanner.tsx      # Call-to-action banner
│   ├── layout.tsx             # Root layout with fonts & metadata
│   └── page.tsx               # Main page (assembles all sections)
├── public/
│   └── logo.png               # Attest Xpress logo
├── styles/
│   └── globals.css            # CSS variables & global styles
├── next.config.js
├── tsconfig.json
└── package.json
```

---

## 🌐 Deploy on Vercel

The easiest way to deploy:

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Import Project
3. Select your GitHub repo → Deploy

Or use the Vercel CLI:
```bash
npm i -g vercel
vercel
```

---

## 📞 Contact

- **WhatsApp:** +92 326-7059526
- **Phone:** +92 305-9107354
- **Email:** attestxpress@gmail.com
- **Address:** Uni Shopping Centre, Office 804, 8th Floor, Abdullah Haroon Road, Saddar, Karachi
