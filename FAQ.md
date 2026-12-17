# FAQ

**Do I need an account?** For downloading models, yes: the site now serves them
only to signed-in accounts. A free account is enough; enter it in Settings (or
set `LIBDOCK_EMAIL` and `LIBDOCK_PASSWORD` on the command line). Searching works
without one. The password is kept in memory only and never written to disk.

**Is it free?** Yes: GPL-3.0-or-later.

**Is this the official tool of the catalogue or of KiCad?** No. It is an
independent project with no affiliation or endorsement.

**Does libdock collect data?** No telemetry. It talks to the catalogue site and,
to look for updates, to GitHub (switch the update check off in Settings).

**May I use the downloaded models in my designs?** That is governed by the
provider's terms and each model's license. libdock only automates the download
and import; you are responsible for complying.

**Why does libdock need a browser?** The catalogue site sits behind a Cloudflare
check that rejects ordinary programs with HTTP 403. libdock starts Microsoft
Edge, Chrome or Chromium in the background (its window stays off-screen), lets
it pass the check, and makes every request from inside that page. If the site
ever asks for a check only a person can do, the window appears until you finish
it. Closing libdock closes that browser too.

**Can it search other catalogues?** Not yet. Sources are tied to one site's
interface today.

**Will my existing library be touched?** Only `Libdock_Parts` is written. KiCad
tables are changed by adding or updating that one entry, after a one-time
`.libdock.bak` copy.

**Which KiCad versions work?** Tested with KiCad 10. The file formats used are
those of KiCad 6 and newer.
