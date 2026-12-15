# Pixelstorm Mods

One small app that installs the aircraft mods the **Pixelstorm** DCS server flies, and
switches them on and off again without you ever touching your DCS install by hand.

Built by **Pixel Pilot Club**. Unofficial, and not affiliated with Eagle Dynamics.

---

## Why it exists

You want to see the other aircraft on the server on a Sunday night, without learning OVGME or
working out which mod goes where. Tick what you want and press Apply.

When you are finished with Pixelstorm, press **Disable All** and DCS is exactly as it was. The
mods stay on your disk, so switching them back on next week is instant and costs no download.

---

## Install

1. Download **[PixelstormMods.exe](../../releases/latest/download/PixelstormMods.exe)**.
2. **Close DCS.**
3. Run it. It finds your DCS folders on its own.
4. Tick the mods you want and press **Apply**.
5. Start DCS.

From version 0.4.1 the app keeps itself up to date. When you open it, it checks for a newer
version, downloads it, checks it is exactly the file on the release, and restarts as the new one.
Copies older than 0.4.1 can't do that, so download this one by hand once.

To take one mod out again, untick it and press Apply. To take them all out, press
**Disable All**. To get rid of a mod completely, right-click its row and delete it.

---

## Finished with Pixelstorm?

Press **Disable All**. Every Pixelstorm mod goes off, and every file one of them changed is put
back, so DCS is exactly as it was before this app touched it.

Forgetting is fine. Flying your own missions with the mods on is no problem at all, and it
only matters on a server that checks your files (see below).

---

## What is in the pack

| aircraft | made by |
| --- | --- |
| Su-30 FlankerEx (CWS) | Codename Flanker |
| Su-35S (EFM) | Codename Flanker |
| F-22A Raptor (MK II EFM) | GrinnelliDesigns, EFM by BHOOP Studios |
| F-15EX Eagle II and F-15IA (needs the F-15E module for its model, see below) | Spino and team |
| Su-34 Red Flag Fighters | awentyy, alexey1111 |
| Rafale B, C, M and BM | FR-3D Studio, 2.01 patch by Kenan Palangich |
| Rafale engine sounds (optional) | FR-3D Studio |
| A400M Atlas (tanker) | FR-3D Studio |
| A330 MRTT Phenix (tanker) | FR-3D Studio |
| Su-22M4 | VinntoreZ |
| F-16I Sufa and eight F-16D two-seaters | DCMii |
| Super Hornet and Growler, downloaded from CJS (see below) | Chiller Juice Studios |
| UH-60L Black Hawk, downloaded from Kinkku (see below) | Kinkku |
| GBU-39 SDB bomb, downloaded from Haack (see below; optional, Modern F-15E users skip it) | Haack |
| Modern Missiles: AIM-120D and AIM-9X-2+ (adapted for DCS 2.9.32, see below) | Nightstorm |

The packed aircraft come to 11,641 files, 34.26 GB once installed, 21.49 GB to download. You do
not have to take all of them; tick only the ones you want.

**These aircraft are their authors' work, not ours.** They are packed here as their authors
shipped them, with five exceptions described below: the Su-34 and the Rafale both carry our
changes, the Su-22M4 has one folder taken out, the F-16I Sufa leaves out some of DCMii's
files and renames a few others, and Nightstorm's Modern Missiles are adapted for the current DCS. The Super Hornet, the UH-60L and the SDB are not packed
here at all; they come from their makers. This app installs them and gets out of the way. If you
fly one and enjoy it, go and tell the person who made it. **Any author who would rather their mod was not distributed here
only has to say so and it comes out of the pack.**

The Su-35S needs Su-30 FlankerEx alongside it too, for part of its avionics. Tick the Su-35S and
the Su-30 comes with it automatically.

### The Su-34

Su-34 Red Flag Fighters needs Su-30 FlankerEx alongside it for its textures and part of its
avionics. Tick the Su-34 and the Su-30 comes with it automatically, in the right order. It flies
on the Su-33's flight model, so flying it needs the Su-33 from Flaming Cliffs 3.

