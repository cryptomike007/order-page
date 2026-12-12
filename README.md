# Shop Inventory and Order Page

A simple page for small vendors. The seller keeps track of stock and shares one link. Customers open the link, pick what they want, and send their order straight to the seller on WhatsApp.

## What it does

**Seller**
1. Open the page and enter your business name and WhatsApp number.
2. Add your items with a price, how many you have in stock, and a photo (optional).
3. Use **− Sold** and **+ Restock** to keep the numbers right. Use **Edit** to change an item and **Remove** to delete one.
4. The **Stock summary** shows your items, units, stock value, and how many are low or sold out.
5. Tap **Create order link** and share it (WhatsApp status, Instagram bio, etc.).

**Customer**
1. Open the seller's link.
2. Tap + on the items they want. Items that are sold out can't be ordered, and nobody can order more than what is in stock.
3. Enter a name, choose **Pickup** or **Delivery**, and add a note (like an address).
4. Tap **Send order on WhatsApp**. WhatsApp opens with the full order already typed.

## Files

- `index.html` is the whole app (HTML, CSS and JavaScript in one file).
- `README.md` is this guide.
- `CODE-GUIDE.md` explains in plain words how the photo upload code works.

## Product photos (Cloudinary)

Photos are stored on Cloudinary, a free picture storage service. The page shrinks each photo, uploads it, and saves only a short address, so the shop link stays small.

Two settings at the top of the script in `index.html`:

```js
const CLOUD_NAME = "your-cloud-name";
const UPLOAD_PRESET = "your-preset-name";
```

The upload preset must be set to **Unsigned** in your Cloudinary settings. Never put your API secret in this file. Anyone can read the code of a web page.

## Put it online (GitHub Pages)

1. Create a free account at github.com.
2. Make a new **Public** repository.
3. Upload `index.html` and `README.md` to it.
4. Go to **Settings > Pages**, choose **Deploy from a branch**, pick **main**, and save.
5. After 1 to 2 minutes your site is live at `yourusername.github.io/repository-name`.

Always create the shop link from the live site, not from the file on your computer.

## Good to know

- The shop data is stored inside the link, so the link is long.
- After stock or prices change, the seller must create a new link and share it again. The customer's page shows the stock from the moment the link was made.
- Items and photos are remembered in the seller's browser so they don't have to retype them.
- If you used an older version, existing items start with 0 stock. Tap **Edit** on each item and enter the real stock number.

## Ideas for later

- Shop description (opening hours, delivery area)
- Shorter links using a database (like Firebase), so stock and prices update without a new link
- A separate delivery address box that only shows when the customer picks Delivery
