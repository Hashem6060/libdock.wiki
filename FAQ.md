# FAQ

**Do I need an account?** No. Downloads work anonymously. An account is optional
and used only if you enter one.

**Is it free?** Yes: GPL-3.0-or-later.

**Is this the official tool of the catalogue or of KiCad?** No. It is an
independent project with no affiliation or endorsement.

**Does libdock collect data?** No telemetry. It talks to the catalogue site and
nothing else.

**May I use the downloaded models in my designs?** That is governed by the
provider's terms and each model's license. libdock only automates the download
and import; you are responsible for complying.

**Why `curl`?** libdock uses the system `curl` so it needs no bundled TLS stack
and can share a cookie session with the site's access check.

**Can it search other catalogues?** Not yet. Sources are tied to one site's
interface today.

**Will my existing library be touched?** Only `Libdock_Parts` is written. KiCad
tables are changed by adding or updating that one entry, after a one-time
`.libdock.bak` copy.

**Which KiCad versions work?** Tested with KiCad 10. The file formats used are
those of KiCad 6 and newer.
