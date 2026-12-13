# Earthworks Consulting website (prototype): deployment
Static site, no build step. Upload the contents of this folder (index.html + assets/) to any static host.
- Netlify: drag the folder onto app.netlify.com/drop
- Vercel: run `vercel --prod` in this folder (framework preset "Other")
- Conventional hosting: upload to public_html via FTP/cPanel
The contact form has no backend: it opens the visitor's email app with the enquiry addressed to mojiswai@gmail.com.
Fonts (Fraunces, Inter) load from Google Fonts with Georgia/system fallbacks.

## Needs confirmation before going live
1. Logo: the PDF embeds the logo only as a 961x616 raster (no vector). assets/logo.png is that original, cropped losslessly (no recompression, no recolouring). It is sharp at the sizes used, but a vector (SVG/AI/EPS) or larger PNG from the company would be crisper on large or high-density screens. It has a white background, so it is shown on white.
2. Address: letterhead (PDF pp. 2, 31) says "Lenyora Flats, Suit 2, Maseru 100"; company information says "Moshoeshoe Road, Mineworkers Building". Site uses the latter.
3. Facebook page URL: not in the PDF; the link currently opens a Facebook search for "Earthworks Consulting".
4. Registration number: p.6 prints "A02026/31755", letterhead prints "A2026/31755". Site uses the letterhead form.
5. Photo placement: the PDF does not say which project the PPE photo belongs to; it is shown with the Motamolana school project (the project it follows in the PDF). The Thupa-kubu water-sampling photo is shown with the niobium projects.
6. No photographs exist in the PDF for the Molepe quarry or LERA Gold monitoring projects; those cards use a text panel.
7. Client phone numbers in the PDF were deliberately not published.
