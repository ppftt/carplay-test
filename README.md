# CarPlay Full, a test version

> [!CAUTION]
> **0.6.17-mapback has not run in a car yet.** It ran in an emulator only: try it while parked. Installing unofficial software can permanently damage your car's head unit. It comes without any warranty.
> **0.6.16-type111**, which did run in cars with an IHU 3.2, is under **Versions**.

This is [CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay) 0.6.17 by nis057489 with these changes ([engine](sources/mapback-core.patch), [page](sources/mapback-app.patch)):

* **Full view each time.** The app goes to full view whenever it is opened, when an iPhone or an adapter connects while its tile is open, and after a message of the car's or the reversing
  camera has put it on the home screen. After the home button it stays in the tile. These three fixes are by [alew3](https://github.com/alew3): [app #7](https://github.com/nis057489/Sensus_Fullscreen_Carplay/pull/7),
  [core #7](https://github.com/nis057489/Sensus-CarPlay-Core/pull/7) and [core #10](https://github.com/nis057489/Sensus-CarPlay-Core/pull/10), fitted to 0.6.17. alew3 tried them in a car with an IHU 3.2 on an
  older version, together with more fixes for wireless adapters that are **not** in here. With an adapter this mix is not tested at all.
* **The map stays after the reversing camera.** The iPhone is not asked for the map while the camera is on, and CarPlay may be behind for a moment after it without the map being turned off.
* **The map comes back by itself.** If it has gone while the iPhone stays connected, it is tried again after 10 seconds, then after 30 and 90. If the iPhone itself ends the map, it only comes back
  with the next connection.

The change of the version before, `type` 111 for wireless adapters, is part of 0.6.17 now.

## Which adapters show the map?

All of it was with 0.6.16-type111 and an **IHU 3.2**.

| Connected with | Map on the driver display |
|---|---|
| Carlinkit Mini Ultra 3, firmware 26060818.7115.2 | works, in an XC60 of 2019 |
| Ottocast Mini Cube 3.0 | works, as another owner told us |
| Cable | works, in the same XC60 |
| XUDA 2025 | does not work |

It is not a release of nis057489: please do not report its faults there.

## Try it while parked

1. Open the app with the adapter connected already: it goes to full view.
2. Press the home button, unplug the adapter and connect it again: full view comes by itself.
3. Put it into reverse for ten seconds and back: CarPlay is in full view again, and the map between the gauges is there, or comes back within a minute.

If CarPlay closes, stays black or the car's own CarPlay page comes up, take **0.6.16-type111** from **Versions** and tell us.

## If the map goes

1. Put a USB stick (FAT32) with an empty folder `CarPlay-logs` into the car. The app writes its last three runs there.
2. Unplug the iPhone or the adapter, and read what the app says beside **Map on the driver display**.
3. Tell us in the [issues](https://github.com/ppftt/carplay-test/issues) here: IHU version, adapter, what happened just before, and the logs. The lines with `[map]` say why it went, and whether it was tried again.

## Install it

In **Homebrew** on the head unit: **Repositories**, **Add repository**, `ppftt/carplay-test`. Then take **CarPlay Full** from it. Your settings stay.
Restart the head unit afterwards: code of the version before stays in its memory until then.

To go back: **Versions** has 0.6.16-type111 and the unchanged 0.6.16, or take CarPlay Full from its own repository again. Restart the head unit then too.

## Licence

GNU General Public License 2, as the original: see [licenses](licenses). The source of the test versions is in [sources](sources); 0.6.16 is the unchanged package from
[nis057489/SPAppstore-Repo](https://github.com/nis057489/SPAppstore-Repo), and its source is
[commit 112f550](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/112f550) with [CarPlay Core 3af7ee7](https://github.com/nis057489/Sensus-CarPlay-Core/tree/3af7ee7).
0.6.17 is [commit 37a5609](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/37a5609) with [CarPlay Core 4a2a447](https://github.com/nis057489/Sensus-CarPlay-Core/tree/4a2a447).

Not affiliated with Volvo, Apple, Volkswagen or Carlinkit.
