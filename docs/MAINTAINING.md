# Edit, preview, and publish

Edit the site's files directly in your editor. You do not need commands to create or change content. The commands below run the local preview and publish your changes.

## Start the local preview

Open a terminal in the project folder. With Node.js 22.12 or newer installed, run `npm ci` once to install the dependencies. Then start the site:

```sh
npm run dev
```

Open **http://127.0.0.1:4324/**. Save a file and the preview updates. If Astro prints a different address, use that one. Stop the preview with Ctrl+C, or `npm run dev:stop` if it runs in the background.

## Edit existing content

Open the relevant file, change its contents, and save:

| What to change | Where to edit |
| --- | --- |
| Bio, contact links, education, portrait, résumé and CV PDF paths | `src/data/profile.json` |
| Introduction text | `src/content/introduction.md` |
| Homepage headings, section order, visibility, highlight | `src/data/homepage.json` |
| Projects | A file in `src/content/projects/` |
| Notes / writing | A file in `src/content/posts/` |
| Experience | A file in `src/content/experience/` |
| Publications or news | `src/data/publications.json` or `src/data/news.json` |
| Navigation, footer, shared labels, résumé and CV visibility | `src/data/site.json` |
| Avatar greeting, repeat timing, and portrait hint | `src/data/avatar-settings.json` |

In JSON files, edit the existing values. To add a publication or news item, copy one complete item in that list and replace its values. Keep commas between items, with no comma after the last item.

## Add a note, project, or other page

Create a `.md` file directly, or copy the matching template into the content folder and rename it:

| Add | Copy this template | Into this folder |
| --- | --- | --- |
| Note | `templates/note.md` | `src/content/posts/` |
| Project | `templates/project.md` | `src/content/projects/` |
| Experience | `templates/experience.md` | `src/content/experience/` |
| Homepage section | `templates/section.md` | `src/content/sections/` |
| Standalone page | `templates/page.md` | `src/content/pages/` |

Use a name such as `my-note.md`. Replace template placeholders such as `{{title}}`, `{{date}}`, and `{{year}}` with your own values. Write the page text below the second `---` line.

For example, this is a complete `src/content/posts/my-note.md` file:

```md
---
title: "My note"
description: "A short summary of this note."
date: "2026-09-20"
draft: true
---

Write the note here. You can use **bold text**, links, lists, and headings.
```

The lines between `---` markers are the page's settings. **`draft` is a line inside this same file:**

- `draft: true` keeps the entry off the published site.
- `draft: false` includes it in the next published build.

Changing this line does **not** upload anything; publishing is a separate step below. These settings also work in projects, experience, custom sections, and standalone pages. If an existing entry has no `draft` line, add it inside its opening `---` block.

To delete an entry, delete its file and remove any links pointing to it. Avoid renaming files that are already published: the filename determines the page's URL. A new standalone page needs a link from your introduction, navigation, or another page so visitors can find it.

## Preview a draft

The usual `npm run dev` preview hides entries marked `draft: true`. **You only need the draft preview if you want to see those entries before marking them ready.** Stop the current preview, then run:

```sh
npm run dev:drafts
```

Open **http://127.0.0.1:4326/**. `dev:drafts` is simply the name of this project's “show drafts too” command. The `:drafts` part is not a general npm option, and you do not need it for ordinary edits to visible content.

To return to the usual preview, stop this one and run `npm run dev` again. Draft files are still visible in a public repository; `draft` only controls whether they appear on the website.

## Add an image or update the résumé

Put images in `public/assets/uploads/`. In a Markdown page, refer to them without the `public` part:

```md
![Describe the image.](/assets/uploads/my-image.jpg)
```

The compact **Résumé · CV** links download separate PDFs. Replace the corresponding files in `public/assets/cv/`, keeping their filenames, then preview and publish. In `src/data/profile.json`, `resumeUrl` selects the résumé and `cvUrl` selects the full CV.

### Choose which documents to show

Edit these existing switches in `src/data/site.json`. Keep the PDF paths in `src/data/profile.json` so you can switch documents on again later:

| Show | `showResumeLink` | `showCVLink` |
| --- | --- | --- |
| Both | `true` | `true` |
| Résumé only | `true` | `false` |
| CV only | `false` | `true` |
| Neither | `false` | `false` |

These switches apply to the profile links and headers throughout the site. The separator appears only when both links are visible. A document also needs a nonempty PDF path to appear. In Pages CMS, the same switches are **Show résumé link** and **Show CV link** under **Site wording, navigation & footer**. Preview, then publish to update the live site.

Hiding a link does not remove its PDF: every file in `public/` is deployed and remains accessible by its direct URL.

The former HTML CV is archived in `src/archive/cv.astro`, outside the published routes. It uses the same `ProfileLinks` component as the homepage, so its contact formatting stays consistent. To restore it, replace `src/pages/cv.astro` with the archived file and change CV links back to `/cv/`. For now `/cv/` forwards old bookmarks to the PDF.

Edit contact text with each link's optional `homeLabel` in `src/data/profile.json`. `label` still identifies the service for accessibility. Profile links use two rows: email, GitHub, Scholar; then LinkedIn and the enabled résumé/CV links.

## Tune the avatar

Edit `src/data/avatar-settings.json`:

| Setting | Current behavior |
| --- | --- |
| `initialCameoDelayMs: 900` | Greet after 0.9 seconds; use `null` to skip the opening cameo. |
| `repeatCameos: false` | Disable automatic repeats. Set to `true` to re-enable them. |
| `cameoDelayMs: [10000, 18000]` | When repeats are enabled, wait a random 10–18 seconds before the next cameo. |
| `portraitHint.enabled: true` | Show the temporary hint above the portrait. Set to `false` to hide it. |
| `portraitHint.durationMs: 8000` | Reveal and dissolve the hint in pixel tiles over 8 seconds. |
| `portraitHint.hoverText` / `touchText` | Wording for mouse and touch devices. |

Timing uses milliseconds: 1,000 = one second. Keep delays nonnegative and the second repeat delay at least as large as the first. The hint also disappears after interaction or scrolling. Automatic cameos pause while the page is hidden, the portrait is offscreen, or the scrolling avatar is using it. Reduced motion and the visitor's saved motion preference take priority.

## Publish your changes

The site is hosted at **https://theablemo.github.io/** from [theablemo/theablemo.github.io](https://github.com/theablemo/theablemo.github.io). Pushing to `main` runs the validation and deployment workflow in `.github/workflows/deploy.yml`.

1. Set `draft: false` in any entry you want to publish.
2. Check the site and build the publishable version:

   ```sh
   npm run validate
   npm run preview
   ```

   Open **http://127.0.0.1:4325/** and inspect your changes, including at phone width. This preview hides drafts and shows the last build. After further edits, run `npm run validate` again to refresh it. Fix any reported errors before continuing.
3. Commit the files you changed and push them to the connected publishing branch. You can do this in your editor's Git panel. For example, to publish the note above from the terminal:

   ```sh
   git add src/content/posts/my-note.md
   git diff --cached
   git commit -m "Publish my note"
   git push
   ```

   Include any new images or other edited files in the commit too.
4. Check that the host's deployment succeeded, then open the public page to confirm the update.

If you also edit through another computer or Pages CMS, pull those changes before starting local edits. To correct something, edit and publish again. To undo a whole commit, use `git revert COMMIT_ID`, validate, and push.

For occasional setup, galleries, avatar settings, troubleshooting, and asset credits, see the [technical reference](REFERENCE.md).
