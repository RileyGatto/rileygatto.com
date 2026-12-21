# Vue 3 + Vite website hosted on Github pages

## Preview
![proj-img](./Preview.png)

## How to run Vue 3 + Vite

### npm install
Will install dependencies

### npm run dev
This will run the web page locally

### npm run build
Will create dist folder that is used to create static web page

### npm run deploy
Builds the site and pushes the `dist` folder to the `gh-pages` branch, which updates the live site.


# Deploying to GitHub Pages

The `main` branch holds the source code. The `gh-pages` branch holds only the
built site (the contents of `dist`). GitHub Pages serves the `gh-pages` branch.
Pushing to `main` does **not** update the live site; you have to deploy.

## Updating the live site (every time you make changes)

1. Make your changes and check them locally:
   ```
   npm run dev
   ```
2. Commit and push your source code to `main`:
   ```
   git add .
   git commit -m "Describe your change"
   git push origin main
   ```
3. Build and publish to `gh-pages`:
   ```
   npm run deploy
   ```
   This runs `npm run build` first (via the `predeploy` script), then uses the
   [`gh-pages`](https://www.npmjs.com/package/gh-pages) package to push the
   `dist` folder to the `gh-pages` branch.
4. Wait a minute or two, then refresh https://rileygatto.github.io/rileygatto.com/
   (use Ctrl + F5 to skip the browser cache).

You can check the deploy progress under the repo's **Actions** tab
("pages build and deployment").

## First-time setup (Vue + Vite project)

Only needed once per project. These steps are already done in this repo.

1. **Set the base path** in `vite.config.js` to your repo name, so asset links
   work at `https://<username>.github.io/<repo-name>/`:
   ```js
   import { defineConfig } from 'vite';
   import vue from '@vitejs/plugin-vue';

   export default defineConfig({
       plugins: [vue()],
       base: '/rileygatto.com/'
   });
   ```
   If you use a custom domain or a `<username>.github.io` repo, set `base: '/'`.

2. **Install the `gh-pages` package:**
   ```
   npm install --save-dev gh-pages
   ```

3. **Add deploy scripts** to `package.json`:
   ```json
   "scripts": {
     "dev": "vite",
     "build": "vite build",
     "preview": "vite preview",
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```

4. **Run the first deploy** (this creates the `gh-pages` branch if it doesn't exist):
   ```
   npm run deploy
   ```

5. **Turn on GitHub Pages** in the repo on GitHub:
   - Go to **Settings > Pages**
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**
   - Set **Branch** to `gh-pages` and folder to `/ (root)`, then **Save**

6. Your site will be live at `https://<username>.github.io/<repo-name>/`.

## Troubleshooting

- **Blank page / 404 on CSS or JS files:** the `base` in `vite.config.js`
  doesn't match the repo name.
- **Site didn't change:** make sure you ran `npm run deploy` (not just
  `git push`), then hard refresh with Ctrl + F5.
- **`dist` is in `.gitignore`:** that's fine and intended. `gh-pages` publishes
  `dist` to its own branch, so it never needs to be committed to `main`.
- **Authentication error on deploy:** `gh-pages` uses your normal git
  credentials, so make sure `git push` works first.


# URL
https://rileygatto.github.io/rileygatto.com/
