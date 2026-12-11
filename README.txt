LISTING PRICE ADVISOR — STANDALONE PWA

Files:
- index.html: the complete app (markup, styling, and JavaScript in one file)
- manifest.webmanifest: install metadata
- sw.js: tiny app-shell service worker; DeepSeek requests are not cached
- icons/: reused icons from your supplied PatchChat PWA

Run it:
1. Upload the extracted folder to any static web host with HTTPS, or serve it from localhost while testing.
2. Open the app in a modern browser.
3. Select “DeepSeek key” and enter your API key. It is stored in this browser's localStorage and sent directly from the browser to DeepSeek on AI requests.
4. Paste one or more for-sale listings, extract them, review/edit the fields, then fill in the unpriced subject property and request an estimate.

PWA installation and service workers require HTTPS (except localhost). Opening index.html as a file may show the app, but browser install/offline features usually will not work. For example, from this folder run: python3 -m http.server 8080, then open http://localhost:8080.

Security and privacy: this is a client-only prototype like the supplied PatchChat. Anyone with access to the same browser profile may be able to inspect its localStorage. Avoid shared/public computers. The pasted content and API key are sent from the browser directly to api.deepseek.com. The app does not send data to a separate app backend. The API key is not included in this ZIP.

Scope: outputs are listing-price advice derived from asking-price listings, not a transaction/deal-price estimate. Real listings may be inflated or duplicated. Verify comps and use professional judgment. AI features require an internet connection; only the app shell is cached.
