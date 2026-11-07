> **Campaign Forge**
Build Your World. Forge Your Story.

Welcome to Campaign Forge!

Campaign Forge is a Windows-based desktop application designed to help Game Masters, Dungeon Masters, writers, and tabletop role-playing enthusiasts create, organize, and develop their own campaigns.

Whether you're building a small adventure for a few friends or an expansive fantasy world with years of history, Campaign Forge aims to give you the tools to bring those ideas together in one place.

Our ultimate goal is simple:

**To create a complete campaign-building workshop where imagination, organization, and technology work together to help you build your world.**

Campaign Forge is currently in active development, with a public community beta available for testing.

---

## 1. What Is Campaign Forge?

Campaign Forge began with an idea: creating tabletop campaigns shouldn't require juggling dozens of documents, spreadsheets, websites, character sheets, and unrelated applications.

We wanted a single workspace where a Game Master could develop an entire world, from its history and inhabitants to its encounters, locations, and adventures.

Rather than replace the creativity of the person building the campaign, Campaign Forge is designed to support it.

The application is being developed primarily with **Dungeons & Dragons and Pathfinder** campaigns in mind, although many of its writing and worldbuilding tools can be useful for other tabletop systems.

### Our Philosophy

Campaign Forge is built around several principles:

- **Creativity comes first.** The user's ideas should guide the application, not the other way around.
- **Everything in one place.** Campaign lore, maps, characters, encounters, references, and books should work together.
- **AI should be optional.** Users should be able to create campaigns without subscriptions, AI models, or internet-dependent services.
- **The user stays in control.** AI-generated writing, edits, and artwork should be reviewed before becoming part of a campaign.
- **Your work belongs to you.** Users should have practical ways to save, back up, and export their creations.
- **Accessible to everyone.** Our goal is a tool that welcomes both experienced campaign creators and people building their first adventure.

---

## 2. Current Features

The public Campaign Forge v1.0.0 community beta includes several major creative workspaces.

### Campaign Editor

The central workspace for creating and maintaining a campaign.

Organize important worldbuilding information, plotlines, settings, story entries, and other details in an editable project.

Projects can be saved and reopened using Campaign Forge's `.campaign.json` format.

### The Archives

The Archives is intended to serve as your campaign's reference library.

Store and organize imported materials such as manuscripts, reference documents, maps, and images.

Archive search and backup tools help keep these resources accessible throughout development.

**Important:** Some archived assets are stored separately from the campaign JSON file. Back up both your campaign and The Archives.

### Roster & Bestiary

Create and organize the characters and creatures that inhabit your world.

Record names, descriptions, backgrounds, affiliations, and other details.

For characters intended for combat, Campaign Forge provides structured fields for statistics such as hit points, armor class, attributes, attacks, and saving throws.

The application also supports limited character-sheet information extraction, although imported values must be reviewed.

### Encounter Builder

Create and organize encounters using characters and creatures from your existing roster.

Our long-term objective is to expand this into a more comprehensive encounter-planning system with additional game mechanics and organizational tools.

### Cartography

Campaign Forge's map-building workspace allows users to create and edit maps using terrain, map backgrounds, grids, markers, and movable props.

Features include:

- Importing map background images.
- Painting terrain.
- Adding and moving map props.
- Resizing and rotating props.
- Importing custom PNG assets.
- Exporting completed maps as PNG files.

Cartography remains a developing feature, with further improvements to usability, customization, and artwork integration planned.

### Bind the Tome — Book Architect

One of Campaign Forge's major objectives is helping creators turn their work into a readable campaign book.

Book Architect provides tools for arranging chapters and campaign information, organizing material, previewing sections, and exporting PDFs.

It is intended to support both the creative process of writing a campaign and the final process of preparing it for use at the table.

Some advanced manuscript formatting and image-preservation features remain under development.

### The Oracle

The Oracle is Campaign Forge's optional AI-assisted creative companion.

Depending on the selected provider and installed model, it can assist with:

- Brainstorming characters, locations, and story ideas.
- Reviewing and developing existing campaign material.
- Discussing worldbuilding concepts.
- Suggesting changes to campaign organization.
- Helping arrange portions of a campaign manuscript.

