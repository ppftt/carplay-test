# CarPlay Full, a test version

> [!CAUTION]
> **Tried in cars with an IHU 3.2 only.** Installing unofficial software can permanently damage your car's head unit. It comes without any warranty.

This is [CarPlay Full](https://github.com/nis057489/Sensus_Fullscreen_Carplay) 0.6.16 by nis057489 with one change, for one question: does the map on the driver display work
through a wireless CarPlay adapter if the car says which of its two screens is which?

* **The change:** the second screen is described with `type` 111 ([patch](sources/type111.patch)). Head units of VW say that, CarPlay Core 0.6.16 leaves it out.
* **Why:** a Carlinkit Mini Ultra 3 with firmware 26060818.7115.2 shows the map in a VW. In a Volvo with an IHU 3.2, CarPlay hardly loaded with it while the map was on.

## Does it work?

Yes, with two of the three adapters tried. All of it was with an **IHU 3.2**; nobody has tried this version with an IHU 3.0 or 3.1.

| Connected with | Map on the driver display |
|---|---|
| Carlinkit Mini Ultra 3, firmware 26060818.7115.2 | works, in an XC60 of 2019 |
| Ottocast Mini Cube 3.0 | works, as another owner told us |
| Cable | works, in the same XC60 |
| XUDA 2025 | does not work |

Not known: whether 0.6.16 without the change would have worked with the Mini Ultra 3 as well: there is no comparison of the two on record.

It is not a release of nis057489: please do not report its faults there.

## Install it

In **Homebrew** on the head unit: **Repositories**, **Add repository**, `ppftt/carplay-test`. Then take **CarPlay Full** from it. Your settings stay.
Restart the head unit afterwards: code of the version before stays in its memory until then.

To go back: **Versions** has the unchanged 0.6.16, or take CarPlay Full from its own repository again. Restart the head unit then too.

## Licence

GNU General Public License 2, as the original: see [licenses](licenses). The source of the test version is in [sources](sources); 0.6.16 is the unchanged package from
[nis057489/SPAppstore-Repo](https://github.com/nis057489/SPAppstore-Repo), and its source is
[commit 112f550](https://github.com/nis057489/Sensus_Fullscreen_Carplay/tree/112f550) with [CarPlay Core 3af7ee7](https://github.com/nis057489/Sensus-CarPlay-Core/tree/3af7ee7).

Not affiliated with Volvo, Apple, Volkswagen or Carlinkit.
