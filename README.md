# nearshot-web

The built web version of [Nearshot](https://github.com/ofek1236/nearshot) (private), served by GitHub Pages at
**https://nearshot.tomatotomatogames.com**. This repo only holds finished files. Change the game in the `nearshot` repo, never here.

## Updating the site after a Nearshot change

From the `nearshot` folder (PowerShell). The two values are the public Supabase keys from its `.env.example`; they turn on the live leaderboard:

```
git pull
npm ci
$env:EXPO_PUBLIC_SUPABASE_URL="https://afxuqasezqihdkjqhqjz.supabase.co"; $env:EXPO_PUBLIC_SUPABASE_KEY="sb_publishable_5BMBNoeXTNorwo_0MwWcug_h6tOmdjN"; npx expo export -p web
```

Then copy everything in `nearshot/dist` into this folder, replacing the old `_expo` and `assets` folders, and copy `nearshot/site/privacy.html` here.
Keep `CNAME`, `.nojekyll` and this README. Commit and push; the site updates in about a minute.

- `CNAME` tells GitHub Pages to serve this repo at the subdomain.
- `.nojekyll` stops GitHub Pages from skipping the `_expo` folder, which holds the game code.
