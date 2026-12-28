# Publishing a new version

The app reads a small description (`opd-update.json`) from the update address, checks its signature, and only then offers the new `OpdApp.exe`. The website is therefore only a shelf: whoever controls it still cannot make the app take a program that was not signed with the private key.

- **Shelf:** https://github.com/Yash-1-IN/opd-app-releases (public; holds the program, its signed description and this page, no source code)
- **Update address, built into the app since 2.1.1:** `https://github.com/Yash-1-IN/opd-app-releases/releases/latest/download/opd-update.json`

**The program is public: anyone can download it.** So it must hold nothing about the clinic, its doctor or its patients. The letterhead is only in the app's Settings on the clinic's own computer (see "The letterhead"). Step 4 checks this every time.

**The private key**, `opd-update-PRIVATE.pem`, belongs on a USB drive, with a second copy elsewhere: never in a repository (`.gitignore` refuses `*.pem`), on the web or on the clinic's computer. Whoever has it can make updates the app accepts. If it is lost, the next version has to be carried to the clinic by hand with a new key inside.

## Each new version

In Git Bash, in the source folder `opd-app`. The example publishes 2.2.0.

1. Raise `<Version>` in `OpdApp.csproj`. The app refuses the same or a lower number. (2.1.2 was used once for a trial: take 2.1.3 or higher.)
2. Build:

       dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:PublishReadyToRun=true -p:IncludeNativeLibrariesForSelfExtract=true

3. Test (about a minute; works on copies, SOURCE.db is an unencrypted copy of the records and is only read):

       tools/selftest.sh bin/Release/net10.0-windows/win-x64/publish/OpdApp.exe SOURCE.db NEW-WORK-FOLDER

4. Privacy check. It must end with `CLEAN`. If not, stop: do not publish.

       python tools/privacy-check.py bin/Release/net10.0-windows/win-x64/publish/OpdApp.exe clinic-letterhead.json SOURCE.db

5. Plug in the USB drive with the key, then sign and rehearse. `-Rehearse` names the version the clinic uses now:

       powershell -ExecutionPolicy Bypass -File tools/publish-update.ps1 -BaseUrl "https://github.com/Yash-1-IN/opd-app-releases/releases/download/v{version}" -Rehearse "C:\path\to\the\version\in\use\OpdApp.exe"

   It must say `REHEARSAL PASSED`. The three files are then in `dist/OpdApp-2.2.0/`. Unplug the USB drive.
6. Publish (once: `gh auth login`). GitHub shows nothing until all three files are up, so the clinic never sees half of it:

       V=2.2.0
       gh release create v$V dist/OpdApp-$V/OpdApp.exe dist/OpdApp-$V/opd-update.json dist/OpdApp-$V/opd-update.json.sig --repo Yash-1-IN/opd-app-releases --title "OPD App $V" --notes "What is new, in one line. No clinic or patient details." --latest

7. Check over the real address, with a copy of the version before in an empty folder:

       ./OpdApp.exe --live-update "https://github.com/Yash-1-IN/opd-app-releases/releases/latest/download/opd-update.json" log.txt; cat log.txt

   The first run must say `LIVE UPDATE PASSED`, a second run `UP TO DATE`.

At the clinic: Settings > Check for updates. The records are backed up, the file is checked, and the new version is used at the next start. "Go back to the version before" undoes it. With "Look for a new version when the app opens" ticked, the Settings button says when there is one.

**Taking a version back:** `gh release delete v2.2.0 --repo Yash-1-IN/opd-app-releases --cleanup-tag --yes`. "Latest" is then the one before. For some minutes GitHub may still hand out the old description; the app then says that the address could not be reached, and changes nothing. Computers that already have it keep it (the app never goes back by itself), so publish a corrected, higher version.

## The letterhead

The app reads `clinic-letterhead.json` beside `OpdApp.exe` once, at the first start where the right side of the letterhead in Settings is still empty, and fills the empty boxes with it. Anything typed stays. After that the file is not needed. Without it, a new installation starts with empty boxes. An update never touches Settings. The file is private: never upload it.

## The single tools

- `--sign-update EXE KEYFILE URL`: 0 good, 3 not https, 4 wrong key
- `--verify-update FOLDER`: 0 good, 5 not good
- `--rehearse-update FOLDER LOGFILE`: the update from the finished files, with a web server on this computer only. 0 good, 6 not newer, 7 refused
- `--live-update URL LOGFILE`: the same from a real address. 0 good, 6 up to date, 7 refused

The last two replace the program they are run from, so use a copy.
