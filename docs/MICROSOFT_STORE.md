# Microsoft Store package

The same exe the setup.exe and the MSI install is also packed into an MSIX for the Microsoft Store.
The Store signs what it publishes, so Store installs do not get the SmartScreen warning the
unsigned installers do (CODE_SIGNING.md).

## How it is built

- `packaging/msix/AppxManifest.xml` - the package manifest. Identity `monsama.NOBSSQLEditor`,
  publisher `CN=83AA0FC0-032F-4377-A730-A1EA43146C8F`, as Partner Center reserved them
  (Product management > Product identity). The Store refuses a package whose values differ.
- `packaging/msix/Assets/` - the logos, made from `src-tauri/icons/icon.png`.
- `store-logos/` - the images for the Store listing, uploaded by hand in Partner Center (Store
  listings > Store logos): box art at 2160x2160 and 1080x1080 and a 300x300 tile icon, rendered
  from `box-art.svg`. They are not in the package.
- `packaging/msix/pack.ps1` - copies the built exe and the assets into a layout folder, fills in
  the version and packs it with the Windows SDK's makeappx. The version gets a fourth part, 0:
  1.6.3 is 1.6.3.0, which is what the Store requires.
- `build.yml` runs it on every tag and keeps the `.msix` as the `microsoft-store-msix` artifact of
  the run. It is not put on the GitHub release: unsigned, it cannot be installed from a download.

Locally, after `npm run tauri build -- --no-bundle`: `pwsh packaging/msix/pack.ps1` writes
`dist/NOBS.SQL.Editor_<version>.0_x64.msix`. To run it on a machine with Developer Mode on, without
signing, register the layout folder: `Add-AppxPackage -Register dist/msix-layout/AppxManifest.xml`.

## What is different in the Store copy

The exe finds out at startup whether it runs from a package (`store_package` in `main.rs`) and then:

- **Updates come from the Store.** The update notice, the "Check for updates" settings and
  `update_install` are off. Settings > Updates says the Store installs them.
- **No client tool download.** Store policy does not allow an app to download programs that extend
  it, so the "Download MariaDB / MySQL client tools" buttons are hidden. Tools that are installed
  or selected by path are found and used as in any other install.
- **New settings live in the package.** Windows keeps the files and folders a packaged app
  creates under AppData in `%LOCALAPPDATA%\Packages\monsama.NOBSSQLEditor_<id>\LocalCache`, shown
  to the app merged with the usual folders, and deletes them when the app is uninstalled. Files
  that were already there - a setup.exe install's settings folder - are changed in place, so on a
  machine that had the setup.exe first, both copies share one set of settings and connections,
  and uninstalling the Store copy leaves them. "Open folder" sends Explorer to whichever of the
  two holds the folder.
- **Passwords are shared.** They are in Windows Credential Manager, which is not virtualized.
- **WebView2 is not bundled.** It is part of Windows 11 and of every updated Windows 10, and the
  package requires Windows 10 1809 or later.

## To check on a real install

- An SSH tunnel with a password: ssh.exe asks this exe for it (SSH_ASKPASS), started from inside
  the package's install folder.
- Export and Import with tools selected by path.
- "Open folder" for the settings and the tools.

## Submitting

In Partner Center, under the reserved app, a new submission needs:

1. **Packages** - the `.msix` from the `microsoft-store-msix` artifact of the tag's build run.
2. **Pricing and availability** - free, markets.
3. **Properties** - category Developer tools; privacy policy URL
   https://github.com/monsama/nobs-sql-editor/blob/main/PRIVACY.md (required, because the app
   handles credentials and database contents).
4. **Age ratings** - the questionnaire.
5. **Store listings** - description and at least one screenshot.
6. **Submission options** - the `runFullTrust` capability needs a reason: a desktop database
   client that runs the mysql and mysqldump tools and ssh.exe, and reads and writes files the user
   picks.
