# POSTING.md — talk-to-post flow for TestedByTom

Tom makes posts by talking. He gives the idea and answers questions; Claude does
everything else: writes the page, handles photos, builds, and publishes after
Tom says yes to that specific post. Tom should never have to type, click, drag,
or open a terminal. Read this whole file before starting a post.

## How the site works (checked Dec 11, 2026)

- **Astro 6, static, no content collections.** Every post is a hand-built
  `.astro` page in `src/pages/<section>/<slug>.astro` that imports
  `src/layouts/Layout.astro` and carries its own `<style>` block. There is no
  frontmatter/markdown pipeline — don't introduce one.
- **Hosting:** Netlify. Cloudflare DNS points `testedbytom.com` and `www` at
  `testedbytom.netlify.app` (DNS only, not proxied). Netlify builds from
  `main` with `npm run build` → `dist/`. A push to `main` is what makes a post
  live. Netlify does not post commit statuses to GitHub here, so a push can't be
  confirmed live from GitHub alone (see "After publishing").
- **Build check:** from the repo root, in a terminal: `npm ci && npm run build`.
  It must finish with `Complete!` and list the new page.
- **Sections and their listing page** (a new post needs a card on its section's
  index, or nobody can find it):

| Section | Folder | Listing file | How the card is added |
|---|---|---|---|
| Recipes | `src/pages/recipes/` | `src/pages/recipes/index.astro` | add an object to the `recipes` array (slug, title, tag, description, rating, category, scores) |
| Must-Haves | `src/pages/must-haves/` | `src/pages/must-haves/index.astro` | add an object to the `items` array (slug, title, tag, description, rating) |
| Household Tips | `src/pages/household-tips/` | `src/pages/household-tips/index.astro` | copy one hand-written `<a class="tip-card">` block |
| Projects | `src/pages/projects/` | `src/pages/projects/index.astro` | add an object to the `projects` array (slug, title, description, status, updated, tags) |
| Drones | `src/pages/Drones.astro` | single page | edit in place |

New posts go at the **top** of the array / grid (newest first) unless Tom says
otherwise. The homepage (`src/pages/index.astro`) only links to sections, so it
needs no change for a normal post.

## Netlify costs (from Tom's May 2026 chats)

Tom's Netlify team (tomp714) is on the credit-based Pro plan (checked Dec 11,
2026), shared with f1delta, Kalli's sites, MDS and textbreadcrumbs. Every
production deploy (every push to `main`) costs 15 credits; branch deploys and
deploy previews cost 0. Big photos cost bandwidth credits. If the pool hits 0,
every site on the team pauses. He ran low in May 2026. So:
- **Batch publishes.** Each post still needs its own yes, but once approved,
  hold it with any other approved posts and push them to `main` together,
  unless Tom says to put one up right away. Ask him once how he wants a given
  batch handled; don't push doc-only or tiny changes to `main` on their own.
- Always shrink photos (step 3). Never commit an iPhone original.

## Site rules that every post must keep

- Voice: Tom's, first person, plain and honest. Tagline: "If it was bad, I'll
  tell you." No sponsored or affiliate framing.
- **Every recipe is allium-free: no garlic, no onions, no onion/garlic powder.**
  If Tom's recipe has them, ask before writing it.
- **Ratings come only from Tom's own words.** Never invent a score, a verdict or
  an experience. If a score is missing, ask; if a category doesn't apply, use
  N/A (`null`), like the creamer's "Cooking Ease".
- Recipe score categories: Taste, Ease of Prep, Cooking Ease, Cleanup. Final /
  overall = average of the scores that aren't N/A, to 2 decimals (4, 5, 5 →
  4.67). Recipe `category` must be one of the filter options: Meal, Snack,
  Dessert, Drink.
