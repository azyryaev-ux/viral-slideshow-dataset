# Viral slideshow dataset: 253 TikTok and Instagram photo posts that outperformed their accounts

A small, hand-reviewed dataset of 253 photo slideshows (233 TikTok, 20 Instagram carousels) across 30 niches, with their public engagement counts, slide counts and a format label for each. It is the sample behind the data studies at [slidemill.co/research](https://slidemill.co/research).

Version 1.0.0, 2 December 2026. Maintained by [Slidemill](https://slidemill.co).

Archived on Zenodo: [doi.org/10.5281/zenodo.24762753](https://doi.org/10.5281/zenodo.24762753).

## What's in it

One file, [`slideshows.csv`](slideshows.csv), one row per post.

| Column | Meaning |
|---|---|
| `row_id` | Row number in this file. Not stable between versions. |
| `platform` | `tiktok` or `instagram`. |
| `niche` | One of 30 topic labels, assigned by a reviewer (for example "Money", "Study", "Pets"). |
| `format` | The slide design, one of 8 labels assigned by a reviewer: Story in photos, Bold captions, Infographic, Screenshot story, Photo grid, One item per slide, Text on plain, Classic text. |
| `slides` | Number of slides in the post (3 to 12). |
| `hook_words` | Number of words in the first slide's text. |
| `hook_has_number` | 1 if the first slide's text contains a digit, else 0. |
| `posted_month` | Month the post was published, `YYYY-MM` (October 2022 to November 2026). |
| `recorded` | Date the counts were read from the public post, `YYYY-MM-DD` (20 October to 2 December 2026). |
| `views` | Public view count on the recorded date. TikTok only; blank for Instagram. |
| `likes` | Public like count on the recorded date. |
| `comments` | Public comment count on the recorded date. |
| `saves` | Public save (favourite) count. TikTok only. |
| `shares` | Public share count. TikTok only. |
| `followers` | The account's followers on the recorded date. TikTok only. |
| `likes_vs_usual` | The post's likes divided by the account's usual likes per post (the account's total likes divided by its number of posts). TikTok only. |
| `tags` | Up to a few descriptive labels assigned by a reviewer (for example "Checklist; Numbered"). |
| `niche_page` | The page on slidemill.co that shows this niche's posts, credited to their creators. |

## How posts were chosen

This is not a random sample of TikTok or Instagram. Posts were found by searching each niche and kept only if they passed all of these:

- A photo post (a swipeable slideshow or carousel) with 3 to 12 slides.
- TikTok: at least 300,000 views. Every TikTok row meets this (the lowest is 301,000; the median is 1.4 million).
- TikTok: likes well above the account's usual. The current bar is at least 5 times; 230 of the 233 TikTok rows meet it (the median is 41.5 times).
- In English.
- A reviewer read every slide. Posts were left out if they copied another creator's post, carried another creator's watermark, appeared to be by someone under 18, stated the creator's own medical condition in the hook, made clearly false health or money claims, or relied on facts that were out of date.

Because every post was selected for doing unusually well, the dataset can show what such posts have in common. It cannot show that any feature causes views: there is no comparison group of ordinary posts.

Niches are not equally represented by design (5 to 13 posts each), and Instagram is a small part (20 rows, with likes and comments only).

## What's left out, and why

The file has no account names, post links or slide text. The posts belong to their creators, who can ask Slidemill to take a post down (support@slidemill.co); an archived file can't honour that, so it holds only counts and labels. To see the posts themselves, with credit and links to the originals, use the `niche_page` link or [slidemill.co/examples](https://slidemill.co/examples).

Counts are as shown publicly on the recorded date and will have changed since.

## Licence and citation

The dataset is released under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). Please cite it as:

> Slidemill (2026). Viral slideshow dataset: 253 TikTok and Instagram photo posts that outperformed their accounts (version 1.0.0). https://slidemill.co/research

Corrections and questions: support@slidemill.co.
