# ADIMEN GROUP — Pixel Arcade Creative Studio

## Run locally
```bash
npm install
npm run dev
```

## Latest corrections
- Removed the boxed “WE TURN IDEAS INTO CONTENT / PEOPLE CAN'T IGNORE” statement from the homepage.
- Replaced role-label speech panels with short, natural conversation-style dialogue for Ravi, Nidhi and Priyanshu.
- Adjusted speech bubble width, alignment, spacing and responsive sizing to keep bubbles beside their own character without colliding.
- Updated team-card and page-hero dialogue to use conversational lines.
- Expanded the Work page from four to seven linked capability tiles:
  1. Video Editing
  2. Meta Ads
  3. Original Posters
  4. Social Media Management
  5. AI Creatives
  6. Social Media Strategy
  7. Weekly Reports
- Work tiles link to the relevant Instagram examples/profile links already supplied.
- The tiles are presented as service capabilities, not fabricated client case studies.

## Original character assets preserved
- `public/assets/ravi.png`
- `public/assets/nidhi.png`
- `public/assets/priyanshu.png`

## Contact
- `gta6editzzz@gmail.com`
- `9990420256`

## Contact form (sends to WhatsApp)
Submitting the form on `/contact` opens WhatsApp (app or web) with the visitor's name, service, optional email and project details pre-filled, addressed to `+91 99904 20256`. The visitor taps **Send** in WhatsApp to deliver it. To change the number, edit `WHATSAPP_NUMBER` in the Contact section and `WHATSAPP_URL` / `PHONE_TEL` at the top of `src/App.jsx`.

## Deploying
- `npm install` then `npm run build`; upload the `dist/` folder, or connect the repo to Netlify or Vercel.
- `public/_redirects` (Netlify) and `vercel.json` (Vercel) make direct links like `/contact` work on refresh.
- Phone and WhatsApp numbers live at the top of `src/App.jsx` (`PHONE_TEL`, `WHATSAPP_URL`).
