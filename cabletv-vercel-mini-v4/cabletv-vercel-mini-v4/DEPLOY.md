# Deploy on Vercel (v4)

## 1. Upload
1. Unzip this folder and push it to a GitHub repository (the folder contents at the repository root).
2. On vercel.com choose **Add New > Project**, import the repository.
3. Framework Preset: **Other**. Leave Build Command, Install Command and Output Directory empty (`vercel.json` already sets them). Click **Deploy**.
   Or from a terminal: `npx vercel --prod`.

## 2. What works with no setup
Open the link on any phone, tablet or computer. These sign-ins are checked by the server and need no database:
- Admin: `admin` / `mypassword`
- Customer: `user01` / `mypassword01`, and the demo customers `cbkavin`, `cbaakash`, `cbarul`, `cbarun`
- Staff: `cbstaff01` to `cbstaff06` (passwords `staff01` to `staff06`)

Paying with a screenshot, requests and notifications work on every device. They are saved in that browser, so another device starts from the sample data.

## 3. Optional: change the logins (Project > Settings > Environment Variables)
`ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_RECOVERY_CODE`, `USER_USERNAME`, `USER_PASSWORD`, `STAFF_USERNAME`, `STAFF_PASSWORD`, `SESSION_SECRET` (any long random text). Redeploy after changing them.

## 4. Optional: Upstash Redis
Customer sign-up, admin-created staff accounts and the admin password reset need storage. On Vercel: **Storage > Create > Upstash for Redis**, connect it to this project (it adds `KV_REST_API_URL` and `KV_REST_API_TOKEN`), then redeploy. Without it those actions show "Storage is not connected" and everything else keeps working.
