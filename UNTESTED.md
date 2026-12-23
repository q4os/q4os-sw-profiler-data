# Untested changes

- 2026-12-10 (a165, 4.31.1-a1, from the a156 tester round): the 8 q4os-desktop-<cn>.qdprrc profiles install
  unattended-upgrades next to q4os-updater (packages_base_trinity; the Plasma Desktop uses Discover and has no
  q4os-updater). q4os-desktop no longer recommends it, so Basic, Pure and Live get no automatic updates, as Debian.
  Built and compared with the published 4.31.0-a1 deb only (just those 8 lines differ). Test: fresh Desktop
  (Trinity) install - unattended-upgrades installed, the update manager keeps automatic updates off until enabled.

- 2026-12-23 (a224, 4.31.2-a1): no konq-plugins on Quark Plasma Desktop (not run on Quark); system-config-printer-common on Plasma
  (seen on Q4OS 6: the Printers page has no error); the Debonaire theme in the Trinity part of Basic.

- 2026-12-23 (a224, TODO 90): Spectacle, Ark and KMag moved from Plasma Basic to Plasma Desktop (bookworm, trixie, forky, noble, resolute; owner 2026-12-20). Checked: both profiles read correctly in a trixie VM, the package update removes nothing. Not checked: applying the profiles, the next live media (smaller Plasma Basic).
