Just for some fun
# Warranty Checker

Static site: no build step, no server.

## Deploy on GitHub Pages
1. Create a repository and upload `index.html` to the root.
2. Go to Settings > Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. Your site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Change the warranty rules
Open `index.html` and edit the `PLANS` array near the top of the `<script>` block (years, km, which powertrains each plan covers, and commercial-use limits).
