# TSD Library ID

[🇭🇷 Hrvatski](#hr) · [🇬🇧 English](#en)

---

<a id="hr"></a>
## Hrvatski

Jednostavna web stranica (jedna HTML datoteka) koja sprema barkod tvoje školske knjižnične iskaznice i prikazuje ga kad ti treba za posudbu knjiga u školskoj knjižnici.

### Kako radi
1. Otvori stranicu i klikni **Slikaj iskaznicu**.
2. Slikaj barkod na kartici. Stranica ga pročita i spremi u `localStorage` preglednika.
3. Sljedeći put stranica odmah prikaže spremljeni barkod, spreman za skeniranje u knjižnici.

Ako čitanje ne uspije, broj možeš upisati ručno. Barkod možeš zamijeniti novom slikom ili obrisati.

### Savjeti
- Slikaj izbliza, bez odsjaja i s dobrim svjetlom.
- Pri skeniranju povećaj svjetlinu zaslona.
- Barkod se sprema samo u pregledniku na tom uređaju, pa ga na drugom uređaju treba ponovno slikati.

### Tehnologije
- HTML, CSS i JavaScript, bez frameworka
- `BarcodeDetector` API (Chrome/Android), uz [ZXing](https://github.com/zxing-js/library) kao rezervu (Safari/iOS, Firefox)
- [JsBarcode](https://github.com/lindell/JsBarcode) za prikaz barkoda

### Pokretanje i objava
Nije potrebna instalacija ni build. Otvori `tsd-library-id.html` u pregledniku ili ga objavi na GitHub Pages. Za kameru i čitanje barkoda stranica mora biti otvorena preko **HTTPS-a**.

### Privatnost
Podaci se ne šalju na poslužitelj. Sve ostaje u tvom pregledniku.

---

<a id="en"></a>
## English

A simple single-file web page that stores the barcode from your school library card and shows it whenever you need to borrow books from the school library.

### How it works
1. Open the page and tap **Slikaj iskaznicu** (take a photo of the card).
2. Photograph the barcode on your card. The page reads it and saves it in the browser's `localStorage`.
3. Next time, the page immediately shows the saved barcode, ready to be scanned at the library.

If reading fails, you can type the number in manually. You can also replace the barcode with a new photo or delete it.

### Tips
- Take the photo up close, without glare and in good light.
- Turn up your screen brightness when scanning.
- The barcode is stored only in the browser on that device, so you need to photograph it again on another device.

### Tech
- Plain HTML, CSS and JavaScript, no framework
- `BarcodeDetector` API (Chrome/Android), with [ZXing](https://github.com/zxing-js/library) as a fallback (Safari/iOS, Firefox)
- [JsBarcode](https://github.com/lindell/JsBarcode) for rendering the barcode

### Running and deploying
No install or build step is needed. Open `tsd-library-id.html` in a browser or host it on GitHub Pages. The camera and barcode reading require the page to be served over **HTTPS**.

### Privacy
No data is sent to any server. Everything stays in your browser.
