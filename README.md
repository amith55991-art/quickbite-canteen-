# QuickBite Canteen — Deployment Package

A Flask + SQLite canteen ordering website based on the supplied `quickbite_diner.py`.

## Included
- Home, searchable menu, cart and order token
- UPI QR display using the configured UPI ID
- Public live order board
- Password-protected staff/kitchen dashboard
- Server-side menu/quantity validation and total calculation
- Gunicorn production server configuration

## Deploy on Render
1. Create a GitHub repository and upload all files in this folder.
2. In Render, choose **New → Blueprint** and select that repository.
3. Render reads `render.yaml`. Create the service.
4. Set the `STAFF_PASSWORD` environment variable to a strong, unique password.
5. Review `CUSTOM_UPI_ID` and replace it with the canteen's verified UPI ID.
6. Deploy. Open the generated `onrender.com` URL.

The Blueprint configures a persistent disk at `/var/data` for the SQLite database. Persistent disks may require a paid Render service plan; without persistent storage, orders can be lost when the host restarts or redeploys.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Set environment variables before starting:
```bash
# macOS/Linux
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
export STAFF_PASSWORD="choose-a-strong-password"
export CUSTOM_UPI_ID="yourverifiedupi@bank"
python quickbite_diner.py
```

On Windows PowerShell:
```powershell
$env:SECRET_KEY = "paste-a-long-random-secret"
$env:STAFF_PASSWORD = "choose-a-strong-password"
$env:CUSTOM_UPI_ID = "yourverifiedupi@bank"
python quickbite_diner.py
```
Then open http://127.0.0.1:5000.

## Important payment limitation
The current project creates an order after the customer clicks **“I Have Paid — Confirm”**. It does **not** verify a payment with a bank, UPI provider, or payment gateway. The QR is a payment request/display only. Before using this for real customer payments, integrate a payment gateway (for example, Razorpay) and create orders only after a verified server-to-server payment callback/webhook. Do not treat the customer's click as proof of payment.

## Before going live
- Replace the sample UPI ID with the canteen's actual UPI ID.
- Set a strong `STAFF_PASSWORD` and keep `SECRET_KEY` private.
- Test a small order end-to-end and verify that the staff dashboard works.
- Add a real payment gateway before accepting live online payments.
- The menu and opening hours should be checked by the canteen owner.
