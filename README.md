# Unsupervised ML — Interactive Study Hub

Static GitHub Pages site hosting interactive study modules for Unsupervised Machine Learning.

## Folder Structure
```text
unsupervised-ml/
├── index.html      # Main "Unsupervised ML" landing hub
├── unit3.html      # Unit 3: Dimensionality Reduction (Interactive Studio + 20M Internals Quiz)
└── README.md       # Deployment guide
```

## Deploy to GitHub Pages (2 Minutes)
1. Create a **Public** GitHub repository named `unsupervised-ml`.
2. Upload `index.html`, `unit3.html`, and `README.md` to the repository root (or push via `git push -u origin main`).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, open `https://<your-username>.github.io/unsupervised-ml/`.

## Adding More Units Later
Drop `unit1.html`, `unit2.html`, or `unit4.html` into the same folder and convert the corresponding card in `index.html` into `<a href="./unit1.html" class="unit-card live block p-6">...</a>`.
