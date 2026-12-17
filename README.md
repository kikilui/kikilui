# Kikilui

Kiki is an assistant that runs on your own Windows PC. This repository
holds PC releases and this page. It does not promise source code.

Kiki 0.1.33 is for 64-bit Windows (x64).
Release page: https://github.com/kikilui/kikilui/releases/tag/v0.1.33
Installer: https://github.com/kikilui/kikilui/releases/download/v0.1.33/KikiSetup-0.1.33.exe

`KikiSetup-0.1.33.exe` is 160,472,067 bytes (about 160.5 MB). Its
SHA-256 is
`757eb2ddb76ec23f099ca0f89ba1e919daccf38c059498537ac8ad5b4afaaef9`.

The installer is unsigned. Windows SmartScreen may say "unknown
publisher". The release has SHA-256 checksums only and no release
signature. Check `SHA256SUMS.txt` before running a file you downloaded.

The installer does not contain a brain or the large optional modules.
Setup checks the PC, can test and reuse a compatible brain already on
it, and asks before downloading a brain or modules you pick. Sizes and
what fits depend on your hardware and choices.

Kiki includes a launcher, chat, desktop popout, Activity, files,
memory, goals, schedules, coding with your chosen local brain, and
catalog entries for voice, pictures, 3D, video, music, browser use,
and PC control. PC control is off unless an admin turns it on. A brain
should only be called ready after a real reply and tool test.

0.1.33 uses Java and the Android SDK already on the PC instead of
asking to download them again, and fixes a stale "Testing a tool
call" label that could stay on screen with Send off after the brain
was already Ready.

0.1.33 is an early prerelease. Fresh downloads, voice, pictures, 3D,
video, music, browser use, phone features, the vault, admin prompts, a
real GitHub update, a fresh PC, and other hardware are still unproven.
Read the release notes before installing.

The update zip on a release contains only `App/` and `Launcher/` files.
It does not update the popout, Python, tools, brains, or modules.

PC page: https://kikilui.com
Separate Android app: https://kikilui.app
Support: hello@skybaddies.com
