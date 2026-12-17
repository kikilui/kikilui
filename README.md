# Kikilui

Kiki is an assistant that runs on your own Windows PC. This repository
holds PC releases and this page. It does not promise source code.

Kiki 0.1.28 is for 64-bit Windows (x64).
Release page: https://github.com/kikilui/kikilui/releases/tag/v0.1.28
Installer: https://github.com/kikilui/kikilui/releases/download/v0.1.28/KikiSetup-0.1.28.exe

`KikiSetup-0.1.28.exe` is 160,387,973 bytes (about 160.4 MB). Its
SHA-256 is
`2199d6a30ed7cc46947ffca9c020328409ee1e0c5b6468ded1fc1a1f24c1f12b`.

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

0.1.28 fixes a game job asking again after you gave it a name, and
pale Activity text that was hard to read. The name fix was tested in
the sandbox; a full live game-building drive is still unproven.

0.1.28 is an early prerelease. One isolated test passed the core path with an existing
Qwen4 brain on one Windows PC. Fresh downloads, voice, pictures, 3D,
video, music, browser use, phone features, the vault, admin prompts, a
real GitHub update, a fresh PC, and other hardware are still unproven.
Read the release notes before installing.

The update zip on a release contains only `App/` and `Launcher/` files.
It does not update the popout, Python, tools, brains, or modules.

PC page: https://kikilui.com
Separate Android app: https://kikilui.app
Support: hello@skybaddies.com
