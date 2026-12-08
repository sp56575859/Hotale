# TableTap setup: Feature 1 (table QR codes and visits)

You need two files: `index.html` and `setup.sql`. Allow about 20 minutes.

## 1. Create the database

1. Sign up at supabase.com and create a **New project**. Pick a region near your restaurant. Keep the **Data API** turned on. Save the database password.
2. Open **Authentication > Users > Add user > Create new user**. Enter your email and a strong password. Tick **Auto Confirm User** if you see it.
3. Open **SQL Editor**. Paste everything from `setup.sql`.
4. At the very bottom, replace `your-email@example.com` with the email from step 2, and `My Restaurant` with your restaurant name.
5. Press **Run**. If Supabase asks you to confirm, confirm. The result should say **Owner set up**.
6. Recommended: under **Authentication > Sign In / Providers**, turn off new user sign-ups.

## 2. Add your two values to the page

1. In Supabase, press **Connect** (or open **Project Settings > API Keys**). Copy the **Project URL** and the **Publishable key** (starts with `sb_publishable_`).
2. Open `index.html` in Notepad (or any text editor). Near the top, replace `https://YOUR-PROJECT.supabase.co` and `sb_publishable_YOUR-KEY`. Save.

**Never paste the secret key.** The page refuses to run with it, but if you upload it, delete that key in Supabase at once.

Menu names in Supabase change from time to time. If you can't find one, tell me what you see.

## 3. Put it online

1. Go to app.netlify.com/drop and drag `index.html` onto the page. Keep the file name `index.html`.
2. Sign up or log in straight away to **claim** the site. An unclaimed site is removed.
3. If you want a nicer address, change the site name **now, before printing any QR codes**. The address is stored inside every code.
4. Open your address and sign in with the email and password from step 1.

## 4. Test on real phones before printing everything

| Do this | You should see |
|---|---|
| Add tables, press **Manage** on Table 1, scan the code with a phone camera | The phone shows "Table 1" and your restaurant name |
| Scan the same code with a second phone | Both say 2 phones are sharing one visit |
| Look at the dashboard | Table 1 shows "In use" |
| Press **Close visit** | Within about 10 seconds both phones say the visit has ended |
| Press **Turn code off**, then scan | "This code is not active" |
| Turn it on, press **Make new code**, scan the old picture | The old code no longer works |
| Print one card and scan it from paper | It opens the right table |

If anything differs, send me a screenshot and what you did.

## Good to know

- **Supabase free plan:** a project with very little activity for 7 days is paused. Press **Resume project** in Supabase to bring it back.
- **Netlify free plan:** each upload uses part of a monthly allowance (roughly 20 uploads a month), so upload only when something has changed.
- **Idle tables:** a visit closes by itself after 120 minutes with no one opening or reloading the page. Change this in **Settings**.
- **Next features:** you will get a new `setup.sql` and `index.html`. Run the SQL again (you don't need to change the email), re-enter your two values, and upload. Your tables and QR codes stay the same, as long as the web address stays the same.