It's venesu30's Multirole version: one Su-34 that does air-to-air and ground attack together,
with new MFD pages and mirrors, in place of the old Su-34 (AG) and Su-34 (AA). Thanks to
venesu30, and to Dev and Zethus, who made the multirole version possible.

venesu30's release names the aircraft after the Su-30MKM, which Su-30 FlankerEx already flies,
so with both installed one would take over the other. The pack's copy renames it inside DCS, so
the Su-34 and the Su-30MKM both work, and it doesn't need the Su-30 that comes with venesu30's
download. If you installed that Su-30 yourself, remove it: the pack's Su-30 FlankerEx is the
one to use.

### The Rafale

FR-3D Studio's Rafale installs itself over the stock F/A-18C, and its French weapons change the
AMRAAMs, Mavericks and Sidewinders of every aircraft in DCS. The Rafale here is the same aircraft,
repackaged so that it sits beside the stock Hornet and leaves DCS's own aircraft and weapons
alone:

- Everyone who ticks it sees Rafales on the server. Flying one needs the **F/A-18C module**,
  because the Rafale flies on the Hornet's systems.
- It carries DCS's standard weapons under their standard names, so a stock Hornet's weapons stay
  exactly as they are.
- Its engine sound is a tick box of its own, off unless you want it. It works by replacing DCS's
  shared jet sounds, so while it is on, other jets that use them (mostly AI) sound like a Rafale
  too.
- A few fixes for this setup: the joystick bindings, some cockpit textures, and where the ATFLIR
  pod hangs.
- It's version 2.01: Kenan Palangich's patch over FR-3D's Rafale, released with FR-3D's
  permission. It reworks the cockpit displays, adds the GEN SAFETY switch and a rear-seat HUD in
  the B and BM, and brings colour maps for five theatres. His DTC page is in too: a DTC button on
  the side displays opens the data transfer page, where you load a cartridge.
- The flight manual (English and French), Kenan's README and his list of changes come with it:
  look in your Saved Games DCS folder under `Mods\aircraft\Rafale FR-3D Player\Doc`.
- The 2.01 patch also adds mixed MICA and Meteor racks. They stay off here, like the rest of the
  French weapons, so the Rafale's loadouts are the same as before.

### The F-15EX

The F-15EX Eagle II mod is packed here with its authors' permission, as version 3.5.3 (its own
files still call it 3.5.1, so that's what DCS shows). It has
three jets, the F-15EX, the F-15EX with conformal fuel tanks and the F-15IA, each with its own
flight model, cockpit and weapons.

**It comes without an outside model.** Once the app has installed it, run the F-15EX Model
Builder once. You'll find it in your Saved Games DCS folder under
`Mods\aircraft\F-15EX V3\Tools\F-15EX Model Builder`. It builds the jets' outside models from
DCS's F-15E, so it needs the F-15E module, and it writes them into the mod's own folder. An
update to the F-15EX replaces that folder, so run the builder again after one. The authors'
manual is in `Mods\aircraft\F-15EX V3\Manual`. The builder and the manual are the only things
the pack moves: they sit inside the mod's folder, where DCS ignores them.

It also has one script in `Saved Games\DCS\Scripts\Hooks`, F15EX_HMD_hook.lua, which passes
mission data to the jet. The app puts it there with the aircraft and takes it out again with
it.

Already installed an F-15EX yourself? Remove any older one, such as "F-15EX V2.33", from
`Saved Games\DCS\Mods\aircraft` first. If you have an "F-15EX V3" folder, the app finds it and
offers to take charge of it.

### The Su-22M4

VinntoreZ's Su-22M4 is packed here with VinntoreZ's permission, with one folder taken out. The mod
carries 45 silent sound files in `Sounds\Speech`, and DCS loads a mod's sounds for every aircraft,
so they would mute DCS's English cockpit warnings ("Pull up", "Missile", "Bingo", "Gear down") in
other jets too. Without them the Su-22M4 uses the Su-27's warnings.

It flies on the Su-27's flight model, so flying it needs the Su-27, from Flaming Cliffs 3 or the
standalone module.

