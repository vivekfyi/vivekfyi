---
title: "app-preview-gen"
publishedDate: 2026-12-01
category: "project"
description: "A command-line tool for turning app screenshots into store-ready previews."
link: "https://vivekfyi.github.io/app-preview-gen/"
agentPrompt: |
  Use app-preview-gen to turn my app’s real screenshots into store creatives. Work from the project and assets I’ve shared with you.

  1. Find the screenshots, identify the app’s main features, and use its existing brand colors and typography. Confirm which assets I need, such as iPhone, iPad, Google Play, or App Store header and search graphics. Ask only for inputs you can’t determine from the project.
  2. Read the agent guide at https://github.com/vivekfyi/app-preview-gen/blob/main/AGENT.md. Check the environment with npx app-preview-gen doctor and use npx app-preview-gen templates to choose a layout. Reuse an existing campaign if available. In a fresh campaign folder, run npx app-preview-gen init --template bottom-sheet, substituting the template you chose.
  3. Put copies of the real screenshots in screenshots/ and edit campaigns/app.yaml. Match each screenshotKey to its filename without the extension. Choose outputSizes for the requested assets and write short headlines that describe features shown in the screenshots.
  4. Validate, check the output plan, and render. Adjust the paths in these commands if the project uses different folders.

     npx app-preview-gen validate --campaign campaigns/app.yaml
     npx app-preview-gen generate --campaign campaigns/app.yaml --dry-run --json
     npx app-preview-gen generate --campaign campaigns/app.yaml

  5. Inspect the rendered PNGs for correct dimensions, readable text, and intentional cropping. Fix any layout issues. Return the campaign YAML path and the generated file paths under previews/, grouped by target format.
---

**app-preview-gen** is an open-source CLI for turning app screenshots into polished App Store, Google Play, header, and search creatives.

It uses a single YAML campaign file to keep screenshots, copy, layouts, and output sizes in one place. Instead of manually recreating the same screen for every device size, one template can generate the whole set.

## What it generates

- iPhone and iPad App Store screenshots
- Android Play Store creatives
- Product headers
- Search assets
- Campaign variants from one readable configuration
