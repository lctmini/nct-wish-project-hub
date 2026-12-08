# NCT WISH Project Hub

Static HTML + Supabase JS v2 frontend.

## Files
- `index.html`: public project directory; no public login.
- `admin.html`: admin login and dashboard.
- `config.js`: Supabase URL and browser publishable key.

## Deploy to Vercel
1. Put all three files in the same GitHub repository/root folder.
2. Push to the branch connected to your existing Vercel account.
3. Redeploy. The site root opens `index.html`; admin is at `/admin.html`.

## Important security notes
- `config.js` contains only the Supabase publishable key, which is designed for browser use.
- Never put a Supabase secret key, service_role key, or database password in frontend files.
- Public access depends on the RLS policies already created in Supabase.
- Admin access depends on the authenticated user's UUID being present in `public.admin_users`.
- Enable Email/Password sign-in in Supabase Authentication providers.
- Configure the Supabase Auth Site URL and Redirect URLs to include your Vercel domain before using production login.

## Current feature scope
- Public member filters include pair projects when either selected member is part of the pair.
- Public goal display reads current_amount and target_amount from Supabase.
- Admin can sign in, create/edit/delete projects, manage member associations, add goals, edit goal targets/current amounts, and view donation update history.
- Project deletion cascades to goals and project-member links.
- The initial project data is seeded separately in Supabase.
