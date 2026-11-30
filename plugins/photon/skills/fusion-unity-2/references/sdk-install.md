# Installing the Photon Fusion 2 SDK

Download link for the latest Fusion 2.1 SDK, as a `.unitypackage`:

https://downloads.photonengine.com/download/latest/photon-fusion-sdk-2-1

## When to use this

- A Unity project is open, `Assets/Photon/Fusion/` does not exist, and `Packages/manifest.json` lists no Fusion package.
- A new Unity project is being set up for Fusion.

Do not use it when the SDK is already in the project. Updating an existing SDK is a different procedure, described on the manual page `getting-started/sdk-download.md`. Never import the package over an existing SDK folder without the user's agreement.

## Before downloading

- Tell the user what you are about to download, from which address, and that it will be imported into the project. The package is about 7 MB.
- Continue only if the user asked for the setup or agrees.
- The SDK is licensed software. Do not commit the `.unitypackage` file to source control and do not pass it on.

## 1. Download

- Save the file outside the project's `Assets` folder, for example in the system's temporary folder. Name it `fusion-sdk.unitypackage`.
- Send the request with the user agent `EG-Skill-Agent`. The server answers other command-line clients with HTTP 403. Use exactly this value and do not pretend to be a browser.
- Follow redirects.
- With curl: `curl -L -A "EG-Skill-Agent" -o fusion-sdk.unitypackage https://downloads.photonengine.com/download/latest/photon-fusion-sdk-2-1`
- With PowerShell: `Invoke-WebRequest -UserAgent "EG-Skill-Agent" -Uri https://downloads.photonengine.com/download/latest/photon-fusion-sdk-2-1 -OutFile fusion-sdk.unitypackage`
- Check the result before importing. A `.unitypackage` is a gzip archive: the file starts with the bytes `1F 8B` and is several megabytes large. If the file is an HTML page, is only a few kilobytes large, or the server answered with an error such as 403, the download failed.
- If the download fails with this user agent, do not try to work around the refusal. Give the user the link, ask them to download the file in a browser, and ask for the path of the downloaded file. Then continue with step 2.

## 2. Import

Use the first that applies. `<package>` is the full path of the downloaded file.

- **Editor open:** `unity command script eval 'UnityEditor.AssetDatabase.ImportPackage("<package>", false);' --project-path <project>`
  This needs the `com.unity.pipeline` package. Alternatively run the same C# through another editor bridge or MCP tool.
- **Editor closed:** start the project's Unity editor in batch mode with the arguments `-batchmode -projectPath <project> -importPackage <package> -quit`. This fails while the project is open in an editor.
- **With the user:** menu `Assets > Import Package > Custom Package`, select the file and import everything.

The two commands use Unity's own package import and are not taken from the SDK's agent guide. If neither can run, use the menu path.

## 3. After the import

1. Confirm that `Assets/Photon/Fusion/build_info.txt` exists and read the version from it. Compare it with `sdk-version.md` and tell the user the version that was installed.
2. Check the Unity console or log for compile errors.
3. The Fusion Hub opens after the import, `Tools > Fusion > Fusion Hub`. It asks for the App ID, which is stored in `PhotonAppSettings`. Getting an App ID belongs to the `photon-get-started` skill. Without an App ID only `GameMode.Single` works.
4. From build 2599 on, the package contains the agent guide and the manual. Installing the manual into the project is optional, see `project-layout.md`.

## New project

Create the Unity project first, with the tools the user has. The supported Unity versions and platforms are on the manual page [`getting-started/sdk-download.md`](docs/getting-started/sdk-download.md), under "Requirements". Do not state them from memory. Then follow steps 1 to 3.

## Without command access

In a plain chat, give the user the link and the menu path from step 2, then the steps under "After the import". Do not say that the SDK was downloaded or imported unless you did it and saw the result.
