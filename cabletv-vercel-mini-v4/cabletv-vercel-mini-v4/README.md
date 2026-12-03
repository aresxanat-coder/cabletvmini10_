# Cable TV Vercel Mini - Version 4

Mini version of the main project (cabletv-vercel-ready-v10). Version number goes up with every change.
v4 is Vercel-ready: `vercel.json`, `package.json` (Node 20) and `DEPLOY.md` (steps).
v3 added the demo customers and staff (`public/index.html`, `lib/app.js`, `env/staff.env`).

## Demo customers and staff (v3+)
Customers (sign in on the Customer tab; the sign-in page lists them on the side):
| Name | Customer ID | Area | Username | Password |
|---|---|---|---|---|
| Kavin | CUST-1101 | Anna Nagar | cbkavin | kavin@123 |
| Aakash | CUST-1104 | Anna Nagar | cbaakash | aakash@123 |
| Arul | CUST-1105 | K.K. Nagar | cbarul | arul@123 |
| Arun | CUST-1106 | T. Nagar | cbarun | arun@123 |

Staff (one per area, two for Anna Nagar): `cbstaff01` to `cbstaff06`, passwords `staff01` to `staff06`.
On the Staff tab each staff row has a "Username & Password" button that shows the sign-in. The Admin tab shows nothing.
Each customer has their own phone, email, address, plan, bill and area staff. Everything is checked by the server (`lib/app.js`, `env/staff.env`).

## Home page and sign-in changes (v3+)
- **Home page** now shows only the top banner and the services. Channel categories, Cable TV plans, Wi-Fi plans and the billing steps are removed.
- **One clean sign-in page.** Tapping the home page opens it directly. Pick **Customer / Staff / Admin** in the three tabs at the top, enter username and password, with Show password, Forgot password and Sign in.
- **Staff 01 is now a real server login** (`env/staff.env`, `lib/app.js`): username `cbstaff01`, password `staff01`. The admin sees it in the Staff list. Customer and Admin logins are unchanged.
- Forgot password: Customer (mobile + email) and Admin (recovery code) work through the server; Staff passwords are reset by the admin.

## What was new in v2
- Brighter colours and animations: moving gradient hero, floating icons, cards that rise and lift, count-up numbers, growing bars, animated donut charts, shimmering buttons, confetti on a full payment.
- Home page shows the services first (Cable TV, Wi-Fi, Pay easily, Area staff, plans, billing). Tap anywhere on it and you go straight to **Sign in as Customer / Staff / Admin**.
- Sign-in keys: Enter or Shift+Enter in Username goes to Password; Enter or Shift+Enter in Password signs in.
- **Customer**: bill, Pay Now (QR + screenshot with amount; Paid when the amount covers the due), account, area staff, requests, notifications, payment history, plans, optional installation.
- **Staff**: KPIs, pie charts, my areas, customers (search + details), requests (view), registrations and installations, attendance.
- **Admin**: KPIs, revenue bars, area summary, pie charts, customers/staff lists, request and registration decisions, payments (with screenshots), staff accounts and attendance log.
- Tap any pie slice, legend row or area to open a popup with paid / not paid and area-wise details.

## Demo sign-ins
| Role | Username | Password |
|---|---|---|
| Admin | admin | mypassword |
| Customer | user01 | mypassword01 |
| Staff | cbstaff01 | staff01 |

Admin and Customer are checked by the server (`env/admin.env`, `env/user.env`). Staff 01 is checked by the server too (`env/staff.env`). Staff accounts the admin creates still sign in through the server as before.
Dashboards show sample data; requests, payments and notifications are shared between roles in the same browser.

Run: `npm start` (or `start.bat` / `start.sh`), open http://localhost:3000. Vercel: Framework Preset Other.
