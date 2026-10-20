# Publishing News on the AIM-PRO Website

News articles (the **Blog & News** section) are published through an **editorial dashboard** powered by [Decap CMS](https://decapcms.org). No code is needed.

- **Dashboard:** <https://aim-pro-eu.github.io/admin/>
- **News list on the website:** <https://aim-pro-eu.github.io/blog>

---

## 1. Getting access

1. You need a **GitHub account**.
2. Ask a repository admin for **write access** to `aim-pro-eu/aim-pro-eu.github.io`.
3. Open the dashboard, click **Login with GitHub** and authorize the application.

---

## 2. How publishing works

Every article goes through an **editorial workflow**. Nothing goes live by accident.

```
Draft  ->  In Review  ->  Ready  ->  Publish  ->  Website rebuilt automatically
```

| Stage | Meaning |
| :-- | :-- |
| **Draft** | Work in progress, visible only in the dashboard. |
| **In Review** | A colleague should proofread it. |
| **Ready** | Approved, waiting for publication. |
| **Publish** | An admin merges it into `main`. A GitHub Action rebuilds and deploys the site (a few minutes). |

Behind the scenes, each article lives on its own branch with a Pull Request. You change its stage by dragging its card in the **Workflow** tab.

---

## 3. Creating a news article

1. In the dashboard, open **Blog & News** and click **New Blog & News**.
2. Fill in the fields:

| Field | Notes |
| :-- | :-- |
| **Title** | Short and descriptive. It is used to build the page URL. |
| **Publication Date** | Used to sort the news list (most recent first) and shown on the article. |
| **Short Description** | One or two sentences, shown on the news list. |
| **Author** | Defaults to *AIM-PRO Team*. Use the partner or person name if relevant. |
| **Cover Image** | Optional. Uploaded to `public/images/uploads`. |
| **Draft** | If ticked, the article is **hidden from the news list** on the live site (see the warning below). |
| **Content** | The article body, written in the rich text editor. |

3. Click **Save**. The article appears in the **Workflow** tab as *Draft*.
4. Drag it to **In Review** when you are done.
5. A reviewer checks the text and moves it to **Ready**.
6. An admin clicks **Publish** then **Publish now**.
7. Wait a few minutes, then check the news list on the website.

The file is created automatically as `src/content/blog/YYYY-MM-DD-title-slug.mdx` and the article URL is `/blog/YYYY-MM-DD-title-slug`.

> **Warning about Draft:** the *Draft* checkbox only hides the article from the news list. The article page itself is still generated, so anyone who knows the URL can open it. Do not put confidential information in an article, even marked as draft.

---

## 4. Editing or removing an article

- **Edit:** open the article in **Blog & News**, change it and save. It goes through the same workflow again.
- **Hide it:** tick **Draft**, then publish the change.
- **Delete:** use **Delete entry** in the editor. The deletion is also a workflow entry that an admin must publish.

---

## 5. Writing guidelines

- Use headings, bold, italics and lists from the toolbar. Keep paragraphs short.
- **Links:** use the toolbar link button with a full URL (`https://...`).
- **Images:** use the image button in the editor and always fill in the alt text. Width and height can be set with the *Responsive Image* component.
- Write dates and events explicitly (for example "from October 4 to 9"), as the article stays online for a long time.
- Mention the partners and people involved, and link to papers, tools or events.
- Do **not** type raw `<`, `>`, `{` or `}` in the text. News files use **MDX**, which reads them as code and **breaks the site build**. If you need them, put them in a code block.

---

## 6. Troubleshooting

| Problem | What to do |
| :-- | :-- |
| I cannot log in | Check your write access to the repository and that your browser allows pop-ups. |
| My article is not in the list | Check that **Draft** is unticked and that the entry is **Published**, not only *Ready*. |
| The site did not update | Open the repository **Actions** tab and check the latest *Deploy to GitHub Pages* run. |
| The deploy failed (red) | Open the failed run: the error shows the file name and line. The usual cause is invalid MDX (see section 5). Fix the article in the dashboard, or contact a developer. |
| The change is not visible | Wait a few minutes and force a refresh with `Ctrl+Shift+R`. |

---

## 7. For developers

- CMS config (collection `blog`): `public/admin/config.yml`
- CMS UI, `Responsive Image` component and the `preSave` hook that rewrites autolinks `<https://...>` into `[url](url)`: `src/pages/admin/index.html`
- Blog schema (`title`, `description`, `pubDate`, `author`, `image`, `tags`, `draft`): `src/content/config.ts`
- Pages: `src/pages/blog/index.astro` (list, sorted by date, drafts filtered in production) and `src/pages/blog/[...slug].astro` (article)
- Deployment: `.github/workflows/deploy.yml`, on every push to `main`
- Local preview: `npm install && npm run dev`, then open `http://localhost:4321/blog`

If you add a field to the `blog` collection in `config.yml`, add it to the Zod schema in `src/content/config.ts` too, otherwise the build can fail.
