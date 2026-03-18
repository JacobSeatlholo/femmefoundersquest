# Femme Founders Quest — Landing Page

Zero-dependency, static HTML landing page. Deploy to Vercel in under 5 minutes.

---

## Deploy to Vercel (3 steps)

### Option A — GitHub (recommended)

1. Create a new GitHub repo and push these two files:
   - `index.html`
   - `vercel.json`

2. Go to [vercel.com](https://vercel.com) → **Add New Project** → Import your GitHub repo

3. Click **Deploy** — Vercel auto-detects the static site. Done.

Your site will be live at `https://your-project.vercel.app`
To use your custom domain (femmefoundersquest.com), go to **Project Settings → Domains** in Vercel.

---

### Option B — Vercel CLI (fastest)

```bash
npm i -g vercel
cd /path/to/your/folder
vercel
```

Follow the prompts. Live in ~30 seconds.

---

## Connect an Email Provider

The forms currently log emails to the browser console. To actually capture leads, replace the `console.log` lines in the `<script>` block with one of:

### ConvertKit (recommended for creators)
```javascript
// Replace console.log('Hero signup:', email) with:
fetch('https://api.convertkit.com/v3/forms/YOUR_FORM_ID/subscribe', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ api_key: 'YOUR_API_KEY', email: email })
});
```

### Mailchimp
```javascript
// Use Mailchimp's embedded form or a serverless proxy
// See: https://mailchimp.com/developer/marketing/api/list-members/
```

### Kit / Beehiiv / Brevo
Each has a simple POST endpoint. Ask Claude to write the integration once you pick your provider.

---

## Customise

| What | Where in index.html |
|------|---------------------|
| Headline copy | Search `hero-h1` |
| Stats (3%, 63%, 2400+) | Search `hero-stat-num` |
| Pillar descriptions | Search `pillar-text` |
| Testimonials | Search `proof-card` |
| Brand colors | `:root` CSS variables at top |
| Nav links | Search `nav-links` |
| Footer email | Search `hello@femmefoundersquest.com` |

---

## File Structure

```
/
├── index.html      ← Everything. One file.
├── vercel.json     ← Vercel routing + security headers
└── README.md       ← This file
```

No build step. No node_modules. No framework. Pure HTML/CSS/JS.