Installed it yourself from VinntoreZ's download? Your copy still has that `Sounds\Speech` folder.
Delete it, or remove your copy and let the app install the Su-22M4 for you.

### The F-16I Sufa

DCMii's F-16I Sufa is packed here with DCMii's permission. Eight F-16D two-seaters come with it:
the Block 50 and 52, each with and without the spine, the USAF Block 40 and 42, and the Barak 30
and 40. Flying any of them needs the F-16C module.

The Sufa is built on ED's F-16C, so unlike the other aircraft here it goes into your DCS
installation. It replaces two of ED's files there, the F-16C's two `entry.lua` files, which is
how the new aircraft get added. It also adds three of DCMii's DLLs with the three scripts that
start them (see below), and two weapon pictures for the Mission Editor. If DCS is in
`C:\Program Files`, Windows asks for permission when you press Apply. Disable All puts ED's two
files back and takes the rest out. While it is on, a server that checks your files can refuse you
(see below).

The pack's copy is DCMii's 5.0.1. All nine jets load DCS's own DTC cartridges, and they can
carry DCS's own AN/AAQ-33 Sniper pod as well as the Litening. Version 5 adds DCMii's own JSOW B
and C, SPICE-2000, Python-5, AIM-7M, AIM-120C-8 and AIM-120D-3. They are separate weapons, so the
ones other aircraft carry stay as they are. The Block 40 and 42 have no conformal fuel tanks,
like the real ones, and on the other jets the conformal tanks now add their fuel to the internal
tanks.

**Version 5 checks in with DCMii.** Its three DLLs sit in the F-16C's `bin` folder, and three
scripts in DCS's own `Scripts\Hooks` folder start them every time DCS starts:

- `DCMII_Entry.dll` asks DCMii's server, verify.dcmii.de, whether this release is cleared, and
  keeps the signed answer on your PC. The Sufa's displays only come on once that check has
  passed.
- `DCMII_Weapons.dll` and `DCMII_CFT_Fuel.dll` add the new weapons and the conformal tanks' fuel
  to the F-16C's own code while DCS runs. Like the check, they load whatever you fly.

It has these differences from DCMii's own download:

- DCMii's rework of the standard F-16C is left out, its cockpit, exterior model, preset loadouts
  and special options included, so a stock F-16C's files stay as ED made them.
- PoBIt's F16V code, which comes inside DCMii's download, is left out, and so are the weapons
  that need it: the GBU-39, GBU-53, AGM-88E and GBU-62 are not offered.
- The crew sync for two pilots in one jet is left out, because it replaces one of DCS's own
  multiplayer scripts. So are the rear-seat HUD repeater, which is a DLL, and the crew-figure
  script DCMii puts in `Scripts\Hooks`. The pack's copy is for one pilot per jet.
- DCMii's optional WarHUD and AN/ALR-93 packages are left out, and so are its separate liveries
  download and the PW-229 engine sounds. The sounds replace the F-16's own sound set, so a stock
  F-16C would sound like them too.
- Nine cockpit textures are renamed and two fuel tank textures are left out. They had the same
  names as DCS's own, so they could repaint the stock F-16C's cockpit and fuel tanks.

Already have DCMii's own download installed? You can keep flying that on Pixelstorm, so you do
not need this one as well.

Running PoBIt's F16V add-on? Use DCMii's own installer for the Sufa, not this one. PoBIt changes
the same F-16C file the pack's copy replaces, so the app will not switch the Sufa on over it.

### The Super Hornet

The CJS Super Hornet is not in the pack. Chiller Juice Studios hand it out themselves and ask
that nobody else does, so none of it ever comes from us.

The app still lists it, as **Super Hornet and Growler (CJS)**: the F/A-18E, the F/A-18F and the
EA-18G. Tick it and press Apply, and a window lists the files to download. At the moment that is
CJS's 2.4.6 release (about 1 GB) and the 12 KB hotfix that goes over it, which CJS post on their
Discord. Each has a button that opens the page to get it from. Download them as you would
anything else. The app watches your
Downloads folder, checks each file is the exact one on its list, and then installs the Super
Hornet by itself. From then on it switches on and off, and goes with Disable All, like every
other mod here. Your downloads stay where they are, untouched.

