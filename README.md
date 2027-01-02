# CarPlay Full, a test version

> [!CAUTION]
> **0.6.17-auto and 0.6.17-mapback3 have not run in a car yet.** They ran in an emulator only: try them while parked. Installing unofficial software can permanently damage your car's head unit. It comes without any warranty.
> **0.6.17-mapback**, the one before them, runs well in our car with an IHU 3.2. All of them are under **Versions**.

This is [CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay) 0.6.17, a test version by nis057489, with changes of ours
([engine](sources/0.6.17-auto-core.patch), [app](sources/0.6.17-auto-app.patch)).

**Why 0.6.17 again, and not 0.8?** In our car, with one navigation app (Yanosik), the map on the driver display came slowly with 0.8.9-mapback2, and CarPlay's own screen stuttered. Back on 0.6.17-mapback all was well.
We do not know why, and there is no log of it: it may be our car only. So the two things that were missing are added to the version that works for us.

## New in 0.6.17-auto

* **Full view by itself after the car was started,** on an **IHU 3.2**. If CarPlay Full was the app that you had open last, the unit opens it again as it starts, but only as a small bar. Now it goes to full view from there, about three
  seconds after the iPhone has connected, when neither the reversing camera nor a call or a message needs the screen. If the car's own CarPlay page comes up first, it asks at once: in two logs of another car the unit closed the app
  less than a second after that page. Not if you have opened something else meanwhile, and not later than 5 minutes after the start. After three starts in a row that ended within two minutes of that, the next one stays a bar.
  Found and first done by ZsomborRajki in [OnlyCarPlay](https://github.com/ZsomborRajki/OnlyCarPlay), and written anew here.

An iPhone or an adapter that has connected **before** the app was there still gets the small picture, as before: unplug it once and connect it again.

## New in 0.6.17-mapback3

It is in 0.6.17-auto too.

* **The map keeps coming back.** If it has gone while the iPhone stays connected, it is tried again after 10 seconds, then after 30, and then every 90 for as long as the iPhone is connected. 0.6.17-mapback gave up after three times.
  Only if 20 tries in a row get no answer, it waits for the next connection.
* **The map stays after a gap in the radio link.** With a wireless adapter CarPlay's pictures can stop for a moment, and come all at once afterwards. That was taken for a middle screen that is
  too slow, and the map was turned off. So it was in the emulator; there is no log of it from a car yet.
* **The map stays with the processor after a short drive.** If the app was closed before the map had had 100 pictures, the next start gave the map to the car's video chip, which CarPlay's own picture needs, and that for good. Where it has
  happened already, the processor tries it once more by itself.

## From 0.6.17-mapback

* **Full view comes back after a message of the car's, and after the reversing camera with no iPhone there.** Both are [alew3's fixes](https://github.com/nis057489/Sensus-CarPlay-Core/pull/10).
* **Full view each time you open the app,** and the map stays after the reversing camera.

**Not fixed here:** if the iPhone or the adapter itself ends the map, it only comes back with the next connection. A head unit that is really too slow for the map may stutter for a moment every 90 seconds: turn the
map off then.

## Which adapters show the map?

All of it was with 0.6.16-type111 and an **IHU 3.2**. The Carlinkit showed it with 0.6.17-mapback too.

| Connected with | Map on the driver display |
|---|---|
| Carlinkit Mini Ultra 3, firmware 26060818.7115.2 | works, in an XC60 of 2019 |
| Ottocast Mini Cube 3.0 | works, as another owner told us |
| Cable | works, in the same XC60 |
| XUDA 2025 | does not work |

It is not a release of nis057489: please do not report its faults there.

## Try it while parked

1. Open the app, unplug the adapter and connect it again: CarPlay comes in the full size, and the map too.
2. Put it into reverse for ten seconds and back: CarPlay is in full view again, and the map between the gauges is there, or comes back within a minute.
3. Leave CarPlay Full open, lock the car and leave it until the unit has switched off, which can take a while. Then get in, start the car and touch nothing: CarPlay comes in full view by itself.

If CarPlay closes, stays black or the car's own CarPlay page comes up over it, take **0.6.17-mapback3** or **0.6.17-mapback** from **Versions** and tell us.

## If the map goes

1. Put a USB stick (FAT32) with an empty folder `CarPlay-logs` into the car. The app writes its last three runs there.
2. Unplug the iPhone or the adapter, and read what the app says beside **Map on the driver display**.
3. Tell us in the [issues](https://github.com/ppftt/carplay-test/issues) here: IHU version, adapter, what happened just before, and the logs. The lines with `[map]` say why it went, and whether it was tried again.

## Install it

In **Homebrew** on the head unit: **Repositories**, **Add repository**, `ppftt/carplay-test`. Then take **CarPlay Full** from it. Your settings stay.
Restart the head unit afterwards: code of the version before stays in its memory until then.

To go back: **Versions** has 0.6.17-mapback3, 0.6.17-mapback, 0.8.9-mapback2, 0.8.9-mapback, 0.6.16-type111 and the unchanged 0.6.16, or take CarPlay Full from its own repository again. Restart the head unit then too.

## Licence

GNU General Public License 2, as the original: see [licenses](licenses). The source of the test versions is in [sources](sources); 0.6.16 is the unchanged package from
[nis057489/SPAppstore-Repo](https://github.com/nis057489/SPAppstore-Repo), and its source is
[commit 112f550](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/112f550) with [CarPlay Core 3af7ee7](https://github.com/nis057489/Sensus-CarPlay-Core/tree/3af7ee7).
0.8.9 is [commit e85a067](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/e85a067); its engine here is [CarPlay Core 72fda06](https://github.com/nis057489/Sensus-CarPlay-Core/tree/72fda06).
0.6.17 is [commit 37a5609](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/37a5609) with [CarPlay Core 4a2a447](https://github.com/nis057489/Sensus-CarPlay-Core/tree/4a2a447).

Not affiliated with Volvo, Apple, Volkswagen or Carlinkit.
