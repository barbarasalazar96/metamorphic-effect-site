# Metamorphic Effect Psychotherapy: Website + Blog

This is the full website, plus a blog Barbara can write in from her browser at
`yoursite.com/admin`. No coding is needed once it's set up.

How it works: the site lives on GitHub. Netlify builds and hosts it. When Barbara
publishes a post in the editor, the post is saved to GitHub, and Netlify rebuilds
the site with the new post. That takes about a minute.

---

## One-Time Setup (about 20 minutes)

### 1. Put the project on GitHub
1. Create a free account at github.com if you don't have one.
2. Click **New repository**. Name it `metamorphic-effect-site`, set it to **Private**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip this project. Drag in everything **inside** the `metamorphic-effect-site` folder (`src`, `netlify.toml`, `package.json` and the rest), not the folder itself.
5. Click **Commit changes**. Make sure the branch is called `main`.

### 2. Connect it to Netlify
1. At app.netlify.com, click **Add new project** → **Import an existing project** → **GitHub**, then pick the repository.
2. Netlify reads the settings from `netlify.toml` (build command `npm run build`, publish folder `_site`). Click **Deploy**.
3. When the deploy finishes, open the link Netlify gives you. The site should be live.

If you already deployed the earlier drag-and-drop version, you can delete that old Netlify project after this one works.

### 3. Turn on the blog login
1. In the Netlify project, go to **Project configuration → Identity** and click **Enable Identity**.
2. Under **Registration**, set it to **Invite only**. This is important: it stops strangers from signing up.
3. Under **Services → Git Gateway**, click **Enable Git Gateway**.
4. Go to the **Identity** tab, click **Invite users**, and enter Barbara's email.

### 4. Barbara accepts the invite
1. Barbara opens the invite email and clicks the link. It brings her to the site and asks her to set a password.
2. She's taken to the editor. From then on she logs in at **yoursite.com/admin**.

### 5. Connect the domain
In Netlify, go to **Domain management → Add a domain** and enter
`metamorphiceffectpsychotherapy.com`. Netlify shows the DNS records to add wherever the domain was bought.
Netlify sets up the secure https certificate on its own.

If the domain ends up different, update `"url"` in `src/_data/site.json`. That's what the blog feed and share links use.

---

## Writing A Post (For Barbara)

1. Go to **yoursite.com/admin** and log in.
2. Click **+ Blog Post**.
3. Fill in:
   - **Title**
   - **Publish Date** (defaults to today)
   - **Short Summary**: one or two sentences. Shown on the Blog page and in Google.
   - **Cover Image** (optional): a wide photo works best. Without one, the card shows the butterfly.
   - **Cover Image Description**: a few words describing the photo, for screen readers.
   - **Post**: write here. The toolbar handles headings, bold, links, lists and quotes.
4. Click **Publish → Publish now**. The post is live in about a minute.

To keep working on something later, turn on **Save As Draft**. It stays hidden from the site until that toggle is turned off.

To edit or delete a post, open it from the list, change it, and publish again (or use **Delete entry**).

There's a sample post called "How To Use This Blog (Delete Me)". It's a hidden draft. Delete it whenever.

Every post automatically ends with a short "general information, not therapy" note, crisis numbers, and a button to book a free consultation.

---

## Where Things Live

| What | Where |
|---|---|
| Homepage | `src/index.html` |
| Styles | `src/css/site.css` |
| Blog posts | `src/blog/posts/` (one file per post) |
| Post page layout | `src/_includes/layouts/post.njk` |
| Blog list page | `src/blog/index.njk` |
| Editor settings | `src/admin/config.yml` |
| Uploaded blog images | `src/img/blog/` |
| Blog feed | `/blog/feed.xml` |

## Trying It On A Computer (Optional)

You need Node 20 or newer.

```
npm install
npm start          # site at http://localhost:8080
npm run cms        # in a second window: lets /admin work locally without logging in
```

## Before Going Live

- Have Ilyse Kennedy, LPC-S, review the site. Texas requires the supervisor's name on advertising, and it's in the footer.
- Have Barbara check the promises in "With Me", the Teens & Parents wording, the crisis-related specialties, and that the free consultation can be booked in SimplePractice.