When CJS put out a newer build, the app takes only the build on its list until the list
catches up.

Already installed it yourself? The app finds your copy. Right-click the row to let it manage it.

Flying one needs the F/A-18C module.

### The UH-60L

Kinkku's UH-60L Black Hawk is not in the pack either. Kinkku shares it through a Patreon post
(https://www.patreon.com/posts/uh60l-mod-2-0-138859868), and Kinkku's own installer downloads it
from a GitHub release. This app does the same. Tick **UH-60L Black Hawk** and press Apply, and it
downloads that same 1.4 GB file from Kinkku's release, checks it is the exact one on its list,
and switches it on like any other mod here. Nothing of it comes from us.

That gives you the UH-60L and the armed UH-60L DAP, version 2.1.5. It has its own flight model,
so it needs no module to fly. Its AI door gunners need a small script, bhHook.lua, in
`Saved Games\DCS\Scripts\Hooks`. The app puts it there with the aircraft and takes it out again
with it, Disable All included, and never writes over one it did not put there.

Already installed it with Kinkku's installer? The app finds your copy. Right-click the row to let
it manage it.

If you fly it and enjoy it, Kinkku's Patreon post is the place to say so.

### The GBU-39 SDB

**If you run Modern F-15E, leave this one unticked.** Modern F-15E already loads the SDBs, and
with this installed as well they load twice and show up on the racks as giant bombs.

For everyone else it's optional. Pixelstorm doesn't require it, but it does have SDBs: Modern
F-15E pilots can drop them there, and this lets everyone else see them. It is Haack's GBU-39
Small Diameter Bomb and its BRU-61 rack, which Haack hands out on the Modern F-15E 2.4.4 release
(https://github.com/65thhaack/Modern-F15E-Mod/releases/tag/v2.4.4) for servers and for players
without Modern F-15E. Tick **GBU-39 SDB (Haack)** and press Apply, and the app downloads that
6 MB file from Haack's release, checks it is the exact one on its list, and puts it in
`Saved Games\DCS\Mods\tech`. Nothing of it comes from us. Dropping SDBs needs Modern F-15E.

Haack keeps only his newest release online, so for a short while after a new one comes out the
download can fail, until the list here catches up.

Installed it already and then picked up Modern F-15E? Untick it here and press Apply.

### Modern Missiles

Nightstorm's Modern Missiles (freeware, from ED User Files) swap two of ED's missiles for newer
ones: the AIM-120B becomes an AIM-120D, and the AIM-9X becomes an AIM-9X-2+. The AIM-9L also
flies as an AIM-9X, the AIM-9M and AIM-120C are improved, and your displays keep the old names.
ED's NASAMS launchers fire the new AMRAAMs too, in any mission you fly alone or host.

They are for Pixelstorm. Like the Sufa, they go into your DCS installation: they replace seven of
ED's files and add one, so they change these missiles on every server you join. **Before
Training, or any server that flies stock weapons or checks your files, untick **Modern Missiles (Nightstorm)**
and press Apply.** The server needs nothing from you: your own PC flies the missiles you fire.

The pack's copy is not Nightstorm's release as it was made. Those files were built for DCS
2.9.12, and laid down whole over today's DCS they remove ED's MIM-72G Chaparral missile and
undo ED's 2026 Sidewinder changes. So the pack has merged two of the options onto ED's current
files instead, with these differences:

- Only two of the six options, the AIM-9X-2 and AIM-120D ones. The IRIS-T and Python-5 options
  are left out.
- The AIM-9s fly with ED's 0.4 s guidance delay.
- The AMRAAMs keep ED's own paint.
- Two textures are ours: a stand-in for one ED removed in June 2026, and a normal map for the
  AIM-120D, which the original never had.

Report problems to us, not to Nightstorm. If you installed Nightstorm's own download yourself,
remove it first: the app will not lay its copy over it. It needs Pixelstorm Mods 0.2.1 or later.
When a DCS update changes any of these missiles, the app will not switch them on again until the
pack has caught up, so untick the row and press Apply until then. The pack caught up with DCS
2.9.32 on 29 November. If the app refused them before that, switch them back on with app 0.4.2
or later, which a 0.4.1 copy updates itself to when you open it. An older copy can put the old
build back in.


---

## What it does to your DCS

Most mods are aircraft, and they go in `Saved Games\DCS\Mods` as folders of their own.
Switching one off moves its folder to a parked area inside your DCS write directory, where
DCS does not look. That is why switching back on is instant.

The UH-60L adds one file outside its folder: bhHook.lua in `Saved Games\DCS\Scripts\Hooks`, for
its door gunners. It moves in and out with the aircraft the same way.

When the pack carries a newer build of a mod you already have, its row turns amber, and Apply
swaps the old build for the new one. A mod that did not change is never downloaded again.

Some mods change files inside your DCS installation, the program folder itself, and the F-16I
Sufa and Modern Missiles are two of them. Pixelstorm runs
with file checks off, so that is fine there. Before such a mod replaces a file, the app keeps a
copy of yours, and Disable All puts each one back.

A DCS update can land while one of those mods is on and put its own version back over part of
the mod. The app notices: the mod's row turns amber, and Apply puts the mod's files back. When
you later switch it off, any file DCS updated in the meantime stays as DCS has it now. It is
never swapped for an older copy.

Windows protects `C:\Program Files`. If DCS lives there and a mod needs to change it, Windows
asks for permission once and the app carries on by itself. Mods that live in Saved Games never
need that.

The app changes nothing while DCS is running, so close DCS first.

If you already installed one of these mods yourself, the app finds it, says so, and offers to
take charge of it. It will not write over it, and it will not delete it.

### If you use OVGME or JSGME

You can keep using them. Just do not point both tools at the same aircraft.

OVGME installs a package by copying it into your DCS folder and keeping its own record of
what is enabled. This app switches a mod off by moving the folder somewhere safe. If both
are managing the same aircraft, OVGME still believes it is installed while the files have
moved, and the next time you disable it there it will try to restore backups over a folder
that is no longer where it left it.

So pick one owner per aircraft:

- **For the aircraft in this pack**, disable them in OVGME and let this app have them.
  It will ask you to confirm you have done that before it takes one over.
- **For everything else** you install, carry on with OVGME exactly as before. This app only
  ever touches the folders and files its own mods use, and ignores the rest of your DCS.

The same goes for files inside your DCS installation. If one of your OVGME mods changes a
file that a Pixelstorm mod also changes, keep only one of them switched on.

There is no way for this app to detect OVGME, which is why it asks rather than guesses:
OVGME leaves no marker in the DCS folder and nothing in the registry.

### Will this stop me joining other servers?

Servers that require pure scripts or pure models refuse a DCS whose own files have been
changed. An aircraft that only adds a folder in Saved Games does not count as a change, so on
its own it will not get you refused.

A mod that changes files inside your DCS installation does count. Press Disable All before you
fly on one of those servers, and DCS is exactly as it was.

---

## The Pixelstorm sky

If you use ATMOS-X, a **Pixelstorm sky** button appears once the server's sky profile has been
published. It saves the profile and tells you how to load it in ATMOS-X, so your sky is drawn
the way the server's is. The weather itself comes from the mission, with or without ATMOS-X.

---

## Files and space

Downloads are split into parts and checked against a SHA-256 before anything is unpacked, so
an interrupted or corrupted download cannot leave you with a half-installed aircraft. If your
connection drops, run it again and it picks up where it stopped.

Copies of any DCS files a mod replaces are kept in `Saved Games\DCS\_PixelstormMods\backup`
until that mod is switched off again.

**Do not download the mod archives by hand from the Releases page.** They are split files and
the parts mean nothing on their own. Let the app fetch them.

---

## Problems

The app writes a log. Right-click a mod and choose **Check the files**, or open an issue here
and say what the app told you.
