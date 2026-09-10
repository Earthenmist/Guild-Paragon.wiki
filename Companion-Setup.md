# Companion: Installation and First Sync

This walkthrough gets the desktop app producing a valid file and WoW loading it. Applying notes is a separate step in [Companion In-Game Setup](Companion-In-Game-Setup).

## 1. Download and install

Open [Guild Paragon Companion releases](https://github.com/Earthenmist/GuildParagonCompanion-Releases/releases) and download **GuildParagonCompanion.Setup.msi** from the latest release. This guide covers 1.0.18.

Exit an older companion through its tray **Exit** action before upgrading. Run the MSI, follow its prompts and use **Launch Guild Paragon Companion** at the end, or open it from the Start menu.

The installer installs for the machine and registers Windows startup. Administrator approval may be requested. It is a Windows app, not a ZIP to put inside AddOns.

![Companion release Assets containing the MSI installer](images/companion-download-msi.png)

Expand Assets and download GuildParagonCompanion.Setup.msi.

## 2. Create Blizzard API credentials

1. Open **Help** in the companion and choose **Open Battle.net Developer Portal**, or go to the [Battle.net Developer Portal](https://develop.battle.net/).
2. Sign in to your Battle.net account in the browser.
3. Open **API Access → Manage Your Clients**, then choose **Create Client**.
4. Enter a descriptive **Client Name**. Client names must be globally unique across all developer accounts, so choose a distinctive name. Complete the form's client information as described below.
5. After creating it, copy the **Client ID** and **Client Secret** into the companion's corresponding fields in step 4 below.

Blizzard's [official client setup example](https://github.com/Blizzard/oauth-client-sample#creating-an-oauth-client) documents the API Access/Create Client route. Portal wording may change.

The companion uses the **client credentials** flow; it does not ask for your Battle.net account password or an in-game character login. For a client without a service URL, select **I do not have a service URL for this client**. In **Intended Use**, explain how and from where you will call the API, such as using the Windows Companion to fetch your guild's roster and available character profiles. **Service URL** and **Redirect URLs** are separate fields. This walkthrough verified successful client creation with Redirect URLs left blank and **I do not have a service URL for this client** selected.

![Battle.net API Access Manage Your Clients page with Create Client](images/companion-api-access.png)

After signing in, open API Access → Manage Your Clients, then choose Create Client.

![Create Client form with empty fields and the no-service-URL option](images/companion-api-create-client.png)

The client form includes Client Name, Redirect URLs, Service URL and Intended Use, plus an option for clients without a service URL.

![Populated client form with blank Redirect URLs and the no-service-URL option selected](images/companion-api-client-details.png)

Enter a unique client name and describe the Companion’s local desktop use. This example leaves Redirect URLs blank and selects ‘I do not have a service URL for this client.’

Choose your own unique client name; the illustrated name may already be taken.

![Manage Client after creation with the Client ID redacted and Client Secret hidden](images/companion-api-client-created.png)

After saving, Manage Client displays the Client ID and access to the Client Secret. The ID is redacted and the secret remains hidden. This client was created with no Redirect URLs or service URL.

The portal warns that changes may take up to ten minutes to take effect.

## 3. Choose the correct WoW installation

Click **Browse…** beside **World of Warcraft folder:**. Select **`_retail_\Wow.exe`** inside the intended WoW installation. After selecting the executable, the displayed **World of Warcraft folder:** path is the parent installation folder, such as `C:\Program Files (x86)\World of Warcraft`. The app adds the selected client folder itself.

Choose **_retail_** in **Client:**. Although the selector also contains `_beta_` and `_ptr_`, this guide is for the supported Retail installation.

Check the displayed root path carefully if you have more than one WoW installation. Do not select a random file several folders below AddOns: the browse logic only recognises the immediate client-folder layout.

![Browse dialog with Wow.exe selected in the Retail installation](images/companion-select-wow-exe.png)

Browse to your World of Warcraft installation, open `_retail_`, select Wow\.exe and click Open.

## 4. Enter guild and API settings

**Guild Settings** is expanded by default. Fill in:

| Field | Enter |
| --- | --- |
| Region | The API region, such as `eu`, `us`, `kr` or `tw` |
| Guild realm slug | The realm identifier used by Blizzard's API, generally lower-case with hyphens for spaces |
| Guild name | Your guild's actual name |

Expand **Blizzard API Settings**, which starts collapsed. Enter **Client ID** and **Client Secret**. The secret box masks its contents.

The app trims these values and lowercases region/realm slug, but it does not turn an arbitrary realm display name into a verified slug. Use the guild's correct realm identifier.

Press **Save Settings** inside this section. It stores the guild and API configuration together. **Configured** confirms stored input, not successful API authentication. Run **Sync Now** and review its result to check that the app can fetch data.

Credentials are stored in this Windows user's `%LOCALAPPDATA%/GuildParagonCompanion/settings.json`. That local JSON is not encrypted by the app. Keep it private; do not attach it to a bug report or share it with guildmates.

![Companion configuration with Retail selected and guild and API values redacted](images/companion-guild-api-settings.png)

Select `_retail_`, enter your region, guild realm slug and guild name, then expand Blizzard API Settings and enter your Client ID and Client Secret. Click Save Settings. Configuration values are redacted.

## 5. Run the first sync

Click **Sync Now** once and wait. The app fetches the guild roster, then character profiles. The progress line shows processed, written and skipped counts.

At completion, look for **Wrote … entries. Skipped …** and the output path. Some profiles return Not Found or lack specialization/equipped item level; those characters are skipped while available profiles continue. A few skipped profiles do not mean the entire sync failed.

Do not repeatedly press Sync Now while a run is active. There is no dedicated Cancel control in this version.

![Completed desktop sync with written and skipped totals and output path](images/companion-desktop-sync.png)

This completed sync wrote 430 entries and skipped four profiles. Character names and guild details are redacted.

![Generated Companion data-addon folder containing the status, roster and TOC files](images/companion-generated-files.png)

The Companion creates its separate GuildParagonCompanionData folder under `_retail_\Interface\AddOns`, containing CompanionStatus.lua, ExternalRoster.lua and GuildParagonCompanionData.toc.

![Companion sync processing 10 of 434 members with provisional counts](images/companion-sync-progress.png)

Companion sync in progress: 10 of 434 members processed, with 10 written and none skipped so far. These counts are provisional.

**Auto-sync every 45 minutes** enables later desktop syncs while the Companion application remains running. It does not load the generated files into WoW or apply notes by itself.

## 6. Load the data in WoW

After first setup, **restart WoW completely** so it discovers the new folder. Enable **Guild Paragon** and **Guild Paragon Companion Data** in the Retail AddOns list.

![Retail AddOns list with Guild Paragon and Guild Paragon Companion Data enabled](images/installation-addon-enabled.png)

Guild Paragon Companion Data is optional for ordinary addon use, but must be enabled here to load the generated snapshot. Your AddOns list may look different with other addons installed.

Log into the intended guild. The files must match the guild, realm and client being used. Before the guild is configured, an eligible officer can use **Settings > General > Companion > Set Up Companion**. After configuration, use the **Companion** tab in Settings. Existing users should not reset their setup to reproduce the first-time view.

For a first-time setup, you have now fetched and loaded data; these steps do **not choose a note destination or apply notes**. Existing users may already have a saved destination and startup auto-apply configured. Continue to [Companion In-Game Setup](Companion-In-Game-Setup).

---

[Home](Home) · [Previous: Guild Paragon Companion](Companion-Overview) · [Next: Companion: In-Game Setup and Notes](Companion-In-Game-Setup)
