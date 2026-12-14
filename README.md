[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Standby Clock

Standby Clock gives each monitor a role when my KDE Plasma desktop goes idle. The screen I look at most becomes a large 24-hour flip clock. The other displays show the movement of a mechanical watch in 3D. If I want to time a break, I can start a countdown from the clock and leave the desktop underneath undisturbed.

**3D credit** · [OlegG90](https://github.com/OlegG90) created [SimWatch](https://github.com/OlegG90/watch-simulator/tree/c89cbb21b00e330d2ac427aac3749b513eb9a464), the mechanical watch simulation. I adapted it for offline use on the secondary displays and integrated it into the desktop clock. The original simulation is [MIT licensed](https://github.com/OlegG90/watch-simulator/blob/c89cbb21b00e330d2ac427aac3749b513eb9a464/LICENSE).

[Explore the original SimWatch demo](https://olegg90.github.io/watch-simulator/)

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>KDE Plasma 6</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Flip clock</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Offline SimWatch adaptation</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Implementation](#implementation)
1. [Display previews](#display-previews)
1. [From a listening session to an idle desktop](#from-a-listening-session-to-an-idle-desktop)
1. [Reading the time from across the room](#reading-the-time-from-across-the-room)
1. [Using the clock as a timer](#using-the-clock-as-a-timer)
1. [Coordinating the displays](#coordinating-the-displays)
1. [What the integration checks](#what-the-integration-checks)

</details>

## Implementation

| Technology | Role |
| --- | --- |
| C++17 and Qt 6 | The host uses KDE IdleTime to detect inactivity, D-Bus to check media sessions and LayerShellQt to place each display surface. |
| QML and Qt Quick | The clock face draws the digits and timer controls. Qt WebEngine displays the mechanical watch on secondary screens. |
| JavaScript and Node.js | An offline packaging script combines the Vite output with the SimWatch and Three.js license notices. |
| CMake and CTest | CMake builds the host and registers the media detection test with CTest. |

## Display previews

<table>
<tr><th width="75%">Primary display</th><th width="25%">Secondary display</th></tr>
<tr><td align="center"><img src="assets/previews/flip-clock.png" alt="Flip clock with a Portuguese date and timer controls"></td><td align="center"><img src="assets/previews/relogio-mecanico.png" alt="Adapted SimWatch gear train in portrait orientation"></td></tr>
</table>

The flip clock screenshot shows an earlier 12-hour layout. The current clock uses 24-hour time. The portrait display shows the offline adaptation of OlegG90’s SimWatch.

## From a listening session to an idle desktop

The most interesting decision in this project happens before the first digit appears. A computer can sit untouched for an entire album while the person at the desk is still using it. If the clock pays attention only to the last keyboard or pointer event, it can cover the player in the middle of a track. It can also appear immediately after a playlist ends, just as the listener is deciding what to play next.

The idle service waits five minutes before it considers opening the clock. It then checks whether media activity should delay that decision. The service consults Plasma's PowerDevil, desktop media players exposed through MPRIS and audio streams visible to the sound system. These sources cover different parts of the problem. A player can report its own playback state, while an audio stream can provide evidence of activity when the application has no useful desktop controls.

| Desktop state | What happens |
| --- | --- |
| Five minutes idle with no playback detected | The clock can open automatically. |
| Playback still active | The service waits and checks again. |
| Playback has ended | A fresh five-minute interval begins. |
| The user launches the clock manually | The clock opens on demand. |

For example, suppose I stop typing at 14:00 while music continues until 14:20. The first idle interval expires at 14:05. The service detects playback and defers the launch. When it observes that playback has ended, it starts a new interval. The earliest automatic launch is around 14:25. If I return to the keyboard during the wait, the service cancels the pending retry.

That distinction also matters for a paused track. A media application can remain open and retain its audio connection long after playback stops. An active audio effects processor can stay connected throughout the session. Treating every connection as a listener would leave the clock waiting indefinitely.

### Three signs that someone is still listening

The first signal comes from the desktop itself. An application can ask PowerDevil to keep the display awake. That request conveys a useful bit of intent. A quiet scene in a movie, for instance, might produce very little sound, but the reason for keeping the screen visible still holds. The service checks for a display-related inhibition before allowing automatic standby.

The second signal comes from players on the session bus. MPRIS gives the clock a common question to ask across different applications. Is the player currently playing? A paused player can preserve the entire experience of an active one, including the cover, artist, queue and playback position. Reading its playback state lets the clock leave those details alone. With several players open, a paused player in the foreground tells us very little about the music coming from another window.

The third signal comes from the audio server. A sink input is a stream that an application sends toward an audio output. The clock looks for evidence that a stream carries media. It recognizes explicit roles such as music, video and movie. It can also recognize familiar applications, including media players and browsers, when role information is incomplete. A suspended or “corked” stream falls out of consideration. This matters on a desktop where a browser tab can keep a sound connection around for hours.

Each source has limits. A browser can play a short sound unrelated to music. An unfamiliar player can supply too little information to identify its stream. A desktop service can be slow to answer. The host limits how long it waits for individual enquiries, with a half-second budget for media queries and a longer budget for the audio command. These limits apply to individual calls, so the overall decision time depends on how many services the host needs to consult.

### Why the retry interval is short

During a long movie the idle service checks again at ten-second intervals. This gives the clock a reasonably close estimate of when the viewing session ends. Suppose the movie ends one second after a check. The next check notices that the player has stopped roughly nine seconds later. The five-minute grace period starts there. This timing explains why the clock can appear a few seconds later than a listener might predict from the timestamp of the last track.

## Reading the time from across the room

The digital face uses three groups of flip tiles for hours, minutes and seconds. The groups share the same proportions, so the clock stays visually steady as the values change. A long date in Brazilian Portuguese sits above the digits. The application loads Inter Variable locally, keeping the face consistent without changing the desktop's default font.

Each tile retains the value that was visible before a change. When the next value arrives, the animation can use the old and new digits on different halves of the tile. At the end of the movement, the new value becomes the settled one. This makes the transition at a minute boundary particularly easy to see. The seconds turn over, the minutes advance, and an unchanged hour stays still.

The face also has to share the screen with its own controls. Tile size depends on both the available width and height. On a short display the group shifts upward to make room for controls below it. The clock reads the current time and aligns its next refresh with the next second boundary, so opening it midway through a second does not establish a permanent offset.

### Anatomy of a flip

Consider the last second before noon. The face reads 11, 59 and 59. Each group owns a square containing a complete pair of digits. The horizontal seam divides that square into two windows onto the same drawing. The lower window moves the drawing up by half a tile and clips it to the remaining space. That keeps the curved stroke of a nine continuous across the seam even when the face scales to a different resolution.

At noon the three groups receive their next values together. For the seconds tile, the upper stationary surface already carries the top of 00. The lower stationary surface still shows the bottom of 59. A hinged flap hides the new upper surface under the old one. As the flap turns toward the viewer, more of the new value appears behind it.

Halfway through, the flap faces the viewer edge-on. At that instant the visible surface changes from the upper half of the old number to the lower half of the new one. The pivot moves from the bottom of the upper rectangle to the top of the lower rectangle. Both pivots occupy the same line on screen. The second half of the movement carries the bottom of 00 down over the last visible portion of 59.

The transition takes about 530 milliseconds. A curve controls the acceleration and lets the flap settle after a slight overshoot. Shading follows the angle of rotation. The front of the flap darkens more strongly than its reverse, and the lower stationary surface picks up a smaller shadow as the flap moves past it. At rest those moving shadows disappear. A subtle gradient and the dark central seam remain visible until the next change.

### Fitting a face to the output

The layout reserves a horizontal margin of nine percent of the output width on each side, capped at 110 pixels per side. Three square tiles and two gaps of seven percent of a tile give a combined width of 3.14 tile widths. Dividing the remaining width by that figure gives the first size limit. A second limit keeps a tile within 65 percent of the display height.

On a hypothetical 1920 by 1080 output, the margins leave 1700 pixels. The width calculation allows approximately 541 pixels per tile. The height calculation allows 702, so width determines the result. On an especially wide and shallow output, height can take over. The calculation preserves the square shape of the flaps in both cases.

The digits use tabular figures so a pair of ones occupies the same advance width as a pair of eights. The face also measures the rendered text and compresses it horizontally if it crosses 94 percent of the tile width. This leaves clearance at the rounded edges. The date has its own width constraint and can shorten with an ellipsis. Giving the date a separate rule keeps an unusually long month name from shrinking the entire clock.

## Using the clock as a timer

| Stopwatch ready to start | Five-minute countdown |
| --- | --- |
| ![Stopwatch at zero with start and reset controls](assets/previews/stopwatch.png) | ![Timer set to five minutes with time adjustment controls](assets/previews/countdown.png) |

Moving the pointer over the digital clock reveals the controls. They recede after a short period of inactivity so the screen can return to a quiet display. The countdown accepts minutes and seconds. The stopwatch measures elapsed time. Both offer start, pause and reset actions.

The two modes share a display but handle time differently. A countdown stores a deadline. Pausing it captures the remaining interval, and resuming it establishes a new deadline from that remainder. The stopwatch stores its starting point and preserves the elapsed interval when paused. Both modes calculate a fresh value from timestamps whenever the interface refreshes. A delayed animation frame therefore does not count as a lost second.

There is a small but useful difference in rounding. The countdown rounds a remaining fraction of a second up. A stopwatch rounds the same fraction down because the second has yet to finish. When the countdown reaches zero, the clock requests the elapsed-alarm sound through PipeWire. The sound depends on the corresponding desktop sound theme being available.

**Escape** and the close button dismiss the clock on every display. Closing also ends any running count. For a reminder that needs to survive closing the interface, I would use a separate alarm application.

### A five-minute break

The countdown starts with a five-minute preset. Imagine pausing it 72.4 seconds into a break. The remaining interval is 227.6 seconds, which the clock presents as 03:48. Leaving it paused for a minute keeps that remainder intact. On resume, the clock adds the stored interval to the new current time. The stopwatch would show 01:12 for the same 72.4 seconds of elapsed activity.

The interface uses two update schedules. Ordinary time needs a refresh at the next whole second. While a timer or stopwatch runs on the visible clock, a shorter interval of about 80 milliseconds lets the interface notice a boundary promptly. These refreshes sample the time. Counting them directly would accumulate errors whenever a busy desktop delivered a refresh late. The timestamp approach also has a limitation worth knowing. A manual change to the system clock can affect a running interval because the underlying timestamps follow system time.

The controls fade over approximately 170 milliseconds and retreat after three seconds of inactivity. I can start the countdown, move away from the pointer and keep the digits visible without a permanent strip of buttons competing with them. For a short break at the desk, that interaction lets the same surface handle setup and the view from across the room.

## Coordinating the displays

A C++ host enumerates the screens exposed by Qt. It starts with the primary screen and accepts an explicit output name for the digital face. This is useful when Plasma's primary display sits off to one side of the desk. On a single monitor the digital clock takes the only available position. With additional displays, each remaining screen receives the adapted watch view.

The host creates a window sized to each output and uses the Wayland layer shell to position the windows above the desktop. QML controls the face and its interactions. The watch runs through Qt WebEngine from a local HTML bundle that includes its JavaScript and the SimWatch and Three.js license notices. The external demo linked above is a reference for the original work. The installed clock can run without contacting that site.

If a screen disconnects, the host exits the current presentation. That avoids leaving a collection of windows configured for an output arrangement that no longer exists. A subsequent launch selects the displays from the current arrangement.

### A mixed display setup

Imagine a desk with a large landscape panel in front, a vertical monitor to the left and a laptop display underneath. Plasma can place its primary panel on the laptop while the largest clock belongs on the landscape screen. Selecting the landscape output by name assigns the digital face there. The other screens receive their own watch surfaces, each sized for its output. The physical position of the panel and the preferred position of the clock can therefore be chosen independently.

If I take the laptop away from the desk, the external output names disappear. The host can fall back to the current primary display on the next launch. The same selection rule then yields a single digital clock. On reconnecting the desk, the next launch can find the preferred name again. This is why disconnecting an output ends a presentation even if the disconnected screen held only a secondary watch.

The idle service also guards against duplicate instances. Two independent idle monitors could observe the same five minutes of inactivity and both try to take over the screens. A lock file lets one instance own that responsibility. Separately, the host checks the screen saver state and listens for later changes. If the session enters the screen saver while the overlay is visible, the overlay gives way. That boundary keeps the watch view, the timer and the desktop's own session controls from competing for the same display.

## What the integration checks

The media tests feed sample stream records into the playback detector. They cover an active Spotify stream, a stream tagged as video, a paused Spotify connection and an audio effects process. The important distinction is that the first two should delay standby while the last two alone should let the idle decision continue. These tests exercise the detector independently of a particular playlist or running application.

The desktop integration has a separate responsibility. While the clock is open, a helper temporarily suspends global shortcuts, overview effects and panel auto-hide, then attempts to restore their previous behavior on exit. The idle service also listens for changes to the desktop screen saver.

### Checking a complete session

For a manual check I would start with ordinary desktop behavior. Open the overview, use a familiar global shortcut and observe how the panel hides. Then launch the clock on demand and move the pointer over the digital face. The controls should appear on that display, and every secondary screen should keep its watch view. Start a countdown, let the controls recede and close the presentation with Escape.

Back at the desktop, repeat the original shortcut and panel checks. A presentation can look perfect on every display and still leave a desktop difficult to use if the previous settings fail to return. Repeating the sequence with a display disconnected during presentation exercises another exit path. The next launch should use the new set of screens and the desktop should remain usable between launches.

Finally, automatic startup needs a separate check with media playing. A successful manual launch proves the faces can appear together. Only an idle interval that spans the end of playback exercises the decision to defer, the retry and the fresh grace period in sequence.

**Plasma remains responsible for session security.** Seeing the clock tells me the visual overlay is active. It gives no assurance that the session is locked. The clock can run independently of my custom Control Center, which provides a convenient shortcut on systems where both projects are installed.

**Target environment** · KDE Plasma 6 on Wayland, Qt, QML, C++, JavaScript and PipeWire
