# Install And Update CycleCode

[Overview](README.md) · [First project walkthrough](GETTING-STARTED.md) · [Data and backups](DATA-AND-PRIVACY.md)

## Before You Start

- These installation steps target Windows x64. Check the selected release for exact requirements and attached packages; availability on other platforms depends on that release.
- The desktop package is designed to include its Java runtime. A separate Java installation is not required for the application itself.
- Install Git separately for repository operations. Project builds need their own tools, such as Node.js/npm or JDK/Maven. The bundled application runtime does not replace them. CycleCode does not install them for you; it tells you which ones are missing (see [When a tool or Git is missing](#when-a-tool-or-git-is-missing)).
- AI features require a configured provider. Accounts, credentials, network access and local model setup depend on your provider. Coding-agent integrations may also require separately installed CLI tools and authentication.

## Windows Installation

1. Open the official [Releases](https://github.com/cyclecode-labs/releases/releases) and read the build's requirements, release notes and known limitations.
2. Download its Windows x64 setup executable from the attached application assets. Compare its SHA-256 checksum with the published value when provided.
3. Run the installer and launch CycleCode. Read and explicitly accept the bundled license and distribution terms, then configure your AI connection in the setup wizard.

Unsigned builds are labeled accordingly. Windows may show an unknown-publisher or SmartScreen warning. A checksum checks file integrity; it does not verify the publisher. Review the release information before deciding whether to run an unsigned build.

GitHub's automatically generated **Source code** archives contain this release repository, not an installable application. Use the application assets attached to the release. Portable packages, if offered, have separate instructions in their release notes.

The application shows the full terms on first launch and requests acceptance again when bundled terms change. Declining closes the application before its backend starts.

## When A Tool Or Git Is Missing

A web application needs Node.js (npm comes with it). A Java application needs Java and Maven. Every project needs Git before its code is built. Writing the documents, from Discovery to the Plan, needs none of them.

**In setup.** The step **Build tools** shows Node.js and npm, Java and Maven, and Git, each as allowed, found or not installed. For anything missing it names the official download page. If you are not sure which one you need, install Node.js. After installing, allow the tools in this step or later in **Settings → Development tools**; Git needs no allowing. When you return to the window, the step looks again. **Not now** goes on without allowing anything.

**While Git is missing,** the window shows "Git not found" with a link to the Git download page. The notice goes away by itself after you install Git.

**In an Auto run,** CycleCode writes the documents first. Before the first task it pauses once and says in one sentence what is not installed or not yet allowed, where to download it, and which button to press. It names only what your project needs. Then:

1. Install what the sentence names. Use the standard installer, or for Maven, which has no installer, unpack it into `Program Files` or your user folder.
2. Allow the tools in **Settings → Development tools**.
3. Choose **Continue**. The same run goes on. You do not need to restart CycleCode.

If a check of a task could not run because a tool was missing, the task page says what is missing and offers **Check again**. Press it after installing and allowing the tool.

**Git and your project folder.** Once Git is installed, a project folder that CycleCode created becomes a Git project by itself. For a folder you chose yourself, use **Initialize Git** in Project settings and then choose **Continue**.

If CycleCode does not find a tool you installed in an unusual place, add it with **Add manually** in **Settings → Development tools**.

## Updates

Updates are manual:

1. Create and verify a [local backup](DATA-AND-PRIVACY.md#backups-and-restore). Back up source repositories separately. A newer version may change data in ways older versions cannot read.
2. Download the newer application package from the official [Releases](https://github.com/cyclecode-labs/releases/releases).
3. Follow that release's upgrade instructions. Preserve the backup if rollback may be needed; restore requires a compatible schema.

**Settings → Updates** lets you check for releases, choose a channel and control scheduled checks. Automatic checks are on by default; your saved preference is kept. A green icon beside the application logo opens a newer release in your browser. Download and installation remain manual; an announcement can appear before an installer is attached.

### Upgrading To 0.1.0

Back up and verify your profile before upgrading. Back up your repositories separately. Released preview.6 through preview.13 profiles can upgrade directly. For preview.5 or earlier, open the profile in preview.6 first or start a new one.

This release changes the stored data format, and older versions cannot open an upgraded profile. To go back, use your pre-upgrade backup.

Before you run the installer:

- Finish a merge that is in progress.
- Let any automatic run finish. The update stops tasks that run in Semi-auto; choose **Semi-auto** again to go on. A result that is already developed is kept.
- Close CycleCode.

On the first start, CycleCode shows the changed distribution terms and asks you to accept them. If an intermediate preview.11 development build migrated your profile using the earlier schema 98, create a new profile and retain the old one for reference. [0.1.0 release notes](release-notes/0.1.0.md)

### Upgrading To Preview.13

Back up and verify your profile before upgrading. Back up your repositories separately. Released preview.6 through preview.12 profiles can upgrade directly; preview.13 does not change the stored data format. For preview.5 or earlier, open the profile in preview.6 first or start a new one.

Let any automatic run finish and close CycleCode before you run the installer.

If an intermediate preview.11 development build migrated your profile using the earlier schema 98, create a new profile and retain the old one for reference. Profiles from preview.13 development builds can upgrade. To roll back, use your pre-upgrade backup. [Preview.13 release notes](release-notes/0.1.0-preview.13.md)

### Upgrading To Preview.12

Back up and verify your profile before upgrading. Back up your repositories separately. Released preview.6 through preview.11 profiles can upgrade directly. For preview.5 or earlier, open the profile in preview.6 first or start a new one.

If an intermediate preview.11 development build migrated your profile using the earlier schema 98, create a new profile and retain the old one for reference. Profiles from preview.12 development builds can upgrade. To roll back, use your pre-upgrade backup. [Preview.12 release notes](release-notes/0.1.0-preview.12.md)

### Upgrading To Preview.11

Back up and verify your profile before upgrading. Back up your repositories separately. Released preview.6 through preview.10 profiles can upgrade directly. For preview.5 or earlier, open the profile in preview.6 first or start a new one.

If an intermediate preview.11 development build already migrated your profile using the earlier migration history (including schema 98), create a new profile and retain the old one for reference. To roll back, use your pre-upgrade backup. [Preview.11 release notes](release-notes/0.1.0-preview.11.md)

### Upgrading To Preview.10

Create and verify a profile backup, and back up your source repositories separately. Released preview.6 through preview.9 profiles can upgrade directly. If you used an intermediate preview.10 development build with the earlier schema 96–101 migration history, create a new profile and retain the old one for reference. Keep your backup for rollback. [Preview.10 release notes](release-notes/0.1.0-preview.10.md)

### Upgrading To Preview.9

Back up your profile and source repositories before upgrading. Released preview.6, preview.7 and preview.8 profiles can upgrade directly. If you used an intermediate preview.9 development build with the V095–V100 chain, use a new profile. Download the application from the [official preview.9 release](https://github.com/cyclecode-labs/releases/releases/tag/0.1.0-preview.9). [Preview.9 release notes](release-notes/0.1.0-preview.9.md)

### Upgrading To Preview.8

Preview.8 was published on 2026-11-18. Create and verify a profile backup first, and keep it for rollback.

- Released **preview.7** profiles apply the new migration and retain project data. **Preview.6** can upgrade directly through the retained migration chain. Do not reopen a migrated profile in an older preview.
- **Preview.5 and older:** open once with preview.6 first, or create a new profile.
- **Intermediate preview.8 development builds with the former V094–V096 chain:** create a new profile. Their migration history is incompatible with the release squash. Earlier unsupported development profiles remain unsupported; do not rewrite history manually.
- **Known desktop blocker:** saving API-key plugin secret slots (`anthropic-api`, `openai-api`, `gemini-api`) returns `SECRET_STORE_UNAVAILABLE` (CC-GF-201). CLI-provider paths are separate; no real-provider rerun was performed for this release.

See the [preview.8 release notes](release-notes/0.1.0-preview.8.md) for scope and qualification limits. Updates remain manual.

### Upgrading To Preview.7

Back up and verify your profile before upgrading. Preview.6 is the supported upgrade source; preview.7 adopts its schema history and applies the new migrations while retaining project data. Keep the backup for rollback; do not reopen a migrated profile in preview.6.

- **Preview.5 or older:** open the profile once with preview.6 first, or create a new profile. Preview.7 refuses direct upgrades from older schemas.
- **Unreleased development builds with the old, unsquashed migration history beyond preview.6:** create a new profile. Intermediate preview.7 profiles with a migration checksum from before the final release squash also require a new profile. Do not manually rewrite schema history.
- Review **Routing** after upgrading: web search and web-page tools are enabled for Discovery, Product Analyst, Project Manager and Architect, including existing built-in settings where supported.
- Use **Update task** if a prepared task lacks the current mandatory checks, including the application-start check where applicable.

See the [preview.7 release notes](release-notes/0.1.0-preview.7.md) for details and limitations.

### Upgrading From Preview.5 To Preview.6

Existing Project Baseline documents do not migrate into Run Profiles. Ask the Architect to propose profiles again, then approve them in chat or under **Project Settings → Run profiles**.

Use **Update task** if an older prepared task package reports missing or outdated project test checks. See the [preview.6 release notes](release-notes/0.1.0-preview.6.md) for details and qualification limits.

## Next Step

Follow the [first project walkthrough](GETTING-STARTED.md) to configure one connection and start with a small idea.
