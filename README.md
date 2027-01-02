# CarPlay Full, a test version

> [!CAUTION]
> **0.8.9-mapback2 has not run in a car yet.** It ran in an emulator only: try it while parked. Installing unofficial software can permanently damage your car's head unit. It comes without any warranty.
> **0.8.9-mapback**, the same without the two new things below, and **0.6.17-mapback**, which did run in our car with an IHU 3.2, are under **Versions**.

This is [CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay) 0.8.9, a test version by nis057489, with changes of ours
([engine](sources/0.8.9-mapback2-core.patch), [app](sources/0.8.9-mapback2-app.patch)).

## New in 0.8.9-mapback2

For an **IHU 3.2**. Both were found and first done by ZsomborRajki in [OnlyCarPlay](https://github.com/ZsomborRajki/OnlyCarPlay), and are written anew here for the engine of CarPlay Full.

* **Full view by itself after the car was started.** If CarPlay Full was the app that you had open last, the unit opens it again as it starts, but only as a small bar. Now it goes to full view from there, once, as soon as the
  iPhone is connected and neither the reversing camera nor a call or a message needs the screen. Not if you have opened something else meanwhile, and not later than 5 minutes after the start.
* **An iPhone or an adapter that was connected before the app gets the full size without being unplugged.** It is made to connect once more, which takes about 10 seconds, with an adapter up to 15. Before, CarPlay stayed small until you unplugged it.
  This needs the CarPlay program `4971FD1F`. With `0F5D5C05`, the other one of an IHU 3.2, you have to unplug it as before. The log says which one your car has: `this DiPO.exe is ...`.

Both stop by themselves if they go wrong again and again: after three starts in a row that ended within two minutes of going to full view, the next one stays a bar. After connecting once more has gone wrong
twice in a row, it is not done any more: then you have to unplug as before.

## From 0.8.9-mapback

* **The map comes back by itself.** If it has gone while the iPhone stays connected, it is tried again after 10 seconds, then after 30, and then every 90 for as long as the iPhone is connected. Only if 20 tries in a row get no answer, it
  waits for the next connection.
* **The map stays after a gap in the radio link.** With a wireless adapter CarPlay's pictures can stop for a moment, and come all at once afterwards. That was taken for a middle screen that is
  too slow, and the map was turned off. So it was in the emulator; there is no log of it from a car yet.
* **Full view comes back after a message of the car's, and after the reversing camera with no iPhone there.** Without this the app stays in its tile. Both are
  [alew3's fixes](https://github.com/nis057489/Sensus-CarPlay-Core/pull/10), written anew for the engine of 0.8.9.
* **The iPhone is not asked for the map while the camera, a call or a message has the screen,** and one answer that looks wrong does not end the asking for good: it is asked up to three times for
  each connection. In a car where asking really ends CarPlay's picture, that is up to three breaks instead of one.
* **The map stays after the reversing camera.** That is [neexbeast's change](https://github.com/nis057489/Sensus-CarPlay-Core/pull/13), which came into the engine just after 0.8.9.

**Not fixed here:** if the iPhone or the adapter itself ends the map, it only comes back with the next connection. Some owners also lose the map after a warning of the car's, as of an open door or
the parking sensors ([#36](https://github.com/nis057489/Sensus_Fullscreen_Carplay/issues/36)): nothing has been done about that in this version. A head unit that is really too slow for the map may stutter for a moment every 90 seconds: turn the
map off then.

Everything else is 0.8.9's own: full view whenever it is opened (also by alew3), fixes for wireless adapters by [alew3](https://github.com/alew3), and what the map shows can be chosen in the settings.

## Which adapters show the map?

All of it was with 0.6.16-type111 and an **IHU 3.2**. The Carlinkit showed it with 0.6.17-mapback too; nobody has told us of 0.8.9-mapback yet.

| Connected with | Map on the driver display |
|---|---|
| Carlinkit Mini Ultra 3, firmware 26060818.7115.2 | works, in an XC60 of 2019 |
| Ottocast Mini Cube 3.0 | works, as another owner told us |
| Cable | works, in the same XC60 |
| XUDA 2025 | does not work |

It is not a release of nis057489: please do not report its faults there.

## Try it while parked

1. Open the app with the adapter or the iPhone connected already: it says that the iPhone connects once more, and CarPlay comes in the full size within about 15 seconds.
2. Unplug the adapter and connect it again: CarPlay comes back, and the map too. After the home button the app stays in its tile now, also when the adapter comes back: open it for full view.
3. Put it into reverse for ten seconds and back: CarPlay is in full view again, and the map between the gauges is there, or comes back within a minute.
4. In full view, plug something into the other USB port: the car shows a message, and full view comes back by itself after it.
5. Leave CarPlay Full open, lock the car and leave it until the unit has switched off, which can take a while. Then get in, start the car and touch nothing: CarPlay comes in full view by itself.

If CarPlay closes, stays black, the iPhone does not come back or the car's own CarPlay page comes up, take **0.8.9-mapback** or **0.6.17-mapback** from **Versions** and tell us.

## If the map goes

1. Put a USB stick (FAT32) with an empty folder `CarPlay-logs` into the car. The app writes its last three runs there.
2. Unplug the iPhone or the adapter, and read what the app says beside **Map on the driver display**.
3. Tell us in the [issues](https://github.com/ppftt/carplay-test/issues) here: IHU version, adapter, what happened just before, and the logs. The lines with `[map]` say why it went, and whether it was tried again.

## Install it

In **Homebrew** on the head unit: **Repositories**, **Add repository**, `ppftt/carplay-test`. Then take **CarPlay Full** from it. Your settings stay.
Restart the head unit afterwards: code of the version before stays in its memory until then.

To go back: **Versions** has 0.8.9-mapback, 0.6.17-mapback, 0.6.16-type111 and the unchanged 0.6.16, or take CarPlay Full from its own repository again. Restart the head unit then too.

## Licence

GNU General Public License 2, as the original: see [licenses](licenses). The source of the test versions is in [sources](sources); 0.6.16 is the unchanged package from
[nis057489/SPAppstore-Repo](https://github.com/nis057489/SPAppstore-Repo), and its source is
[commit 112f550](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/112f550) with [CarPlay Core 3af7ee7](https://github.com/nis057489/Sensus-CarPlay-Core/tree/3af7ee7).
0.8.9 is [commit e85a067](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/e85a067); its engine here is [CarPlay Core 72fda06](https://github.com/nis057489/Sensus-CarPlay-Core/tree/72fda06).
0.6.17 is [commit 37a5609](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/37a5609) with [CarPlay Core 4a2a447](https://github.com/nis057489/Sensus-CarPlay-Core/tree/4a2a447).

Not affiliated with Volvo, Apple, Volkswagen or Carlinkit.
