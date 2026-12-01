# Task 22 — Share buttons on the single article page

## Owner request
> On the single post, add a "share on social media" section: Facebook, X (Twitter), email, copy the link, and the other well-known ones.

## Before you start
- Start from the latest `main` on the branch `task/22-article-share`. Don't touch `db/`.
- Reuse `SocialIcon.astro`. Add the icons it doesn't have yet: `whatsapp`, `email`, `link` (copy) and `share` (native).

## Component: `src/components/public/ShareButtons.astro`
- Props: `url` (the **absolute canonical URL** of the article, built from `doctorConfig.site.url`), `title`, `summary?`.
- Heading: **"شارك المقال"**.
- Buttons (round 44px icon buttons, the same look as the existing social icons; each has an Arabic `aria-label` and tooltip):

| Button | Link (all values `encodeURIComponent`) |
|---|---|
| واتساب | `https://wa.me/?text={title} {url}` (most used by Arabic readers, so put it **first**) |
| فيسبوك | `https://www.facebook.com/sharer/sharer.php?u={url}` |
| إكس | `https://twitter.com/intent/tweet?text={title}&url={url}` |
| تلغرام | `https://t.me/share/url?url={url}&text={title}` |
| لينكدإن | `https://www.linkedin.com/sharing/share-offsite/?url={url}` |
| البريد | `mailto:?subject={title}&body={summary or title}%0A%0A{url}` |
| نسخ الرابط | a `<button>` that copies `url` with `navigator.clipboard.writeText`, with a fallback that selects a hidden input. It shows a small "تم نسخ الرابط ✓" toast for 2s and announces it with `aria-live="polite"` |
| مشاركة… | a `<button>` shown **only when `navigator.share` exists** (mostly phones). It calls `navigator.share({ title, text: summary, url })`; it's hidden by default and the script reveals it |

- Social links open in a new tab with `rel="noopener noreferrer"`.
- **No third-party share scripts or tracking pixels.** Plain links only, so the page stays fast and private.
- Without JS: the link buttons still work; copy and native share are hidden.

## Placement on `src/pages/blog/[slug].astro`
1. **After the article content**, before "مقالات ذات صلة": the full share bar in a light rounded box.
2. **Under the author box / title**: a compact row with only the icons (no heading), so readers can share before reading.
- RTL layout, centered on mobile, wrapping nicely at 360px.

## Social preview check
- The shared card must look good: confirm the article page has `og:title`, `og:description`, an absolute `og:image` (the featured image, or the site default) and `og:type=article`, which task 14f added. Fix anything missing.

## Acceptance criteria
- [ ] Each button opens the correct share screen with the article URL and title (test WhatsApp, Facebook, X, Telegram, LinkedIn and email).
- [ ] "نسخ الرابط" copies the exact canonical URL and shows the toast.
- [ ] On a phone (or Chrome DevTools mobile), "مشاركة…" opens the system share sheet. On desktop without `navigator.share`, it isn't shown.
- [ ] Arabic titles are encoded correctly in every link.
- [ ] 375px: no horizontal scroll, and the buttons are easy to tap.
- [ ] `npm run seo:check` is all ✅. `npm run check` reports 0 errors, and `npm run build` passes.
- [ ] One commit, a pushed branch, a PR: `task22: share buttons on articles`.
