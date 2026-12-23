# Our Ripken Cards — setup guide

A small private website for you and your dad: 174 Topps Cal Ripken Jr. cards
to check off, front and back photos, a memory for each card, and an
"Add a card" button that fills itself in from a Trading Card Database link.
It's built for phones first, and it's shared, so when one of you checks a
card off, the other sees it.

**What it costs:** nothing for two people. Firebase (Google) handles the
login and the database on its free "Spark" plan. Netlify hosts the web
page for free.

**Time needed:** about 20–30 minutes, once. No coding.

```
ripken-site/
├── public/            ← the website itself (this is the folder you upload)
│   ├── index.html
│   ├── config.js      ← you paste your Firebase settings in here (step 2)
│   ├── cards.json     ← the starting list of 174 cards
│   ├── manifest.json, icon-*.png   ← home-screen icon
├── firestore.rules    ← who is allowed in (step 4)
├── firebase.json      ← only needed for the optional Option B in step 5
└── README.md          ← this guide
```

---

## Step 1 — Create a free Firebase project

1. On a computer, go to **https://console.firebase.google.com** and sign in
   with a Google account.
2. Click **Create a project**. Name it something like `our-ripken-cards`.
3. Google Analytics: you can turn it **off**. It isn't needed.
4. Wait for it to finish, then click **Continue**.

## Step 2 — Connect the website to the project

1. On the project's home page, click the **web icon `</>`** ("Add app" → Web).
2. Give it a nickname like `Ripken site`. Leave "Firebase Hosting"
   **unchecked**, then click **Register app**.
3. Firebase shows a block of code with `const firebaseConfig = { ... }`.
   Copy just the part from `{` to `}`.
4. Open `public/config.js` in any text editor (Notepad, TextEdit).
   Replace `null` on the line `export const firebaseConfig = null;` with what
   you copied. It should end up looking like the example in that file.
5. Optional: in the same file, fill in `names` so the site says
   "Checked off by Dad" instead of an email address.
6. Save the file.

> The values in `firebaseConfig` aren't secret passwords. They only tell the
> site which project to talk to. The rules in step 4 are what keep strangers out.

## Step 3 — Turn on login and create two accounts

1. In the left menu: **Build → Authentication → Get started**.
2. Under **Sign-in method**, choose **Email/Password**, switch it **on**, and
   click **Save**. Leave "Email link" off.
3. Open the **Users** tab and click **Add user** twice:
   - your email + a password
   - your dad's email + a password he'll remember
   
   (There's no sign-up page on the site on purpose. Only the accounts you add
   here can sign in.)

## Step 4 — Create the database and lock it down

1. In the left menu: **Build → Firestore Database → Create database**.
2. Pick a location near you (for example `nam5 (United States)`), then choose
   **Start in production mode**, and click **Create**.
3. Open the **Rules** tab. Delete what's there and paste in everything from
   `firestore.rules` in this folder.
4. In the pasted rules, change `you@example.com` and `dad@example.com` to the
   two emails from step 3, in **lowercase**.
5. Click **Publish**.

## Step 5 — Put the website online

**Option A: Netlify Drop (easiest, no software to install)**

1. Make a free account at **https://app.netlify.com/signup** first. Sites
   dropped without an account are deleted after about an hour.
2. Go to **https://app.netlify.com/drop** and drag the **`public`** folder
   (not the whole `ripken-site` folder) onto the page.
3. In a few seconds you get an address like
   `https://wonderful-something-12345.netlify.app`. You can rename it under
   **Site configuration → Change site name** (e.g. `ripken-cards`).
4. **Important:** back in Firebase, go to **Authentication → Settings →
   Authorized domains → Add domain**, and add your Netlify address without
   the `https://` (e.g. `ripken-cards.netlify.app`). Login won't work until
   you do this.

To update the site later (for example, a new version from Claude), open the
site in Netlify, go to **Deploys**, and drag the new `public` folder onto the
upload area there.

**Option B: Firebase Hosting (if you're comfortable with a terminal)**

```
npm install -g firebase-tools
firebase login
firebase use --add            # choose your project
firebase deploy               # publishes public/ and firestore.rules
```

Your site will be at `https://<project-id>.web.app`. This domain is already
authorized for login.

## Step 6 — First sign-in

1. Open your site address and sign in with **your** account.
2. The first time anyone signs in, the site loads the 174 cards into the
   database by itself. This takes a few seconds.
3. Check off a card, then sign in on another phone, and you'll see it there too.

## Step 7 — Put it on Dad's phone like an app

Text him the link, then on his phone:

- **iPhone (Safari):** open the link → tap the **Share** button (square with
  an arrow) → **Add to Home Screen** → **Add**.
- **Android (Chrome):** open the link → tap the **⋮** menu → **Add to Home
  screen** (or **Install app**).

He signs in once and stays signed in. It opens full-screen from his home
screen with its own icon.

---

## Good to know

- **Label numbers** match the 0001–2000 sticker roll. Open a card, tap
  **Use 0001** (it offers the number after the highest one used) and **Save**.
  To find a card by its label, search `0147` or `label 147`.
  Use **Labelled** and **Not labelled** to see what's left. A number that is
  already on another card shows an error and won't save.
- **Dashboard** shows how much of the list you have, what still needs a label or
  photo, and how many checked-off cards are confirmed with both. Tap a line to
  see those cards.
- **Taking photos:** open a card on your phone and tap **Take front photo** or
  **Take back photo**. **Choose a picture** uses one already on the phone.
- **Photos** are shrunk and stored in the database, so they don't need
  Firebase Storage, which needs a paid plan. The free plan's 1 GB of database
  space holds a few thousand card photos.
- **Forgot password?** Use the link on the sign-in page. Firebase emails a
  reset link. (Check the spam folder.)
- **Adding a third person** (a grandkid, say): add them under
  Authentication → Users, add their email to the list in the Rules tab, and
  click Publish.
- **Try it before setup:** if `config.js` still says `null`, the site runs in
  **demo mode**. Everything works, but changes are saved only on that device.
  You can drop the folder on Netlify right away to see it on your phone.
  Demo mode doesn't work by double-clicking `index.html` on your computer.
  It has to be opened from a web address.
- **Dad's checklist** (`public/dad-checklist.json`) is the old printed and
  handwritten list, typed up and matched to Trading Card Database. After you
  upload the new `public` folder, sign in and tap **Add Dad's checklist** once.
  It adds missing cards and checks off the ones he marked. It never unchecks a
  card or changes notes and photos. Any card it adds can be removed from its page.
- **The card list** comes from collector checklists and isn't every Topps
  card ever made. Use **+ Add** on the site for anything missing. Card links
  go to Trading Card Database where known; otherwise they go to a
  SportsCardsPro picture search.
