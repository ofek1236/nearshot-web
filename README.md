# nearshot-web

The built web version of [Nearshot](https://github.com/ofek1236/nearshot) (private), served by Firebase Hosting (project `tomato-games`, site `nearshot`) at
**https://nearshot.tomatotomatogames.com**. This repo only holds finished files. Change the game in the `nearshot` repo, never here.

## Updating the site after a Nearshot change

From the `nearshot` folder (PowerShell). The two values are the public Supabase keys from its `.env.example`; they turn on the live leaderboard:

```
git pull
npm ci
$env:EXPO_PUBLIC_SUPABASE_URL="https://afxuqasezqihdkjqhqjz.supabase.co"; $env:EXPO_PUBLIC_SUPABASE_KEY="sb_publishable_5BMBNoeXTNorwo_0MwWcug_h6tOmdjN"; npx expo export -p web
```

Then copy everything in `nearshot/dist` into this folder, replacing the old `_expo` and `assets` folders. **Don’t replace `index.html`:** ours sends iPhones to the App Store; only change its `game.src` file name to the new one from `dist/index.html`. Don’t replace `privacy.html`: it forwards to the official privacy page.
Keep `firebase.json`, `.firebaserc`, `.gitignore` and this README. Commit and push, then publish from this folder. **Pushing alone doesn't update the site:**

```
npx firebase-tools login
npx firebase-tools deploy --only hosting
```

Login is needed once per computer, with a Google account that has access to the `tomato-games` Firebase project.

- iPhones that open the site go to the App Store (`public/index.html` in the `nearshot` repo). `https://nearshot.tomatotomatogames.com/?web` opens the web game on an iPhone too.
- `CNAME` and `.nojekyll` are left over from GitHub Pages. Firebase doesn't use them.

## Instructions for AI agents: publishing with Firebase

Publishing changes the live game straight away. Only publish when the user has asked for it.

1. **Check what would go live.** Run `git status` and `git diff`. A deploy uploads the files in this folder as they are now, including uncommitted ones. If there are changes the user didn't mention, ask first.
2. **Build** the game in the `nearshot` repo and copy the files here, as described above. On Mac or Linux, the build command is:
   ```
   EXPO_PUBLIC_SUPABASE_URL="<value above>" EXPO_PUBLIC_SUPABASE_KEY="<value above>" npx expo export -p web
   ```
   Check that the script file named in `index.html` exists in `_expo/static/js/web/`.
3. **Check the sign-in** with `npx firebase-tools login:list`. If nobody is signed in, ask the user to run `npx firebase-tools login` themselves.
4. **Publish** from this folder: `npx firebase-tools deploy --only hosting`
5. **Check the result** without starting the game, because opening it adds a real player to the live leaderboard. This applies to `nearshot.web.app` and preview links too. Use `curl`:
   ```
   curl -s https://nearshot.tomatotomatogames.com/ | cmp - index.html && echo "live page matches"
   curl -s -o /dev/null -w "%{http_code}\n" https://nearshot.tomatotomatogames.com/privacy
   curl -s -o /dev/null -w "%{http_code}\n" https://nearshot.tomatotomatogames.com/.git/config
   ```
   Expect a match, then `200`, then `404`. Pages can be cached for up to 10 minutes.
6. **Commit and push** if the user wants that, so the repo matches the live site.

Rules:

- Don't loosen `ignore` in `firebase.json`. Both `**/.*` and `**/.*/**` are needed: without the second one, the whole `.git` history is published.
- Don't change the `tomato-games` project's plan, domains or DNS records unless the user asks.
- To undo a bad publish, roll back to the previous release in the Firebase console: Hosting, site `nearshot`, release history.