Campaign Forge supports locally installed Ollama models and optional external API providers.

**The Oracle is not required to use Campaign Forge.** AI-generated changes should always be reviewed for accuracy and consistency before approval.

---

## 3. Installing Campaign Forge

### Public Beta Requirements

The current public v1.0.0 release is distributed as Python source code rather than a traditional Windows installer.

You will need:

- A Windows computer.
- Python 3.11 or newer.
- An internet connection for initial dependency installation.
- Enough storage for your campaigns and any optional tools you choose to install.

### Installation Instructions

**Step 1 — Download Python**

Visit [[python.org](https://www.python.org/downloads/windows/)](https://www.python.org/downloads/windows/) and install Python 3.11 or newer.

Ensure that the Windows Python launcher (`py`) is available.

**Step 2 — Download Campaign Forge**

Visit the official repository:

[[Campaign Forge on GitHub](https://github.com/liamupchurch-hue/CampaignForge)](https://github.com/liamupchurch-hue/CampaignForge)

Select **Code → Download ZIP**.

**Step 3 — Extract the Application**

Extract the downloaded ZIP into a folder you control, preferably outside Windows' `Program Files` directory.

**Step 4 — Launch Campaign Forge**

Open the extracted application folder and locate:

`start_windows.bat`

Double-click this file to begin setup.

On the first launch, Campaign Forge creates a local Python environment and installs the required dependencies.

Review the beta notice before proceeding.

**Step 5 — Create Your First Campaign**

Once Campaign Forge opens, create a new campaign or open an existing project.

Save your work regularly and maintain backups of both the campaign file and The Archives.

### Updating Campaign Forge

During beta development, we recommend extracting each new version into a separate folder rather than overwriting a working installation.

Before updating:

1. Save and back up your campaign files.
2. Export a backup of The Archives.
3. Keep your previous application version.
4. Extract the updated version into a new folder.
5. Test an existing campaign using a copy of your saved file.

Optional AI models installed through Ollama or ComfyUI are separate from the application and generally do not need to be downloaded again when Campaign Forge is updated.

### Building an Executable

The repository includes `build_windows.bat` for creating a local Windows executable using PyInstaller.

The current development executable is a one-folder build. The resulting `.exe` must remain alongside its supporting files.

A fully tested, signed Windows installer is a future release objective.

---

## 4. AI and Image Generation

Campaign Forge is being developed with optional integrations for local AI writing assistance and image generation.

### Local AI with Ollama

Ollama allows users to run compatible AI models on their own computers.

Campaign Forge can connect to an independently installed Ollama service for supported Oracle features.

Model capabilities and performance depend on the model selected and the user's hardware.

### Image Generation with ComfyUI

We're developing an integrated AI Art Studio powered by a separately installed ComfyUI instance.

The public v1.0.0 beta provides guided SDXL setup, while the experimental v1.1.0 development versions add direct image generation inside Campaign Forge.

Development features include:

- Positive and negative image prompts.
- Low, Medium, and High quality settings.
- Detection of locally installed models.
- Model compatibility checks.
- Generated image previews.
- PNG exporting.
- Saving generated artwork to The Archives.

SDXL image generation has been successfully tested through Campaign Forge.

Experimental support for additional architectures, including FLUX.1 and Z-Image Turbo, is being developed and requires further hardware testing.

Our goal is for a user to select an installed model, describe the artwork they want, and generate it without needing to manually construct a ComfyUI node workflow.

### Do I Need AI to Use Campaign Forge?

**No.**

AI is an optional enhancement.

The core campaign editor, character management, map tools, Archives, and book-building features are intended to remain usable without AI models or cloud subscriptions.

Third-party models may require substantial disk space, GPU resources, or separate licenses. External cloud services may charge usage fees.

No large AI model files or paid API credits are bundled with Campaign Forge.

---

## 5. The Future of Campaign Forge

Our long-term vision extends beyond the current beta.

We want Campaign Forge to become a complete tabletop campaign development environment, capable of supporting a Game Master from the first idea to the final adventure book.

### Phase One — Stability and Reliability

Our immediate priority is ensuring the application's fundamental systems are dependable.

This includes improving campaign saving, backups, importing, exporting, error handling, and compatibility between releases.

A creative application should never make users worry about losing months of work.

### Phase Two — Completing Our Core Tools

We intend to continue improving Cartography, Roster & Bestiary, Encounter Builder, The Archives, and Book Architect.

Our objective is to create workflows that feel connected, intuitive, and practical for real campaign development.

### Phase Three — Improving Creative Assistance

We plan to expand optional local AI integrations while maintaining clear privacy and user-control boundaries.

This includes more capable image workflows, better model detection, stronger source-grounded writing assistance, and smoother integration of generated artwork into campaign materials.

We want these features to make the application easier to use without requiring users to understand the technical details behind them.

### Phase Four — A Standalone Windows Application

One of our major development goals is moving beyond Python source distributions.

We want users to be able to download Campaign Forge, install it, and begin creating without configuring programming environments.

This requires additional testing, dependency reviews, installer work, and security checks.

### Phase Five — Steam Release

Our eventual ambition is to release Campaign Forge on Steam.

Before doing so, we intend to focus on:

- Reliability and data protection.
- A polished and understandable interface.
- Stable campaign creation and exporting.
- A dependable Windows installer.
- Clear documentation and support.
- Appropriate software licensing and distribution reviews.

**A Steam release is a long-term goal, not an announced launch date.**

We are currently keeping development costs at zero and prioritizing improvements to the application itself.

---

## 6. What Campaign Forge Is Not

We believe it's important to be transparent about the application's current limitations.

Campaign Forge is not yet:

- A fully rules-validated Dungeons & Dragons or Pathfinder character builder.
- A replacement for a virtual tabletop such as Foundry VTT or Roll20.
- A guaranteed accurate AI writing or artwork system.
- A commercially polished, signed Windows installer.
- A finished Steam product.

We are developing these creative tools incrementally and relying on actual testing to determine what is ready.

Campaign Forge is an independent project and is not officially affiliated with Wizards of the Coast, Paizo, or the publishers of the tabletop systems it may help support.

---

## 7. Community Feedback and Development

Campaign Forge is actively evolving, and community feedback is a valuable part of that process.

If you encounter a bug, have an idea for a new feature, or believe an existing workflow could be improved, we'd love to hear about it.

You can contribute by testing new builds, reporting issues, suggesting improvements, and sharing your experiences.

### Useful Links

**[[Official GitHub Repository](https://github.com/liamupchurch-hue/CampaignForge)](https://github.com/liamupchurch-hue/CampaignForge)**

Download the source, review development progress, and explore the application.

**[[Report a Bug or Suggest a Feature](https://github.com/liamupchurch-hue/CampaignForge/issues)](https://github.com/liamupchurch-hue/CampaignForge/issues)**

Submit feedback, report problems, or suggest improvements.

**[[Development Roadmap and Steam Readiness](https://github.com/liamupchurch-hue/CampaignForge/blob/main/STEAM_READY_CHECKLIST.md)](https://github.com/liamupchurch-hue/CampaignForge/blob/main/STEAM_READY_CHECKLIST.md)**

Follow our development priorities and outstanding requirements for a future release.

**[[Experimental Art Studio Development](https://github.com/liamupchurch-hue/CampaignForge/pull/2)](https://github.com/liamupchurch-hue/CampaignForge/pull/2)**

Follow the ongoing integration of ComfyUI and additional image-generation models.

Please avoid sharing passwords, API keys, unpublished private campaign material, or other sensitive information in public issue reports.

---

## 8. A Final Word

Campaign Forge is being built around the idea that every campaign starts somewhere.

Sometimes it's a name written on a scrap of paper. Sometimes it's a character, a mysterious ruin, a forgotten kingdom, or an entire world that has existed in someone's imagination for years.

Our hope is to create a place where those ideas can grow.

A place where characters become stories, stories become adventures, and adventures become worlds.

**Your imagination builds the world. Campaign Forge helps bring it to life.**

---

*Campaign Forge is currently experimental community-beta software. Features may change, and bugs or data loss are possible. Maintain backups and review the repository's licensing, privacy, and beta notices before use.*
