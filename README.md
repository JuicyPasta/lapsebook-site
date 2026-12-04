# lapsebook-site

What serves [lapsebook.ottoapp.dev](https://lapsebook.ottoapp.dev/): the pages of Lapsebook.

There is no site in here. The pages are written in [juicypasta.github.io](https://github.com/JuicyPasta/juicypasta.github.io) under `lapsebook/`, and `mirror.py` copies them to the root of lapsebook.ottoapp.dev every hour. To change a page, change it there, then run the mirror if it can't wait:

```sh
gh workflow run mirror.yml -R JuicyPasta/lapsebook-site
```

Both hosts serve the same files. lapsebook.ottoapp.dev is the canonical address of every page, the privacy policy included: the app and its App Store listing link to `https://lapsebook.ottoapp.dev/support.html` and `https://lapsebook.ottoapp.dev/privacy.html`, so those two paths must not move. (In the older mirrors the privacy policy stays canonical at `juicypasta.github.io`, where their listings point. Here `STAYS` in `mirror.py` is empty.)

The pages can only use files of their own folder: a stylesheet or image above `lapsebook/` (say `../site.css`) isn't in this site, so the mirror stops and publishes nothing until the page is fixed.

```sh
python mirror.py ../juicypasta.github.io out    # the site, as it would be published
python -m pytest -q test_mirror.py
```
