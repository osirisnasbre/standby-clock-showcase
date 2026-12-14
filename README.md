[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Standby Clock

A multi-monitor idle clock for KDE Plasma. The main display shows a 24-hour flip clock. On the other screens, the gears of a mechanical watch turn in 3D.

**3D credit** · [OlegG90](https://github.com/OlegG90) created [SimWatch](https://github.com/OlegG90/watch-simulator/tree/c89cbb21b00e330d2ac427aac3749b513eb9a464), the mechanical watch simulation. I adapted it for offline use on the secondary displays and integrated it into the desktop clock. The original simulation is [MIT licensed](https://github.com/OlegG90/watch-simulator/blob/c89cbb21b00e330d2ac427aac3749b513eb9a464/LICENSE).

[Explore the original SimWatch demo](https://olegg90.github.io/watch-simulator/)

## When the clock appears

| Desktop state | Behavior |
| --- | --- |
| Five minutes idle | The clock opens automatically. |
| Music or video playing | Automatic activation waits. |
| Playback stops | A fresh five-minute idle period begins. |
| Manual launch | The clock opens on demand. |

The integration checks Plasma power management, MPRIS players and active audio streams. This covers the case where Spotify is playing in the background and the mouse hasn't moved for several minutes.

## On the main screen

Hover over the flip clock to reveal the countdown timer and stopwatch. Both work offline. Plasma still handles screen locking.

**Desktop integration** · C++, Qt, QML, JavaScript, KDE Plasma 6 and Wayland
