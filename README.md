# واحد شاورما — فرع الأقصر | Wahed Shawerma, Luxor

**عربي:** صفحة ويب ثابتة (HTML واحد) لمنيو مطعم واحد شاورما بالأقصر: أربع تبويبات (الرئيسية، المنيو، عن المحل، تواصل)، منيو بأقسام تتفتح بسهم، سلة تحسب الإجمالي بالجنيه، وزرار «اطلب الآن» يفتح واتساب المحل بنص الطلب كامل. مفيش سيرفر ولا تثبيت، والصور مدمجة جوّا الملف (WebP base64) فمفيش مجلد صور. الصفحة حوالي 560KB. الأسعار منقولة من المنيو المطبوع.

**English:** Single-file static, mobile-first, RTL web page for Wahed Shawerma (Luxor): 4 tabs (Home, Menu, About, Contact), accordion menu, EGP cart saved in localStorage, and an order button that opens WhatsApp with the full order text. No build step, no server, no asset folder — images are inlined as WebP base64 (~560KB total). It is also installable as a PWA (manifest + icons).

## Files
- `index.html` — the whole page (menu data, cart logic and images are inside)
- `manifest.json` — web app manifest (name, theme, standalone display)
- `icon-192.png`, `icon-512.png` — app icons
- `.nojekyll` — lets GitHub Pages serve the files as they are

## Publish (GitHub Pages)
Settings → Pages → Deploy from branch → `main` / root. The site is served at `https://mohamedfikry1.github.io/wahed-shawerma-luxor/`.

## Edit
- Prices and items: the `MENU` array in `index.html`.
- WhatsApp number: `PHONE` in `index.html` (currently 201004871536).
- Prices not confirmed with the owner: tomeya (10–35 by size, no add button), "عربي جبل مكس" spelling.
