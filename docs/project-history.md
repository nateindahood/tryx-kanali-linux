# Why this repo exists

This is the story behind tryx-kanali-linux, why I moved on to
[frostframe](https://github.com/nateindahood/frostframe), and why I'm leaving this repo up anyway.

## Where it started

I have a TRYX Panorama cooler with a screen on it, and I run Linux. TRYX's software for it,
KANALI, only runs on Windows. My first idea was the obvious one: get the official app running on
Linux through Wine, the compatibility layer that runs Windows programs on Linux. I started this
project with AI help (mainly Anthropic's Claude), expecting that once KANALI opened, the rest would
follow.

## What it took to get KANALI working

KANALI opened under Wine easily, but almost nothing behind the window worked:

- **It never found the cooler.** KANALI looks for the cooler through Windows device APIs that
  Wine doesn't provide, so this project adds a small shim that points KANALI at the cooler on
  Linux.
- **It couldn't read temperatures.** Its sensor library needs a Windows kernel driver, which
  Wine can't run, so this project swaps in a stand-in that feeds KANALI the readings Linux
  already has.
- **Its online features all failed** (GIPHY downloads, TRYX's material library, update checks)
  because of a Wine networking bug, so this project patches how KANALI starts up.

The details are in [how-it-works.md](how-it-works.md). With all three fixes in place, KANALI
detected the cooler, changed its settings and showed live CPU/GPU readings. It did work.

## Why I wasn't happy with it

It worked, but it never felt finished. I expected some things to break under Wine, but by the
time all was said and done, it was more than I'd bargained for. Every fix was a workaround
layered on top of a Windows app that didn't know it was on Linux:

- Some readouts (such as CPU package power) still don't work, because the stand-in can only pass
  along what Linux exposes without root.
- Firmware updates can't run under Wine at all. They still need Windows, or a Windows VM.
- The startup patch changes one of KANALI's own files, so it has to be reapplied after every
  KANALI update.
- I never got my own GIFs to show up on the cooler through KANALI. That didn't happen until
  frostframe.
- Any KANALI or Wine update could break one of the workarounds, and how well KANALI's window
  behaves depends on your desktop. I only ever tested it on Pop!_OS (GNOME).

None of that is a problem with Linux. It's what happens when you translate an app that was only
ever built for Windows.

## Why I switched to frostframe

Along the way, this project taught me how KANALI actually talks to the cooler: over a USB
connection that Linux can reach directly. That raised the question: why run the whole Windows app
at all?

So I started over with [frostframe](https://github.com/nateindahood/frostframe), a native Linux
app (command line and GTK GUI) built from the ground up to talk to the cooler directly over that
same connection, with no Wine and no translation layer. It has been a much smoother and more
reliable experience than anything I got from KANALI under Wine. I use it every day, and most of
the time I forget it's even running in the background, because it just works and does what I
needed it to do.

frostframe also takes a different approach to firmware. KANALI checks for and offers new
firmware as TRYX releases it, and newer versions of KANALI may expect newer firmware. frostframe
is built and tested against one firmware (v2.0.6) and never asks you to update. Once your cooler
is off the old Android firmware, frostframe shouldn't need you to touch the firmware again. I
only plan to adapt frostframe to a newer firmware if there's a real reason to, such as a security
vulnerability that TRYX fixes in a new release. That isn't a guarantee, though: frostframe can't
stop the firmware from changing. If you update it through TRYX's software, or your cooler ships
with a newer firmware, frostframe may not work with it until it's been adapted.
**If you just want your cooler's screen working on Linux, use frostframe.**

## Why this repo is still here

I'm leaving this up for documentation's sake and for the community: for anyone curious about
running KANALI under Wine, and as a basic foundation that someone could pick up, fork and build
on, whether to get KANALI working properly or for a project of their own. In particular:

- [how-it-works.md](how-it-works.md) documents how KANALI finds and talks to the cooler, which
  is useful even if you never run KANALI.
- The [firmware update guide](firmware-update-windows-vm.md) shows how I used a Windows VM to
  move my cooler off the old Android firmware, a one-time update that both this project and
  frostframe need.
  Flashing firmware is risky, though, and TRYX's official method (a PC running Windows natively)
  is the safest way to do it. Treat the VM guide as a fallback, at your own risk.

Everything here is MIT licensed, so you're free to take it and make it your own.
