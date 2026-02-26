# Konkrd Landing Page

A modern, animated landing page for Konkrd - an AI-powered health insurance comparison service.

## 🔗 Links

- **Live Site:** https://konkrd-landing.vercel.app/
- **Repo:** https://github.com/tomjackson88/konkrd-landing

## 📁 Project Structure

```
konkrd-staging/
├── public/
│   ├── index.html      # All HTML, CSS, JS in single file
│   └── images/         # Logos, icons, photos
├── vercel.json         # Vercel config
└── package.json
```

## 🛠 Tech Stack

- **Pure HTML/CSS/JS** - No frameworks
- **Inter font** - Google Fonts
- **Vercel** - Hosting with auto-deploy on push
- **GitHub** - Version control

## 🎨 Design System

### Colours
| Colour | Hex | Usage |
|--------|-----|-------|
| Blue | `#5498F9` | Primary gradient, links |
| Purple | `#9B7BF6` | Gradients, accents |
| Pink | `#ED2EF2` | Gradient endpoints |
| Black | `#0A0A0A` | Text, primary CTA |
| Grey | `#6E6E73` | Body text |
| Light Grey | `#FAFAFB` | Backgrounds |

### Gradients
```css
/* Primary gradient */
background: linear-gradient(135deg, #5498F9 0%, #9B7BF6 50%, #ED2EF2 100%);
```

### Typography
- **Font:** Inter
- **Headings:** 56px / 700 weight
- **Body:** 17px / 400 weight
- **Line height:** 1.6

## 📄 Page Sections

1. **Header** - Glassmorphic nav with gradient stroke
2. **Hero** - Black CTA button, chatbox reveal animation
3. **Demo** - Interactive policy cards with sliders
4. **Feature Pills** - Checkmark benefits list
5. **Logo Grid** - Health fund logos (Bupa, NIB, AAMI, ING, Frank, AIA)
6. **Testimonials** - Parallax photo, glassmorphic quote card
7. **Stats Bar** - Animated counters
8. **How It Works** - 1-2-3 step cards with scroll animations
9. **Why/How/What** - Animated philosophy cards
10. **Final CTA** - Dark section
11. **Footer** - Legal disclaimers

## ✨ Animations

- **Scroll reveals** - IntersectionObserver triggers fade/slide-up
- **Hero chatbox** - Reveals on CTA click with typing animation
- **Policy cards** - Interactive sliders update prices
- **Stats counters** - Count up animation on scroll
- **Why/How/What cards** - Looping micro-animations:
  - Why: Option pill selection
  - How: Chat bubble conversation
  - What: Comparison cards with "Best Match" badge
- **Gradient blobs** - Morphing background shapes

### Easing
```css
/* Standard easing for smooth animations */
transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
```

## 🚀 Deployment

The site auto-deploys via Vercel when you push to `main`.

### To deploy changes:
```bash
cd ~/Desktop/konkrd-staging
git add .
git commit -m "Your commit message"
git push origin main
```

Vercel will build and deploy within ~1 minute.

## 💻 Local Development

1. Clone the repo:
```bash
git clone https://github.com/tomjackson88/konkrd-landing.git
cd konkrd-landing
```

2. Open `public/index.html` in your browser, or use a local server:
```bash
npx serve public
```

## 📝 Notes

- All code is in a single `index.html` file for simplicity
- Images are optimised SVGs where possible
- Responsive breakpoints at 1100px and 768px
- No build process required - edit and deploy

## 🎯 Key Features

- **No frameworks** - Easy to understand and modify
- **Single file** - All styles and scripts inline
- **Responsive** - Mobile-friendly design
- **Accessible** - Semantic HTML structure
- **Fast** - Minimal dependencies, optimised assets

---

Built with Claude AI assistance.
