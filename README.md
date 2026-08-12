# Bluebay Minerals & Export LLP — Razorpay Checkout

Secure checkout website: Google Pay / UPI, cards (Visa · Mastercard · Amex · RuPay),
card EMI, crypto info section, EMI calculator, and an embedded Google Map.

## Files

| File | Purpose |
|---|---|
| `bluebay-razorpay-checkout.html` | The checkout page (front end) |
| `server.js` | Node/Express backend — creates orders, verifies signatures |
| `package.json` | Dependencies and start script |
| `render.yaml` | Render Blueprint for one-click deploy |

## Deploy to Render (about 10 minutes)

1. **Push these 4 files to a GitHub repo** (public or private).
2. Sign in at [render.com](https://render.com) with GitHub.
3. Click **New → Blueprint**, select your repo. Render reads `render.yaml`
   and creates the web service automatically.
4. When prompted, paste your environment variables:
   - `RAZORPAY_KEY_ID` → from Razorpay Dashboard → Settings → API Keys (Test Mode)
   - `RAZORPAY_KEY_SECRET` → same screen
5. Wait for the deploy to finish. Render gives you a live URL like
   `https://bluebay-checkout.onrender.com` — open it, the site is live.
6. In `bluebay-razorpay-checkout.html`, replace `rzp_test_YOUR_KEY_ID` with your
   actual Test Key ID, commit, and push — Render auto-redeploys.

No other config needed: the page auto-detects its own URL, so the same code
works on localhost and on Render.

## Test a payment

- Open your Render URL, enter an amount, click **Pay Securely**.
- Razorpay Test Mode shows a mock bank page — choose **Success**.
- You should see "Payment successful & verified".
- Test card (if testing card flow): `4386 2894 0766 0153`, any future expiry,
  any CVV, OTP `1111`.

## Run locally instead

```bash
npm install
export RAZORPAY_KEY_ID=rzp_test_XXXX
export RAZORPAY_KEY_SECRET=your_secret
node server.js
# open http://localhost:3000
```

## Go live (real money)

1. Complete KYC in the Razorpay Dashboard.
2. Switch Dashboard to **Live Mode**, generate **Live API Keys**.
3. Update the two Render environment variables and the Key ID in the HTML.
4. Enable **auto-capture**: Dashboard → Account & Settings → Payment Capture.
5. Enable payment methods (UPI/Google Pay, cards, **card EMI**) under
   Account & Settings → Payment Methods.
6. Add a **webhook** (Dashboard → Webhooks) pointing to your Render URL for
   server-side payment confirmation.

## Customize

- **Map**: edit the iframe `q=` parameter in the HTML to your office address.
- **Crypto**: replace the placeholder wallet addresses in the HTML.
- **EMI rates**: the calculator is indicative; real EMI offers come from the
  customer's bank via Razorpay.
