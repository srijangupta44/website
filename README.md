# Healing Horizon

Healing Horizon is an information website for people exploring online counseling and mental health support, including relationship, family, parenting, and workplace concerns.

This is a self-contained, responsive static site. It has no build step, runtime package dependencies, backend, or externally hosted images, fonts, or scripts.

## Run locally

With Python 3 installed, open a terminal in this folder and run:

```powershell
python -m http.server 8000
```

Then visit <http://localhost:8000>. Stop the server with `Ctrl+C`.

## Set contact details before publishing

In `index.html`, update the `SITE_CONTACT` object near the end of the file:

```js
const SITE_CONTACT = {
  email: "your-published-contact@example.com",
  whatsapp: "91XXXXXXXXXX"
};
```

Use an email address intended for public inquiries and a WhatsApp number in international format with country code. Leave either value empty if that contact method should not be shown. The page does not collect or send form submissions.

Review the wording, support information, privacy practices, and any client feedback before publishing. Only add real practitioner details or client stories that Healing Horizon is authorized to share.

## Deploy

### GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the branch containing the site and the repository root (`/`) as the folder, then save.
5. Open the published URL shown in the Pages settings.

### Netlify

For a quick manual deploy, sign in to Netlify, choose **Add new site → Deploy manually**, and drag this folder (or a ZIP containing `index.html`) into the upload area. Netlify will provide a public URL. For automatic updates, connect the GitHub repository and set the publish directory to the repository root; no build command is needed.
