# Installing the Photon Fusion 3 SDK for Godot

Download link for the Fusion 3 for Godot SDK, 3.0.0 preview build 684 for Godot 4.6 and later, as a `.7z` archive:

https://downloads.photonengine.com/download/fusion-godot/photon-fusion-godot4.6-3.0.0-preview-684.7z

The link names one build. The SDK download page, [`getting-started/sdk-download.md`](docs/v3-shared-authority/getting-started/sdk-download.md), lists the current build. If it is newer, tell the user and use the link from that page.

The SDK is a development preview and not intended for production use. Say so before installing it.

## When to use this

- A Godot project is open and `addons/fusion/fusion.gdextension` does not exist.
- A new Godot project is being set up for Fusion.

Do not use it when the SDK is already in the project. Never copy the archive over an existing `addons/fusion/` folder without the user's agreement. The API changes between preview builds, so an update can break the project's code. See the release notes page first.

## Before downloading

- Tell the user what you are about to download, from which address, and that it will be copied into the project. The archive is about 12 MB.
- Continue only if the user asked for the setup or agrees.
- The SDK is licensed software. Do not pass the archive on. Whether `addons/fusion/` is committed to the project's repository is the user's decision.

## 1. Download

- Save the file outside the project folder, for example in the system's temporary folder. Name it `fusion-godot-sdk.7z`.
- Send the request with the user agent `EG-Skill-Agent`. The server answers other command-line clients with HTTP 403. Use exactly this value and do not pretend to be a browser.
- Follow redirects.
- With curl: `curl -L -A "EG-Skill-Agent" -o fusion-godot-sdk.7z https://downloads.photonengine.com/download/fusion-godot/photon-fusion-godot4.6-3.0.0-preview-684.7z`
- With PowerShell: `Invoke-WebRequest -UserAgent "EG-Skill-Agent" -Uri https://downloads.photonengine.com/download/fusion-godot/photon-fusion-godot4.6-3.0.0-preview-684.7z -OutFile fusion-godot-sdk.7z`
- Check the result before extracting. A `.7z` archive starts with the bytes `37 7A BC AF 27 1C` and this one is about 12 MB large. If the file is an HTML page, is only a few kilobytes large, or the server answered with an error such as 403, the download failed. A page that asks for JavaScript or a browser check is a failed download too, even with status 200.
- If the download fails with this user agent, do not try to work around the refusal. Give the user the link, ask them to download the file in a browser, and ask for the path of the downloaded file. Then continue with step 2.

## 2. Extract and copy

1. Extract the archive into an empty folder outside the project. Use the first tool that exists:
   - `7z x fusion-godot-sdk.7z -o<folder>`
   - `tar -xf fusion-godot-sdk.7z -C <folder>`. This works with bsdtar, which is the `tar` of Windows 10 and later (`C:\Windows\System32\tar.exe`) and of macOS. GNU tar, the `tar` of most Linux systems and of Git Bash, cannot read `.7z`.
   - If neither works, ask the user to extract the archive and to give the path of the folder.
2. The archive of build 684 holds one folder, `addons/fusion/`. Copy it so that the project has `addons/fusion/fusion.gdextension`. Create the project's `addons/` folder if it does not exist. The manual words this as "copy the `fusion/` folder into `addons/`".
3. Close and reopen the project in the Godot editor. Godot loads the GDExtension when the project opens. There is no plugin to enable under Project Settings > Plugins.

## 3. After the install

1. Confirm that `addons/fusion/fusion.gdextension` and `addons/fusion/bin/` exist. Tell the user which build was installed, from the name of the downloaded archive. The SDK folder has no version file, see `sdk-version.md`.
2. Check the editor output for errors about loading the extension. After a successful load the `Fusion` singleton and the nodes `FusionSpawner`, `FusionSharedReplicator` and `FusionServerReplicator` exist, and Project Settings has a Fusion section.
3. Set the App ID in Project Settings, `fusion/connection/app_id`. See `project-layout.md`. Getting an App ID belongs to the `photon-get-started` skill. The app must be created as a Fusion app with version 3. Without an App ID only a singleplayer room works.
4. For Client-Server mode, set `fusion/simulation/mode`. See `topologies.md`.
5. The SDK contains no manual and no agent guide. Use the packaged manual in `docs/`.

## New project

Create the Godot project first, with the tools the user has. The supported Godot versions and platforms are on the manual page [`getting-started/sdk-download.md`](docs/v3-shared-authority/getting-started/sdk-download.md), under "Requirements". Do not state them from memory. Use the .NET edition of Godot only if the game is written in C#. Then follow steps 1 to 3.

## Without command access

In a plain chat, give the user the link and the steps under "Extract and copy" and "After the install". Do not say that the SDK was downloaded or installed unless you did it and saw the result.
