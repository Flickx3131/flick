# OpenHub setup
1. Create a Supabase project. Run supabase/schema.sql once in the SQL Editor. Keep email confirmation on.
2. Register on the site, then make yourself the only admin:
   update profiles set role='admin', age_verified=true where id=(select id from auth.users where email='YOU@EXAMPLE.COM');
3. Local: copy .env.example to .env, fill it in (anon key only, never service_role), then `npm install && npm run dev`.
4. Vercel: push to GitHub, import the repo (preset: Vite), add the four VITE_ variables, deploy.
5. In Supabase Auth, URL Configuration, set the Site URL to your Vercel address.

## Before launch
- Test with a second account: no plan cannot post or upload; expired plan cannot; unverified cannot view the feed.
- Verify each person's age and identity before "Mark age verified". The app does not check ID itself.
- Payments are approved by hand. Match each reference against your payment records. Do not use Throne: its terms bar gifts given for access.
- Check that Throne, Vercel and Supabase terms allow your content and use.
- Add terms of service, a privacy policy and a takedown process.
