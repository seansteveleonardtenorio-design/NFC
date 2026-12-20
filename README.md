# NFC Digital Card (No Domain Needed)

A single-file digital business card. Tap your NFC card or scan the QR code, and the page opens with your name, contact details, social links, and a Save Contact button.

This guide uses **free hosting**, so you do not need to buy a domain.

**Main file:** `nfc-card-v8.html`
**Photo file:** `pogi.jpg` (must be in the same folder)

---

## What the card includes

- Your name, job title, and company
- Phone, email, and website rows (tap to call, email, or visit)
- Social icons that orbit your photo in a 3D ring, in full brand colors
- **Save Contact** button that adds you to the phone's contacts
- **Share** button that opens the phone's share menu
- **QR code** button for people who can't tap the card
- Works on phones, tablets, and computers

---

## Step 1: Add your info

Open `nfc-card-v8.html` in a text editor (Notepad, VS Code, etc.). Find this section:

```
const DEFAULT_CARD = {
```

| Line | What to put |
|---|---|
| `name` | Your full name |
| `title` | Your job title |
| `company` | Your company or "Freelance" |
| `photo` | Your photo file name, like `"pogi.jpg"`. Leave `""` to show initials |
| `phone` | Your phone number with country code |
| `email` | Your email address |
| `website` | Any link you want to show. You can leave the placeholder or use your free hosting link later |

### Social links

Each account is one line:

```
{ key: "instagram", label: "Instagram", url: "https://www.instagram.com/yourusername" },
```

- **Change a link:** replace the URL.
- **Remove an account:** delete its whole line. Keep the commas between the other lines.
- **Add an account:** copy a line and change the key and URL.

Supported keys: `instagram`, `facebook`, `tiktok`, `messenger`, `snapchat`, `telegram`. Any other key shows a globe icon.

Replace every `yourusername` with your real username. Any link still showing `yourusername` will open a broken page.

---

## Step 2: Add your photo

1. Put your photo in the same folder as `nfc-card-v8.html`.
2. Name it exactly as in the `photo` line (for example `pogi.jpg`). File names are case-sensitive.
3. If the photo is missing, your initials show instead.

---

## Step 3: Preview on your computer

1. Double-click `nfc-card-v8.html` to open it in your browser.
2. Check that your info, photo, and social icons look right.
3. Click each icon and contact row to make sure the links open.

Note: the QR code and Share button work best once the page is online (Step 4).

---

## Step 4: Put the card online for free

Choose **one** of these options. Option A is the fastest.

### Option A: Netlify Drop (easiest, no account needed to start)

1. Put `nfc-card-v8.html` and `pogi.jpg` in one folder.
2. Rename `nfc-card-v8.html` to `index.html`.
3. Go to **app.netlify.com/drop** in your browser.
4. Drag the whole folder onto the page.
5. Netlify gives you a free link such as `https://random-name.netlify.app`.
6. Open the link to check the card.

To keep the link or change the name later, create a free Netlify account and claim the site. You can then pick a name like `yourname.netlify.app`.

### Option B: GitHub Pages (free, needs a GitHub account)

1. Create a free account at github.com and make a new public repository.
2. Upload `index.html` and `pogi.jpg` to it.
3. Go to **Settings > Pages**, choose the main branch, and save.
4. Your link will look like `https://yourusername.github.io/repository-name/`.

### Option C: Cloudflare Pages (free, needs a Cloudflare account)

1. Create a free account and open **Workers & Pages**.
2. Choose to create a Pages project and upload the folder with `index.html` and `pogi.jpg`.
3. Your link will look like `https://project-name.pages.dev`.

---

## Step 5: Set your link as the card's website (optional)

1. Open the page with your free link.
2. Add `?edit` to the end of the address, for example `https://random-name.netlify.app/?edit`.
3. Tap the website line and type your link.
4. Tap **Save**, then **Copy settings**.
5. Paste the copied text over `DEFAULT_CARD` in `index.html`, then upload the file again.

Changes saved with **Save** only show on that device. The **Copy settings** step makes them permanent for everyone.

---

## Step 6: Program your NFC card

1. Install a free NFC app, such as **NFC Tools**, on your Android or iPhone.
2. Choose **Write**, then add a record of type **URL**.
3. Enter your free link (for example `https://random-name.netlify.app`).
4. Hold the card against the back of your phone and write.
5. Test it by tapping the card with another phone. The card page should open.

Tip: use the full link exactly as it appears in your browser, with `https://` at the start.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Photo does not show | Check the file name and capital letters, and make sure the photo is in the same folder as `index.html`. |
| Page looks plain or broken | Make sure the whole file was copied, including the `<style>` and `<script>` sections. |
| An icon opens a broken page | Replace `yourusername` with your real username in that line. |
| Removing a line broke the page | Keep a comma between every line in the list, except after the last one. |
| QR code does not appear | The QR code needs internet to load. Check your connection, then refresh. |
| NFC card does not open the page | Check the link has `https://` and no typos. Hold the card close to the phone when writing and tapping. |
| Edits disappear after refresh | Use **Save**, then **Copy settings**, and paste into the file, then upload again. |
| Share button copies instead of sharing | Your browser does not support the share menu, so the link was copied for you to paste. |

---

## Important notes

- **Free links can change:** if you skip creating an account, you may not be able to change or keep the link later. Create a free account to keep it. If the link changes, reprogram the NFC card.
- **Privacy:** the card does not collect visitor data. Edits made with `?edit` stay on the device where they were made.
- **Placeholders:** `yourusername` and `https://yourdomain.com` are placeholders. Replace them before sharing.

---

## Checklist before you share

- [ ] Name, title, company, phone, and email are correct
- [ ] Every social link opens your real profile
- [ ] Photo shows on the card
- [ ] Page opens from your free online link
- [ ] QR code opens the correct page
- [ ] NFC card is written with your online link and tested with another phone
