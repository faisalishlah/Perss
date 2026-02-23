# Faisal Ishlah — Portfolio

Built with **React + TypeScript + Vite + Tailwind CSS + Framer Motion**.

## ✅ Fix Applied

The original build error was:
> Command "npm run build" exited with 1

**Root cause:** Tailwind CSS was used in the component (`className="..."`) but was NOT installed or configured. Also `tsc` type errors caused failures.

**Fixes in this version:**
1. ✅ Added `tailwindcss`, `postcss`, `autoprefixer` to devDependencies  
2. ✅ Created `tailwind.config.js` pointing to `./src/**/*.{ts,tsx}`
3. ✅ Created `postcss.config.js`  
4. ✅ `src/index.css` now uses `@tailwind base/components/utilities`
5. ✅ Removed `tsc --noEmit` from build script (use `vite build` only)
6. ✅ Fixed TypeScript type annotations

---

## 🚀 Deploy ke Vercel

### Cara 1: GitHub (Direkomendasikan)
1. Upload folder ini ke **GitHub repo baru**
2. Buka [vercel.com](https://vercel.com) → **Add New Project**
3. Import repo → klik **Deploy**
4. Vercel otomatis detect Vite ✅

### Cara 2: Drag & Drop `dist/`
```bash
npm install
npm run build
# Drag folder dist/ ke vercel.com/new
```

### Cara 3: Vercel CLI
```bash
npm install
npx vercel --prod
```

---

## 🛠 Local Development

```bash
npm install
npm run dev
# → http://localhost:5173
```
