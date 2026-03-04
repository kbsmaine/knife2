CJ Dropshipping Integration (Static)

This site now loads products from: cj-products.json

1) Edit cj-products.json and replace the sample items with your CJ products.
   - name: product display name
   - price: number
   - image: full image URL (or host images locally and use a relative path)
   - link: where the Buy button goes (CJ product URL or your checkout URL)
   - tag: optional badge text

2) Upload the whole folder to your host (same directory for shop.html and cj-products.json)

Notes:
- This is a simple static integration. For true auto-sync, you'll need a backend to call CJ's API.
