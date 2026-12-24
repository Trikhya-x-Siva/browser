# Browser (working title)

A Windows browser built on [Helium](https://github.com/imputnet/helium-windows),
which is built on Chromium and ungoogled-chromium.

Not affiliated with or endorsed by the Helium authors.

## Build it

Actions > **Build browser** > Run workflow. It runs on GitHub's standard Windows
runners, which are free for public repositories, in up to 15 stages plus packaging.
Expect a full build to take most of a day or longer. The result is an artifact named
`browser-windows-x64-portable`.

The build is unsigned and has no automatic updates. Run the portable copy with its own
profile, so that it doesn't share data with an installed Helium:

    chrome.exe --user-data-dir="%LOCALAPPDATA%\OurBrowserTest"

## Change it

Put `.patch` files in `patches/` and list them, one per line, in `patches/series`.
They're applied after Helium's own patches. `HELIUM_REF` in the workflow sets the
Helium release to build on; raise it to pick up security updates.

## Licence

GPL-3.0, as Helium is. Chromium and other included parts keep their own licences.
