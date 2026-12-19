# Feral PvP Advisor PWA

## Setup Instructions

1. Unzip this folder somewhere permanent (e.g., `C:\Users\<You>\Documents\feral-pvp-advisor`).
2. Copy/export your `index.html` from the Gemini Canvas into this same folder.
3. Open `index.html` in a text editor and add these two snippets:

   Inside `<head>...</head>`:
   ```html
   <link rel="manifest" href="manifest.json">
   <meta name="theme-color" content="#0d1117">
   <link rel="icon" type="image/svg+xml" href="icon.svg">
   ```

   Right before `</body>`:
   ```html
   <script>
     if ('serviceWorker' in navigator) {
       navigator.serviceWorker.register('./sw.js');
     }
   </script>
   ```

4. Push to a new **public** GitHub repo:
   ```powershell
   git init
   git add .
   git commit -m "Initial Feral PvP Advisor PWA"
   git branch -M main
   git remote add origin https://github.com/<YOUR-USERNAME>/feral-pvp-advisor.git
   git push -u origin main
   ```

5. In GitHub, go to **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)` → **Save**

6. Open `https://<YOUR-USERNAME>.github.io/feral-pvp-advisor/` in Chrome or Edge and click the **Install** icon in the address bar.
