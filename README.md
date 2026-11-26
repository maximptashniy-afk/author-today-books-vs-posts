# Books or blog posts? What grows an author's audience on author.today

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/maximptashniy-afk/author-today-books-vs-posts/blob/main/author_today_analysis.ipynb)

On [author.today](https://author.today), a Russian-language web-fiction platform, authors can grow their audience by publishing more **books** or by writing more **blog posts**. I collected data on 369 authors, 4,001 books and 7,383 posts to find out which strategy is associated with more followers.

## Key findings

- **Books and posts matter about equally.** Doubling the number of books is associated with **~39% more followers** (plausible range: +19% to +61%); doubling the number of posts with **~28% more** (+15% to +44%). The ranges largely overlap, so the data cannot tell which of the two matters more.
- **The effects multiply.** Twice as many books *and* posts ≈ **1.8×** the followers. There is no extra bonus for combining them (interaction term ≈ 0).
- **Authors with a blog have more followers at every catalog size.** The very large gap among authors with 11+ books is explained by those bloggers writing far more posts (median 43), not by a special synergy.
- **Mild "snowball":** prolific authors get more views per book (median ≈1,700 for one-book authors vs ≈3,000 for 11+ books).

![Authors with a blog vs without](chart_blog_vs_no_blog.png)
![Views per book by catalog size](chart_views_per_book.png)

## Data

Collected in November 2026 with my own scraper (Python, `requests`, `BeautifulSoup`) into SQLite:

| Table | Rows | Fields |
|---|---|---|
| `authors` | 369 | followers, number of posts and works, collection date |
| `books` | 4,001 | views, likes, comments, reviews, first publication / last update date, status, size, genres |
| `posts` | 7,383 | publication date, category, views, likes, dislikes, comments |

**Sample:** user IDs 1–800 (the oldest accounts) plus 700 random IDs from 801–300,000 (fixed seed), keeping profiles with at least one published work.
The included `author_today.db` is **anonymized**: author names and titles are removed, only numeric IDs and statistics remain.

## Method

1. **Data quality checks** — collected vs. expected counts (4,001 of 4,011 books; 7,383 of 7,805 posts, capped at 400 per author).
2. **Views per book by catalog size** — medians by group.
3. **Authors with vs. without a blog** at the same number of books — medians by group.
4. **Least-squares regression** `log(1+followers) ~ log(1+books) + log(1+posts)` with bootstrap 95% confidence intervals, plus an interaction check.

Medians and logarithms are used throughout because followers and views are extremely skewed (a few authors have tens of thousands of followers or millions of views).

## Data-quality lessons

Getting the data right took several fixes, and one of them changed a conclusion:

- the works list shows **30 books per page** → follow pagination;
- `/u/<id>` **redirects** to `/u/<username>` and drops `?page=N` → build page URLs from the redirected address;
- numbers are **abbreviated** ("2,82М") → parsing digits gave 282 instead of 2,820,000. With this bug, views per book looked flat across catalog sizes — the opposite of the correct result. Exact values were found in tooltip attributes (`data-hint`).

## Limitations

- **Association, not causation:** active authors tend to do everything more, and popular authors may post more *because* they have an audience.
- Followers are a snapshot — the site shows no follower history.
- Older accounts are over-represented; at most 400 recent posts per author.
- Book and post likes are not directly comparable (a book view is counted per chapter).

## Next steps

- Repeat the collection over time to measure follower **growth**.
- Engagement adjusted for time on the site and audience size at publication.
- Compare two-variable **Lagrange interpolation** of followers(books, posts) with regression, to show why the smoother model is more stable on noisy data.
- Genres and post categories.

## Repository

| File | Description |
|---|---|
| `author_today_analysis.ipynb` | Full notebook: scraper (optional), data checks, analysis, conclusions |
| `author_today.db` | Anonymized SQLite database |
| `chart_*.png` | Charts used above |

**Run it:** open the notebook in Google Colab (badge above) and run all cells — the database is downloaded from this repository automatically. The scraper is off by default (`RUN_SCRAPER = False`).

**Tools:** Python, pandas, NumPy, Matplotlib, SQLite / SQL, requests, BeautifulSoup.
