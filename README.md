# ProTech Academy — Sample E-learning Website

Skilluper-style e-learning layout, nijer sample brand/data diye. Static HTML/CSS/JS — kono server lagbe na, `index.html` browser-e khullei cholbe.

## Folder Structure
```
protech-academy-site/
├── index.html      # Home: hero, featured courses, stats, testimonials, blog
├── courses.html    # All courses + category/level/price filter + search + sort
├── course.html     # Course detail (?id=1..12) + curriculum accordion
├── about.html      # About + instructor profile
├── blog.html       # Blog cards + free eBook form
├── contact.html    # Contact info + form
├── css/style.css   # Sob styling (responsive)
├── js/data.js      # Sample course & blog data (ekhane edit korun)
├── js/main.js      # Rendering, cart (localStorage), filter, toast
└── images/         # logo.svg, placeholder.svg (thumbnail CSS gradient diye)
```

## Customize
- Course bodlate: `js/data.js`-e title/price/rating edit korun.
- Color bodlate: `css/style.css`-e #0b2a5b (navy), #1256c9 (blue), #f59e0b (orange).
- WhatsApp number: protiti page-er footer-e wa.me link.

## GitHub + Vercel Upload (IMPORTANT)
Design ashar jonno folder structure thik rakha MUST. Inline CSS/JS nai — prottek page `css/style.css`, `js/data.js`, `js/main.js` load kore.

1. ZIP extract korun.
2. `protech-academy-site` folder-ta KHULUN (folder-ta nije drag korben na).
3. Bhitore thaka SOB file + folder ekshathe select kore GitHub repo-te drag korun:
   `index.html, courses.html, course.html, about.html, blog.html, contact.html, css/, js/, images/, README.md`
4. Repo-r prothom list-ei `index.html` thakte hobe, ar pashe `css`, `js`, `images` folder dekhte hobe.
   - `protech-academy-site/index.html` hole VUL — index.html folder-er bhitore atke geche.
   - Sudhu HTML file upload korle design asbe na (plain text dekhabe), karon css/js folder nai.
5. Commit changes chap din. Vercel auto redeploy korbe.
6. Vercel-e Framework Preset: Other, Root Directory: `./` (default), Build Command: khali.
