# Code Guide: How Photo Upload Works

This guide explains the new photo code in `index.html` in plain words. You don't need to memorise it. Read it when you want to know why something is there.

## The big idea

A photo is too big to fit inside the shop link. So we do this:

1. The seller picks a photo.
2. The page **shrinks** it (so it uses less data).
3. The page **uploads** it to Cloudinary, which stores it.
4. Cloudinary answers with the photo's address.
5. We save only the **end part** of that address with the item.
6. The customer page rebuilds the full address and shows the picture.

## The settings (top of the script)

```js
const CLOUD_NAME = "zf4jcgiq";
const UPLOAD_PRESET = "shop_photos";
```

- `CLOUD_NAME` is your Cloudinary account name.
- `UPLOAD_PRESET` is the "unsigned" upload setting you created. It lets the page upload without a secret password.

```js
const PHOTO_BASE = "https://res.cloudinary.com/" + CLOUD_NAME + "/image/upload/";
```

Every photo address starts with this same beginning. We don't save the beginning, only what comes after it. That keeps the shop link short.

```js
const MAX_PHOTO_SIZE = 800;
```

Photos are shrunk so the longest side is 800 pixels. Phone photos are huge, and data costs money.

## The helper functions

### `photoUrl(path, size)`

Builds the full address of a small square version of a photo, for showing on the page.

- The first line checks the saved address only has normal characters (letters, numbers, `/`, `.`, `-`, `_`). If it has anything strange, the function gives back an empty text, so no picture shows. This protects customers from a bad link that someone made on purpose.
- `c_fill,w_112,h_112` tells Cloudinary to send a small square picture. Small pictures load fast.

### `resizeImage(file)`

Shrinks the photo before uploading.

- It loads the photo into the page, draws it smaller on a hidden canvas, then turns it back into a picture file (JPEG).
- The word `Promise` means "this takes a little time, I'll tell you when it's done."

### `uploadPhoto(blob)`

Sends the shrunk photo to Cloudinary.

- `FormData` is like a package with labels. We put the photo in it, and the name of the upload preset.
- `fetch(...)` sends the package over the internet.
- If Cloudinary says no (`!res.ok`), we stop and show an error.
- If it says yes, we cut off the beginning of the address and return only the end part.

## Changes to the shop link

In `encodeShop`, each item used to be `[name, price, stock]`. Now, if it has a photo, it is `[name, price, stock, photo]`. Items without a photo are unchanged, so old links keep working.

In `decodeShop`, the customer page reads that fourth part if it exists.

## The seller page

- **`pendingPhoto`** is a box that remembers the photo address of the item in the form, before it is saved.
- **`newPhoto`'s `change` event** runs when the seller picks a photo. It disables the **Add item** button while uploading, so nobody saves an item before its photo is ready.
- **`uploadId`** is a counter. If the seller taps Cancel while a photo is still uploading, the counter changes, and the late result is ignored. Without it, the old photo could appear on the next item.
- **`showPhoto()`** shows or hides the small preview and the **Remove photo** button.
- When the seller taps **Edit**, the item's photo goes into `pendingPhoto` so it is kept.

## The customer page

For each item, the page makes a small `img` picture next to the name. If the item has no photo, or the picture can't load, the empty space is removed (`slot.remove()`).

## The delivery lines

```js
const mode = document.getElementById("custMode").value;
message += "\n\nDelivery or pickup: " + mode;
```

These are the same two lines you wrote earlier, included in this version.

## Safety rules we followed

- The **API secret** is never used or saved here. A web page's code can be read by anyone.
- Names typed by sellers are always added with `textContent`, so they can't run as code.
- Photo addresses are checked before they are used.
