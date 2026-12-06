# Contributors wall

Add your name with a pull request. After it is merged, your name scrolls across the website.

## How to add your name

1. Fork this repository.
2. Create a file in the `names/` folder called `your-name.txt` (lowercase, use hyphens, for example `names/jane-doe.txt`).
3. Write your name on the first line of the file. Keep it under 40 characters.
4. Open a pull request.

Each person adds their own file, so pull requests never conflict with each other.

## How it works

- `index.html` loads `names.json` and shows the names in three scrolling rows.
- When a pull request that changes `names/` is merged into `main`, the GitHub Action in `.github/workflows/build-names.yml` rebuilds `names.json`.
- GitHub Pages publishes the site from the `main` branch.

## Publish the site

In the repository, go to Settings, then Pages. Set the source to "Deploy from a branch", choose `main` and the `/ (root)` folder.

## Run it locally

Browsers block `fetch` on local files, so use a small server:

```
python3 -m http.server 8000
```

Then open https://open-source-dpbq.onrender.com.
