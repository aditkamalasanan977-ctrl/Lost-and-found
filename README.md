# FindIt — Campus Lost & Found (Vercel + Supabase)

This version keeps the original FindIt visual design and replaces browser-only `localStorage` with Supabase cloud services. It is a static website: Vercel hosts the files, while Supabase provides authentication, PostgreSQL, and image storage. There is no Flask server or MySQL server to maintain.

## Features

- Student sign-up, sign-in, and sign-out using Supabase Auth
- Public lost/found report listing, search, category and type filters
- Signed-in students can publish reports and optionally upload a photo
- Signed-in students can submit claim/contact requests for another user's report
- Admin dashboard to update report status, delete reports, and review/update claim requests
- Responsive layout retained from the original FindIt prototype
- Supabase Row Level Security (RLS) policies included in `schema.sql`

## 1. Create your Supabase project

1. Create a project at https://supabase.com/ and wait for it to finish provisioning.
2. Open **SQL Editor** in the Supabase dashboard.
3. Open `schema.sql` from this project, copy all its contents, paste into SQL Editor, and run it.
4. Go to **Project Settings → API** (or **Data API**) and copy the Project URL and the publishable/anon client key.
5. In **Authentication → URL Configuration**, set the Site URL to your eventual Vercel URL. During local testing, add `http://localhost:3000` to Redirect URLs.
6. For a student demo, decide whether to keep email confirmation enabled. If enabled, users must confirm their email before their first sign-in.

## 2. Connect the website to Supabase

Open `index.html` and replace the two placeholders near the top of its JavaScript module:

```js
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

Use the Supabase Project URL and the **publishable/anon** client key only. Never put a `service_role` or secret key in frontend code, GitHub, or Vercel client-side environment variables.

## 3. Test locally

This is a static site and should be served over HTTP (rather than opening the HTML file directly). From the project folder, run one of these:

```bash
python -m http.server 3000
```

Then visit http://localhost:3000.

Or use the VS Code Live Server extension. Create a student account, confirm the email if required, sign in, publish a report, upload a photo, and submit a claim from a second account.

## 4. Make an admin account

1. Register your account through the website and confirm your email if confirmation is enabled.
2. In Supabase **SQL Editor**, run this command with your exact registered email:

```sql
update public.profiles p
set role = 'admin'
from auth.users u
where p.id = u.id
  and lower(u.email) = lower('your-email@example.com');
```

3. Sign out and sign in again so FindIt reloads your profile role. The Admin button will appear.

Do not let users choose their own role in the sign-up form. Role promotion must be done only by a trusted project administrator.

## 5. Deploy to Vercel

1. Create a GitHub repository and upload the contents of this folder (not the ZIP itself).
2. Sign in to https://vercel.com/ and choose **Add New → Project**.
3. Import the GitHub repository. No build command is required; leave the framework preset as **Other** and deploy the static site.
4. Add your Vercel domain to Supabase **Authentication → URL Configuration** as the Site URL and an allowed Redirect URL.
5. Redeploy if you change the website files.

The included `vercel.json` sets `index.html` as the entry page and adds basic security headers.

## Database and privacy notes

- Report cards are publicly readable and do not expose a reporter's email address.
- Claim request details are visible only to the claimant, the report owner, and admins through RLS.
- Public item photos are stored in the `item-photos` bucket. Do not upload IDs, payment cards, or other sensitive documents.
- The browser uses only the publishable/anon key. RLS is the security boundary; never disable it for these tables or the storage bucket.
- This is a student-project starter, not a fully audited production service. Before a real campus launch, add college email-domain restrictions, rate limits/abuse reporting, moderation, email notifications, retention rules, and test all RLS policies with separate student/admin accounts.
- The admin dashboard currently supports global admin moderation. Report owners can read their own claim requests under RLS, but the included dashboard displays the moderation queue only for admins.

## Project files

- `index.html` — complete frontend, including Supabase integration
- `schema.sql` — database tables, triggers, RLS policies, and storage policies
- `vercel.json` — static deployment configuration and headers
- `README.md` — setup and deployment instructions
