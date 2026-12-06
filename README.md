# واحد شاورما — فرع الأقصر | Wahed Shawerma, Luxor

**عربي:** صفحة ويب ثابتة (HTML واحد) لمنيو مطعم واحد شاورما بالأقصر: أربع تبويبات (الرئيسية، المنيو، عن المحل، تواصل)، منيو بأقسام تتفتح بسهم، سلة تحسب الإجمالي بالجنيه، وزرار «اطلب الآن» يفتح واتساب المحل بنص الطلب كامل. مفيش سيرفر ولا تثبيت. الأسعار منقولة من المنيو المطبوع.

**English:** Static one-file mobile-first RTL web page for Wahed Shawerma (Luxor): 4 tabs (Home, Menu, About, Contact), accordion menu, EGP cart saved in localStorage, and an order button that opens WhatsApp with the full order text. No build step, no server.

## Files
- `index.html` — the page (menu data and cart logic are inside)
- `img/` — logo and food photos
- `.nojekyll` — lets GitHub Pages serve the files as they are

## Publish (GitHub Pages)
Settings → Pages → Deploy from branch → `main` / root. The site is served at `https://<user>.github.io/<repo>/`.

## Edit
- Prices and items: `MENU` array in `index.html`.
- WhatsApp number: `PHONE` in `index.html` (currently 201004871536).
- Prices not confirmed with the owner: tomeya (10–35 by size, no add button), "عربي جبل مكس" spelling.
