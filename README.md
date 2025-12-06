# TODO: Brand Name – Digital Studio Website

A marketing and services website for a digital product and marketing studio, inspired by the structure and flow of Zippy Solutions (zippypk.com). Built with **Next.js**, **React**, **TypeScript**, and **Tailwind CSS**.

> All brand names, logos, and images are placeholders. Replace TODO markers with your real content before going live.

---

## 1. Tech stack

- **Framework:** Next.js 14 (Pages Router) + React 18
- **Language:** TypeScript
- **Styling:** Tailwind CSS 3
- **Build tooling:** SWC, PostCSS, Autoprefixer

---

## 2. Getting started

### 2.1. Install dependencies

In the project root (`Abiola-Real-Estate-Website`):

```bash
npm install
```

This will install Next.js, React, TypeScript, Tailwind CSS, and supporting tooling.

### 2.2. Run the development server

```bash
npm run dev
```

Then open http://localhost:3000 in your browser.

---

## 3. Project structure

```text
.
├─ public/
│  └─ assets/
│     └─ images/            # Placeholder SVG assets for hero, clients, etc.
├─ src/
│  ├─ components/
│  │  ├─ Layout.tsx         # Global layout (head, navbar, footer)
│  │  ├─ Navbar.tsx
│  │  ├─ Footer.tsx
│  │  ├─ ContactForm.tsx
│  │  └─ sections/
│  │     ├─ HeroSection.tsx
│  │     ├─ ServicesGrid.tsx
│  │     ├─ ServiceCard.tsx
│  │     ├─ WhyChooseUsSection.tsx
│  │     ├─ TestimonialsSection.tsx
│  │     ├─ TestimonialCard.tsx
│  │     ├─ PageHeader.tsx
│  │     └─ CTASection.tsx
│  ├─ pages/
│  │  ├─ _app.tsx
│  │  ├─ _document.tsx
│  │  ├─ index.tsx          # Home
│  │  ├─ services.tsx
│  │  ├─ about.tsx
│  │  ├─ testimonials.tsx
│  │  ├─ contact.tsx
│  │  └─ blog/
│  │     └─ index.tsx       # Optional insights/blog landing
│  └─ styles/
│     └─ globals.css        # Tailwind base and global styles
├─ package.json
├─ tsconfig.json
├─ tailwind.config.cjs
├─ postcss.config.cjs
├─ next.config.mjs
└─ README.md
```

---

## 4. Where to replace placeholders

Search for `TODO:` comments in the code – they mark places to insert your real brand content.

### 4.1. Brand name, logo, and tagline

- **Brand name (page titles):**
  - `src/components/Layout.tsx` → `baseTitle` constant.
- **Navbar brand + initials:**
  - `src/components/Navbar.tsx`
    - Replace the initials block in the logo area.
    - Update the small tagline under the brand name.
- **Footer brand + copyright:**
  - `src/components/Footer.tsx` → brand name, email, phone.

If you have a logo image, place it under `public/assets/images` and swap the placeholder avatar in `Navbar.tsx` with a Next.js `<Image />` component.

### 4.2. Services and positioning

- **Hero copy:**
  - `src/components/sections/HeroSection.tsx`
    - Update the tagline, main heading, and supporting paragraph.
- **Services list:**
  - `src/components/sections/ServicesGrid.tsx`
    - Edit the `services` array to match your exact offerings.
- **Why choose us (differentiators):**
  - `src/components/sections/WhyChooseUsSection.tsx`
    - Update the `factors` array with your own strengths.

### 4.3. Testimonials, clients, and case studies

- **Testimonials content:**
  - `src/components/sections/TestimonialsSection.tsx`
  - `src/components/sections/TestimonialCard.tsx`
- **Client logos / images:**
  - Replace the SVG placeholders in `public/assets/images/client-logo-*.svg` with your own logo files or bring in new ones.

### 4.4. About / team

- `src/pages/about.tsx`
  - Replace the copy blocks with your studio story, team bios, process, and any timeline or milestone details.

### 4.5. Contact and form handling

- **Contact details:**
  - `src/components/Footer.tsx` (email, phone, location)
  - `src/components/ContactForm.tsx` (sidebar contact information)
- **Form backend (important):**
  - `src/components/ContactForm.tsx` currently only updates local state.
  - TODO comment in that file marks where to integrate:
    - A Next.js API route, or
    - A form provider like Formspree, Getform, etc., or
    - Your own backend endpoint / CRM.

---

## 5. SEO & meta

- Basic `<title>` and `<meta name="description" />` tags are set per page via the shared `Layout` component.
- To customize:
  - Pass `title` and `description` props from each page (already wired in).
  - Optionally extend `Layout.tsx` with Open Graph / social tags once you have final URLs and brand assets.

---

## 6. Accessibility notes

- Semantic HTML sections: headings, sections, nav, footer, and landmarks are used.
- Buttons and links:
  - Interactive elements use accessible HTML elements with focus outlines.
- Forms:
  - Each input is associated with a `<label>`.
- When adding images, make sure to:
  - Provide descriptive `alt` text.
  - Avoid decorative text in images when it could be real text.

---

## 7. Deployment (e.g. Vercel)

You can deploy this project to any platform that supports Next.js. Vercel is the most straightforward:

1. Push this project to a Git repository (GitHub, GitLab, Bitbucket).
2. Create a new project on https://vercel.com and import the repo.
3. Use default settings (framework: **Next.js**).
4. Vercel will build and deploy automatically.

Subsequent pushes to the main branch will trigger new deployments.

For other hosts (Render, Netlify, etc.), follow their Next.js deployment guide and use `npm run build` as the build command.

---

## 8. Next steps / customization checklist

- [ ] Replace all `TODO:` markers with final brand name, copy, and details.
- [ ] Swap placeholder SVGs in `public/assets/images` with real images.
- [ ] Connect the contact form to a backend or third-party form handler.
- [ ] Add real testimonials, case studies, and metrics.
- [ ] Hook up the blog page to real content (Markdown, CMS, or static pages).
- [ ] Configure analytics, SEO, and performance monitoring as needed.

Once these are complete, you&apos;ll have a production-ready marketing and services site closely modeled on the structure and feel of the Zippy Solutions website, but tailored fully to your own brand.
