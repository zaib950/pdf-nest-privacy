# Hosting PDF Nest Privacy Policy on GitHub Pages (`pdf-nest-privacy`)

Your complete, mobile-responsive Privacy Policy webpage is ready in:
- `GooglePlay_Release/github-pages/index.html`

---

## Step 1: Create Your Public GitHub Repository

1. Sign in to [GitHub](https://github.com).
2. Click **New repository** (top-right `+` icon → **New repository**).
3. Enter:
   - **Repository name:** `pdf-nest-privacy`
   - **Visibility:** **Public** *(Required so GitHub Pages is free and publicly accessible to Google Play reviewers and users)*
4. Click **Create repository**.

---

## Step 2: Upload `index.html`

You can upload either via GitHub Web UI or Git CLI:

### Option A — GitHub Web UI (Fastest, 1 minute)
1. Open your newly created `pdf-nest-privacy` repository on GitHub.
2. Click **uploading an existing file** (or **Add file → Upload files**).
3. Drag and drop `GooglePlay_Release/github-pages/index.html` directly into the root of the repository (ensure the file is named `index.html`, not inside a subfolder).
4. Write a commit message (e.g., `Add PDF Nest Privacy Policy page`) and click **Commit changes**.

### Option B — PowerShell / Git CLI
Run these commands from a temporary clone folder (not inside your Android project repo):

```powershell
git clone https://github.com/<YOUR_GITHUB_USERNAME>/pdf-nest-privacy.git
cd pdf-nest-privacy
Copy-Item "C:\Users\Shahzaib\AndroidStudioProjects\PDFNest\GooglePlay_Release\github-pages\index.html" .\index.html
git add index.html
git commit -m "Add PDF Nest privacy policy for GitHub Pages"
git push -u origin main
```

---

## Step 3: Enable GitHub Pages

1. In your `pdf-nest-privacy` GitHub repository, click **Settings** (top tab).
2. In the left sidebar under **Code and automation**, click **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, select `main` and folder `/ (root)`, then click **Save**.
5. Wait **1–2 minutes** and refresh the **Settings → Pages** page until GitHub displays your live URL:
   - `https://<YOUR_GITHUB_USERNAME>.github.io/pdf-nest-privacy/`

---

## Step 4: Verify & Add to Google Play Console

1. Open `https://<YOUR_GITHUB_USERNAME>.github.io/pdf-nest-privacy/` on both desktop and phone browsers to verify HTTPS loads cleanly with no 404 errors.
2. In **Google Play Console → Your App (PDF Nest) → Policy → App content → Privacy policy**, paste your exact live GitHub Pages HTTPS URL and click **Save**.