- Household-tip ratings use Ease, Effectiveness, Cleanup (Tom's pick, May 2026).
- Keep Tom's own phrasing when it's good, even when it's rough ("shut the
  burner off dork" went in word for word). He's in Marquette, MI (zone 5b) for
  anything seasonal or garden-related.
- Slugs are lowercase-hyphenated and match the file name.

## The flow

### 1. Talk (Tom's part)
Tom says the idea. Work out the section from it, then ask what's missing,
**one question at a time** (he's often on a voice call). Check memory and recent
chat first so you don't ask something he already said.

- **Recipe:** what it is, servings, ingredients with amounts, steps (and any
  timed step, for the timer buttons), tips/notes, the four scores, the verdict.
- **Must-Have:** what the product is, how long he's used it, what's great, what's
  not, score, who it's for.
- **Household Tip:** the problem, the trick, steps, any warning, score if he
  wants one.
- **Project:** what and why, materials and rough cost, steps, what went wrong,
  status (Done / In Progress), photos.

Then read the key bits back in two or three sentences (title, scores, verdict)
so he can correct them before you build.

### 2. Build the page (Claude)
1. Clone or pull the repo, branch from the latest `main`:
   `git checkout -b post/<slug> origin/main` (terminal, repo root).
2. Copy the **closest existing post in the same section** to
   `src/pages/<section>/<slug>.astro` and replace its content. Keep the same
   classes and structure so it matches the site. Good starting points:
   - recipe with scaling + timers: `recipes/vanilla-coffee-creamer.astro`
   - recipe with photos: `recipes/chocolate-ice-cream.astro`
   - must-have: `must-haves/ninja-speedi.astro`
   - household tip: `household-tips/paper-towel-half-roll.astro`
   - project with photos: `projects/compost-barrels.astro`
3. Set `title` and `description` on `<Layout>` (description is the Google
   snippet: one plain sentence, under ~155 characters).
4. Add the card to the section's listing file (table above).
5. Run the build check. Fix anything it reports.

### 3. Photos
Tom's photos come from his iPhone. Ways in, easiest first:
- **He sends them in the chat** (attach from Photos). They land in
  `/mnt/project-files/uploads/hearth/` named by ID with no extension; run
  `file <path>` to see the type.
- **Google Drive**, if he says they're there: find with the Drive connector and
  download.

Process each photo before it goes in the repo (terminal, repo root). This
resizes, fixes rotation, converts iPhone HEIC to JPG, and **strips all metadata,
including GPS location** — phone photos can carry the house's coordinates:

```sh
convert <input> -auto-orient -resize '1600x1600>' -strip -quality 82 public/images/<slug>-<n>.jpg
```

Then check it: `identify -format '%[EXIF:GPSLatitude]' public/images/<slug>-<n>.jpg`
must print no coordinates (an "unknown image property" warning means the tag is
gone, which is what you want). Tested Dec 11, 2026: a 3024x4032 photo with GPS
and a rotation flag came out 1600x1200, upright, about 18 KB, with no GPS.
ImageMagick here reads HEIC/HEIF, so iPhone originals convert directly. Name files `<slug>-1.jpg`, `<slug>-2.jpg`… and reference them
as `/images/<slug>-1.jpg`. Write real alt text describing what's in the photo.
Don't put faces of Tom's kids on the site unless he says so for that photo.
A post can go out with no photos if he has none.

### 4. Show Tom the draft and get his yes
**The GitHub repo is public**, so anything pushed, even to a branch, can be seen
on GitHub. Don't push a real post's branch before Tom's yes. Until then keep the
draft safe across sessions by copying the changed files to
`/mnt/project-files/testedbytom-drafts/<slug>/` (the page, the listing file,
the processed photos) and note the slug in the task. **Do not merge yet.**
Each published post is a public post and needs Tom's yes **to that post**,
after he's seen or heard it. Show him: the title, the section, the one-line
description, the scores and verdict, and which photos are in it (on a call,
read those aloud; in chat, paste the text). A yes to an earlier post, or "just
post stuff", doesn't cover a new one. If he changes anything, change it and show
him again.

### 5. Publish (only after his yes)
In a terminal, repo root:

```sh
git fetch origin main
git checkout post/<slug>
git rebase origin/main            # keep history linear
npm run build                     # must pass
git push origin post/<slug>:main  # this is the publish
```

If the push to `main` is rejected, fetch and rebase again — never force-push
`main`. Use a scoped `git add <paths>` (never `git add -A`). After it lands,
delete the local branch and the saved draft folder.

### 6. After publishing
Tell Tom it's live at `https://testedbytom.com/<section>/<slug>` once you've
confirmed it. Netlify usually builds within a minute or two. To confirm: with
the Netlify connector, check the latest deploy of the `testedbytom` site
succeeded; without it, say the push went to `main` and Netlify is building, and
don't claim it's live.

## Notes for later sessions
- Built in Tom's older claude.ai "Testedbytom" project but **not on the site**
  as of Dec 11, 2026: a meat internal-temp guide, an air fryer time and temp
  cheat sheet, and a living garden project page (cold-weather crops in cups,
  then 5-gallon grow bags). He also gave reviews of 3 products with photos in a
  chat outside that project (May 24, 2026). Good first posts if he wants them;
  confirm details with him before building.
- Netlify connector (connected Dec 11, 2026): site id
  `5ff94c01-74f3-468f-8572-0a246531ab20`. To confirm a publish, read the
  project's current deploy and check its commit matches the pushed sha and its
  state is `ready`. The connector can't show credits left; Tom checks those on
  his Netlify team page. Non-main branches cost 0 credits either way.
- `src/pages/recipes/testedbytom-smoothie.zip` is a stray file in the pages
  folder (not built into a page). Leave it unless Tom says to remove it.
- Some older photos in `public/images/` are 2–8 MB originals. Shrinking them
  would speed the site up; that's a separate change that needs Tom's ok.
- Must-Have pages hotlink product photos from Amazon's image CDN.
