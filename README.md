# Bookly Pro V3.1

Static appointment-booking SaaS starter for GitHub Pages and Supabase.

## Setup
1. Create a fresh Supabase project.
2. Run `supabase/schema.sql` in the SQL Editor.
3. In Authentication > Sign In / Providers, enable Email and choose whether email confirmation is required.
4. Add the Project URL and anon/public key to `assets/js/supabase-client.js`.
5. Upload all files to GitHub Pages.
6. Register a new business owner.

The signup UI redirects immediately only when Supabase returns a session. If email confirmation is enabled, it displays the confirmation instruction instead.
