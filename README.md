# Prank Calculator (Advanced)

A polished, keyboard-friendly calculator that works normally **except**:
- `1+1` => `600`
- `2+2` => `600`

Everything else evaluates correctly.

## Quick start (no tools)
Just open `index.html` in any browser.

## Local Testing
The app is running on a local server at: **http://localhost:5173**

To start the server manually:
```bash
python3 -m http.server 5173
# Or using Node.js:
npx serve .
```

## Deployment

This is a static site that can be deployed to any static hosting service.

### Deploy to GitHub Pages

1. **Push to GitHub:**
   ```bash
   git remote add origin <your-github-repo-url>
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select **main** branch
   - Select **/ (root)** as the folder
   - Click **Save**
   - Your app will be available at: `https://<your-username>.github.io/<repo-name>/`

### Deploy to Netlify

**Option 1: Drag & Drop (Quick)**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop this entire folder
3. Your app is live!

**Option 2: GitHub Integration (Recommended)**
1. Push your code to GitHub (see steps above)
2. Go to [app.netlify.com](https://app.netlify.com)
3. Click **Add new site** → **Import an existing project**
4. Select your GitHub repository
5. Netlify will auto-detect settings (no build command needed)
6. Click **Deploy site**
7. Your app is live!

**Netlify Configuration:**
- Build command: **None** (or leave empty)
- Publish directory: **.** (root)
- The `netlify.toml` file is already configured for you

### Deploy to Vercel
1. Drag-and-drop the folder into Vercel (or import the repo).
2. Framework preset: **Other**
3. Build command: **None**
4. Output directory: **.** (root)

## Edit the prank rules
Open `index.html` and search for:
`PRANK RULES`

Change the expressions or the result value there.
