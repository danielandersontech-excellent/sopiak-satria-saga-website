# PT Sopiak Satria Saga — Website

Website resmi PT Sopiak Satria Saga, perusahaan jasa keamanan profesional berbasis di Pekanbaru, Riau.

## Struktur Project

```
├── app/
│   ├── layout.tsx              # Root layout (metadata, fonts, global CSS)
│   ├── page.tsx                # Homepage (komposisi semua section)
│   └── layanan/
│       └── [slug]/
│           ├── layout.tsx      # Layout & metadata dinamis per layanan
│           └── page.tsx        # Halaman detail layanan
├── components/
│   ├── AnimatedCounter.tsx     # Counter animasi angka
│   ├── CTA.tsx                 # Section call-to-action
│   ├── Commitment.tsx          # Section visi, misi, nilai (pengganti testimoni)
│   ├── Contact.tsx             # Section kontak & formulir
│   ├── Footer.tsx              # Footer website
│   ├── Hero.tsx                # Hero section dengan phone mockup
│   ├── Navbar.tsx              # Navigasi responsive
│   ├── Services.tsx            # Grid layanan dengan link ke detail
│   ├── Showcase.tsx            # Fitur-fitur aplikasi
│   ├── Technology.tsx          # Section teknologi
│   └── WhyUs.tsx               # Keunggulan perusahaan
├── hooks/
│   └── useInView.ts            # Custom hook Intersection Observer
├── lib/
│   └── data.ts                 # Data perusahaan, layanan, navigasi
├── styles/
│   └── globals.css             # Semua styling global
├── next.config.js
├── tsconfig.json
└── package.json
```

## Cara Menjalankan

```bash
npm install
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

## Fitur

- **Komponen terpisah** — Setiap section memiliki file komponen sendiri
- **Halaman detail layanan** — 6 halaman layanan dengan konten lengkap (proses, fitur, includes)
- **Data terpusat** — Informasi perusahaan dan layanan di `lib/data.ts`
- **Responsive design** — Mobile-first dengan breakpoint 640px dan 1024px
- **Animasi scroll** — Intersection Observer untuk reveal animations
- **SEO-friendly** — Metadata dinamis per halaman layanan
