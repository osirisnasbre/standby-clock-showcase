[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Standby Clock

Standby Clock turns an idle KDE Plasma desktop into a multi-monitor clock. One screen shows the time in 24-hour flip digits. The others show the gears of a mechanical watch in motion. The user can choose which display carries the digital clock.

**3D credit** · [OlegG90](https://github.com/OlegG90) created [SimWatch](https://github.com/OlegG90/watch-simulator/tree/c89cbb21b00e330d2ac427aac3749b513eb9a464), the mechanical watch simulation. I adapted it for offline use on the secondary displays and integrated it into the desktop clock. The original simulation is [MIT licensed](https://github.com/OlegG90/watch-simulator/blob/c89cbb21b00e330d2ac427aac3749b513eb9a464/LICENSE).

[Explore the original SimWatch demo](https://olegg90.github.io/watch-simulator/)

## How playback affects the clock

A desktop can sit untouched for an entire album while someone is still listening. The idle service checks Plasma's PowerDevil, MPRIS media players and active audio streams before deciding whether to take over the displays.

| Desktop state | Behavior |
| --- | --- |
| Five minutes idle with no playback detected | The clock opens automatically. |
| Music or video playing | Automatic activation waits. |
| Playback stops | A fresh five-minute idle period begins. |
| Manual launch | The clock opens on demand. |

Suppose a playlist ends after twenty minutes without keyboard or pointer input. The service starts counting from the end of playback. That gives the listener time to pick another album before the clock appears.

## Using the main display

Hover over the flip digits to reveal the controls. The countdown accepts minutes and seconds, while the stopwatch measures elapsed time. Both support starting, pausing and resetting. **Escape** or the close button dismisses all displays and ends any running count.

## Offline operation and desktop integration

The C++ host uses Qt and QML for the desktop interface. The adapted simulation runs from a local HTML bundle with its JavaScript and license notices included. The application also loads the Inter Variable font locally. Once installed, the clock works offline and runs independently of the custom Control Center.

While the clock is open, a helper temporarily suspends global shortcuts, overview effects and panel auto-hide, then attempts to restore them on exit. Plasma remains responsible for locking the session. Seeing the clock on screen alone gives no assurance that the desktop is locked.

**Target environment** · KDE Plasma 6 on Wayland
