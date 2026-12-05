# Seokbeom Kwon — homepage (moved)

This homepage has moved to **https://sites.google.com/view/seokbeomkwon**.

Every page of the old GitHub Pages site now sends visitors to the matching page
on the new site (meta refresh + JavaScript, with `rel="canonical"` pointing to the
new URL so search engines transfer the listing):

| Old URL | New URL |
|---|---|
| `/`, `/index.html`, `/research.html`, `/highlights.html`, `/publications.html`, `/cv.html`, any unknown path (`404.html`) | `https://sites.google.com/view/seokbeomkwon` |
| `/students.html` | `https://sites.google.com/view/seokbeomkwon/students` |
| `/contact.html` | `https://sites.google.com/view/seokbeomkwon/contact` |

`sitemap.xml` and `robots.txt` still list the old URLs on purpose, so Google
recrawls them and sees the redirects. The Google Analytics tag stays in each page
so the old Search Console property remains verified.
