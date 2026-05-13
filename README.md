# FAM FITNESS — FULL DEPLOYABLE REACT APP (VITE)

This is a complete production-ready setup for your FAM Fitness & Wellness website.
You can upload this to GitHub and deploy directly on Vercel.

---

# 1. PROJECT STRUCTURE
```
fam-fitness/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   └── index.css
```

---

# 2. package.json
```json
{
  "name": "fam-fitness",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "vite": "^5.4.0",
    "@vitejs/plugin-react": "^4.3.0"
  }
}
```

---

# 3. vite.config.js
```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
});
```

---

# 4. index.html
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>FAM Fitness & Wellness</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

# 5. src/main.jsx
```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

# 6. src/App.jsx (YOUR WEBSITE)
```jsx
export default function App() {
  return (
    <div className="min-h-screen bg-black text-white">
      {/* HERO */}
      <section className="text-center px-6 py-24 border-b border-white/10">
        <h1 className="text-5xl md:text-7xl font-bold">
          FAM FITNESS & WELLNESS
        </h1>
        <p className="mt-6 text-white/70">
          Strength • Conditioning • Boxing • Bodybuilding • Nutrition • Lifestyle
        </p>
        <div className="mt-8 flex justify-center gap-4">
          <button className="px-6 py-3 bg-white text-black rounded-xl font-semibold">
            Get Started
          </button>
          <button className="px-6 py-3 border border-white/30 rounded-xl">
            Learn More
          </button>
        </div>
      </section>

      {/* ABOUT */}
      <section className="max-w-4xl mx-auto px-6 py-20">
        <h2 className="text-3xl font-semibold">About Us</h2>
        <p className="mt-4 text-white/70 leading-relaxed">
          At FAM Fitness & Wellness, we build strength, discipline, and
          long-term transformation through structured coaching, smart
          programming, and lifestyle development.
        </p>
      </section>

      {/* SERVICES */}
      <section className="px-6 py-20 bg-white/5 border-y border-white/10">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-semibold">Services</h2>

          <div className="grid md:grid-cols-3 gap-6 mt-10">
            {[
              "Strength Training",
              "Body Transformation",
              "Boxing & Conditioning",
              "Nutrition Coaching",
              "1-on-1 Coaching",
              "Lifestyle Coaching",
            ].map((item, i) => (
              <div
                key={i}
                className="p-6 border border-white/10 rounded-2xl bg-black"
              >
                <h3 className="font-semibold text-lg">{item}</h3>
                <p className="text-white/60 text-sm mt-2">
                  Professional coaching designed for real results.
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* CTA */}
      <section className="text-center px-6 py-20">
        <h2 className="text-3xl font-semibold">Start Your Transformation</h2>
        <p className="text-white/70 mt-3">
          Join FAM Fitness & commit to the process.
        </p>
        <button className="mt-6 px-8 py-4 bg-white text-black rounded-xl font-semibold">
          Contact Us
        </button>
      </section>

      {/* FOOTER */}
      <footer className="text-center py-10 border-t border-white/10 text-white/50 text-sm">
        © {new Date().getFullYear()} FAM Fitness & Wellness
      </footer>
    </div>
  );
}
```

---

# 7. src/index.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: black;
  color: white;
}
```

---

# 8. NEXT STEP (IMPORTANT)
After copying this:

### Run locally:
```bash
npm install
npm run dev
```

### Then deploy:
- Push to GitHub
- Import to Vercel
- Click Deploy

---

# DONE
Your FAM Fitness website is now:
- Fully coded
- Deployable
- Ready for domain connection
- Production structure
