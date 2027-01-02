Mossbrook mossbrook-138: the game's own site.

GitHub Pages (docs/online/SITE.md, section 2): python tools/publish_site.py sends this folder.
Any other host works too: serve the folder as it is, with index.html as the start page. Files
are up to 40 MB each (Cloudflare Pages takes at most 25 MB a file, so it can't host it).

config.json can be edited on the host without a new build (switches: accounts, events, errors).
The server side: docs/online/server_setup.sql, run once in Supabase > SQL Editor.
