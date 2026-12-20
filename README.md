# NFC
FIRST NFC
# NFC Digital Card

A single-file digital business card. Tap your NFC card or scan the QR code, and the page opens with your name, contact details, social links, and a Save Contact button.

**Main file:** `nfc-card-v5.html`
**Photo file:** `pogi.jpg` (must sit in the same folder)

---

## What the card includes

- Your name, job title, and company
- Phone, email, and website rows (tap to call, email, or visit)
- Orbiting social icons in full brand colors, each opening its link
- **Save Contact** button that downloads a contact file (.vcf) for the phone's address book
- **Share** button that opens the phone's share menu (copies the link on computers)
- **QR code** button that shows a code people can scan to open the card
- Works on phones, tablets, and computers

---

## Step 1: Add your info

Open `nfc-card-v5.html` in any text editor (Notepad, VS Code, etc.). Find the section that starts with:

```
const DEFAULT_CARD = {
```

Change these lines:

| Line | What to put |
|---|---|
| `name` | Your full name |
| `title` | Your job title |
| `company` | Your company or "Freelance" |
| `photo` | Your photo file name, like `"pogi.jpg"`. Leave `""` to show initials |
| `phone` | Your phone number with country code |
| `email` | Your email address |
| `website` | Your website (for example `https://yourdomain.com`) |

### Social links

Each social account is one line in the `socials` list:

```
{ key: "instagram", label: "Instagram", url: "https://www.instagram.com/yourusername" },
```

- **To change a link:** replace the URL.
- **To remove an account:** delete its whole line (including the comma issues at the end, see Troubleshooting).
- **To add an account:** copy a line and change the key and URL.

Supported keys: `instagram`, `facebook`, `tiktok`, `messenger`, `snapchat`, `telegram`. Any other key shows a generic globe icon.

---

## Step 2: Add your photo

1. Put your photo in the same folder as `nfc-card-v5.html`.
2. Name it exactly as written in the `photo` line (for example `pogi.jpg`). File names are case-sensitive on web hosts.
3. If the photo is missing, your initials show instead, so the card never looks broken.

---

## Step 3: Edit on the page (optional)

You can change the card directly on screen without touching the code:

1. Open the page with `?edit` at the end of the address, for example `https://yourdomain.com/index.html?edit`.
2. Tap the name, title, company, or contact details to edit them.
3. Tap an icon to change its link. Tap the photo to change it.
4. Tap **Save** to keep changes on that device.
5. Tap **Copy settings** to copy your info, then paste it over `DEFAULT_CARD` in the file and upload again. This makes the change permanent for everyone.
6. Tap **Reset** to go back to the info in the file, or **Exit** to leave edit mode.

**Important:** Changes saved with **Save** only appear on the device where you made them. Visitors always see the info in the file.

---

## Step 4: Upload to your domain

1. Rename `nfc-card-v5.html` to `index.html`. This makes it the main page of your domain.
2. Upload `index.html` and `pogi.jpg` to your hosting, usually into the `public_html` folder (or the root folder of your domain).
3. Open your domain in a browser to check that it loads.

Tips for hosting:
- Upload both files together into the same folder.
- If you already have a page on your domain, use a different name, such as `card.html`, and visit `yourdomain.com/card.html`.

---

## Step 5: Program your NFC card

Most blank NFC cards are programmed with a free app.

1. Install an NFC writing app on your phone, such as **NFC Tools** (Android and iPhone).
2. Choose **Write** and add a record of type **URL**.
3. Enter your card link, for example `https://yourdomain.com`.
4. Hold the card against the back of your phone and write.
5. Test it by tapping the card with another phone. The card page should open.

If the NFC card does not open the page, check that the link is correct and that the card is held close to the phone.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Page looks plain, no colors | Check that the file is saved as UTF-8 and that the `<style>` section was not deleted. |
| Photo does not show | Check the file name and capital letters. It must match the `photo` line exactly, and the file must be in the same folder. |
| An icon opens a broken page | The link is wrong. Replace `yourusername` with your real username. |
| Removing a social line broke the page | Each line except the last one needs a comma at the end. Keep commas between lines. |
| Save Contact does nothing on some browsers | Try a different browser. Save Contact works best in Chrome or Safari. |
| Edits disappear after refresh | You used Save only. Use **Copy settings** and paste into the file, then upload. |
| Share button copies instead of sharing | Your browser does not support the share menu. The link is copied for you to paste. |
| QR code does not appear | Check that the phone has internet access. The QR code library loads from the internet. |

---

## Good to know

- **No backend:** the card is a single page with no database. Everything is in the file, so it is free to host on any basic web hosting.
- **Privacy:** the card does not collect any visitor data. Edits made with `?edit` stay on the device where they were made.

---

## Quick checklist before you share

- [ ] Name, title, company, phone, and email are correct
- [ ] Website is your real domain
- [ ] Every social link opens your real profile
- [ ] Photo file is uploaded and shows on the card
- [ ] Page is uploaded and opens on your domain
- [ ] NFC card is written with your domain link and tested with a phone
- [ ] QR code opens the correct page
