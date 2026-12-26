# AdPilot — Campaign Studio

**Plan, validate and prepare Meta Ads campaigns in one guided workspace.**

AdPilot is an independent, browser-based campaign planner for small businesses, e-commerce sellers, freelancers and marketing agencies. It was designed around everyday ad setup difficulties: creative cropping, placement coverage, funding versus spend, scheduling, purchase tracking, duplicate orders and interpreting campaign results.

[Try the live v1.0 demo](https://adpilot-campaign-studio.silkeneave1024.chatgpt.site)

> **Important:** v1.0 is a planning tool, not a live Ads Manager integration. It does not authenticate with Meta, upload ads to Meta, change Shopify settings, or spend money. The exported JSON is an AdPilot planning format, not a native Meta import format. Always verify and transfer the final settings in your actual Ads Manager account.

## Features

| Area | What works in v1.0 |
| --- | --- |
| Campaign builder | Seven steps covering business and objective, creative, audience, placements, budget and schedule, tracking, and review |
| Creative studio | Local image/video upload, single image/video and carousel planning, placement previews, aspect-ratio checks and image resizing |
| Placements | Facebook and Instagram feed, Reels, Stories and Explore Home; mobile and placement planning |
| Budget | INR funding and configurable GST estimates, daily/lifetime planning, existing budget extension and timezone checks |
| Tracking | Manual account, page, dataset, event and policy verification checklist |
| Performance lab | CTR, CPC, CPM, frequency, CPA, reported versus adjusted orders, COD/return economics and comparison warnings |
| Troubleshooting | Guidance for preparing/review, rejected ads, missing delivery, crops, billing and duplicate events |
| Drafts and handoff | Browser-local drafts and media, human-readable campaign handoff, JSON export and a link to Ads Manager |

Creative and policy checks are planning guidance, not Meta approval guarantees. Duplicate-order reconciliation helps analyze orders, but does not enforce checkout limits or deduplicate live events.

## Quick start

**Requirements:** Node.js 22 or newer, a modern browser, and optionally Git. No API key, database, build framework or paid API is needed.

```sh
npm ci
npm test
npm start
```

Open **http://127.0.0.1:5173**. Press Ctrl+C in the terminal to stop the server.

To select another port on Linux/macOS:

```sh
PORT=8080 npm start
```

The app is static vanilla HTML, CSS and JavaScript. The tracked `dist/` directory is the actual editable source and is ready to host as-is. `npm run build` only checks JavaScript syntax because no compilation is necessary. Use HTTP localhost or HTTPS rather than opening HTML via a file URL, especially for clipboard and browser storage features.

## How to use

1. Create a campaign from the builder or load its fictional example.
2. Fill in business, creative, audience and placement details.
3. Enter the campaign budget, tax assumption, dates and account timezone.
4. Confirm tracking and preview checks only after verifying your real ad account.
5. Review all required items, save the draft, and export the plan or copy the handoff.
6. Open Meta Ads Manager and manually enter the reviewed settings. Verify the account, budget, schedule, delivery and policy requirements before publishing.
7. After your campaign delivers, enter metrics and order outcomes in Performance Lab.

## Repository structure

```text
adpilot-campaign-studio/
├── dist/
│   ├── index.html       # Main app shell
│   ├── styles.css       # Layout, responsive styles and visual design
│   └── app.js           # Wizard, calculations, browser storage and export
├── scripts/
│   └── serve.mjs        # Dependency-free local development server
├── tests/
│   └── qa.mjs           # 42 regression tests
├── docs/
│   ├── QA.md
│   ├── PRIVACY.md
│   └── ROADMAP.md
├── .github/
│   ├── workflows/       # CI and GitHub Pages deployment
│   └── ISSUE_TEMPLATE/  # Bug reporting template
├── package.json
├── package-lock.json
├── .gitignore
├── .editorconfig
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── README.md
```

## Publish on GitHub

1. Create an empty repository called `adpilot-campaign-studio`, preferably without generating a new README or license.
2. Extract this source package. In the extracted project folder, run the following commands. Replace YOUR_USERNAME with your GitHub username.

```sh
git init
git add .
git commit -m "Initial release: AdPilot v1.0"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/adpilot-campaign-studio.git
git push -u origin main
```

Use your own normal GitHub authentication method. Do not paste credentials into the repository.

### Enable GitHub Pages

1. In your repository, open **Settings → Pages**.
2. Set the publishing source to **GitHub Actions**.
3. Open **Actions → Publish AdPilot to GitHub Pages**, then run the workflow on `main`. If the first automatic run failed before Pages was enabled, rerun it after enabling Pages.
4. Wait for a successful deployment and open the URL shown in the deployment environment. For a standard project site, that is usually `https://YOUR_USERNAME.github.io/adpilot-campaign-studio/`.

Future pushes to `main` run tests and deploy the static app. Pull request checks run separately without publishing. The deployment workflows are supplied but have not been run on the recipient's GitHub account.

See the [GitHub Pages custom workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages). You can also serve or deploy the contents of `dist/` to any suitable static host.

## Testing

```sh
npm test
```

The regression suite covers budget/tax arithmetic, timezone handling, validation, placement and creative checks, order reconciliation, exports and escaping. Browser smoke checks were performed on the original published site. See [QA notes](docs/QA.md) for scope and remaining manual checks.

## Data and privacy

Campaign details and draft metadata are stored in browser localStorage; media is stored in IndexedDB. No live Meta account is connected. Data does not sync between devices or domains. The app's reset option clears browser-local workspace data. Exports can contain campaign details, so keep them private. Do not enter Meta passwords or access tokens.

See [Privacy notes](docs/PRIVACY.md) and [Security reporting](SECURITY.md).

## Roadmap

Future milestones include secure Meta OAuth, account discovery, live campaign validation and paused-object creation, controlled activation, live insights, and optional Shopify integration. These are **not implemented** in v1.0. See [Roadmap](docs/ROADMAP.md).

## License and affiliation

No open-source license has been selected. The repository owner should choose a license before inviting reuse or redistribution. Public visibility by itself does not grant an open-source license.

AdPilot is an independent application and is not affiliated with, sponsored by or endorsed by Meta or Shopify. Their names identify the platforms the tool is designed to work alongside.
