# AnalogCal

A watchOS app that shows today's calendar events as arcs around an analog dial.

> **Only available through Xcode for now.** AnalogCal isn't on the App Store or TestFlight. To use it, you
> build it from this repo in Xcode and install it on your own watch (see [Install](#install)). With a free
> Apple account, the installed app stops opening after 7 days until you install it again from Xcode.

![AnalogCal demo](design/demo/analogcal-demo.gif)

[Watch the demo in full quality (MP4)](design/demo/analogcal-demo.mp4). It's animated from the app's design,
not recorded from a watch, and it shows features that haven't all been tried on a watch yet (see [Status](#status)).

![Amethyst and Chalk faces](design/faces.png)

The images and demo above show the earlier, smaller event label, not the current pill.

## Status

This is a personal project and a work in progress. The dial showing today's events has run on a real watch
(an Apple Watch Ultra 2). Everything under *Not yet tried on a watch* is written but hasn't been tried on one,
so it may not work as described.

## Features

### Tried on a watch

- **Your day around the dial:** events before noon on the outer ring, noon to midnight on the inner. Finished
  events fade, and the half of the day you're not in is dimmed. All-day events aren't shown.

### Not yet tried on a watch

- **Next event label:** the next event is labelled on the dial with its name and a countdown, on a pill:
  outlined on Amethyst, filled on Chalk. When the name doesn't fit over the event, the pill grows past it
  (stopping before the next event on that ring, 12 o'clock, or 2.5 hours from the start), and only the part
  over the event is solid, so the pill still shows how long the event really is. Names that still don't fit
  are cut short with "…". (An earlier, smaller version of this label has run on a watch; this one hasn't.)
- **Two faces:** Amethyst (purple and gold) and Chalk (white). Long-press the dial to open Settings and switch.
- **Digital Crown:** each click moves the label to the next or previous event today. Four seconds after you
  stop turning, it goes back to the next event.
- **Open an event:** tap its arc to see its time, place and calendar.
- **Double tap:** tap your index finger and thumb together twice to open the labelled event. Needs an Apple
  Watch Series 9 or later, Ultra 2 or later, or SE 3.
- **Reminders:** a notification 5, 10, 15 or 30 minutes before events (10 by default, or off), set in
  Settings. They're scheduled for today's and tomorrow's events each time the app opens, or when your
  calendar changes while it's open. An event added while the app isn't open gets its reminder the next time
  you open the app.
- **Always On:** while the app is on screen with your wrist down, the face turns black, dims and updates once
  a minute instead of every second, to use less battery.
- **Date window:** the date sits at 12 o'clock and moves to 6 o'clock when more hands are near 12 than near 6.
  When one hand is near each (for example around 12:30 or 6:00), it stays at 12 and a hand passes over it.
- **Corners:** battery (top left), heart rate (bottom left) and free time left today (bottom right), which is
  the time until midnight not taken up by events. Battery and heart rate aren't live: they're read when the
  app opens or your calendar changes, and heart rate is the latest reading saved in Apple Health. The top
  right is left for watchOS's own clock.
- **Complications:** *Up Next* (rectangular) shows the event happening now, or the next one today or tomorrow,
  with a countdown when it's later today. *Day Ring* (circular) shows today's events around a small dial with the next start
  time. watchOS decides exactly when complications refresh.

| Always On | |
|---|---|
| ![Amethyst, Always On](design/amethyst-always-on.png) | ![Chalk, Always On](design/chalk-always-on.png) |

## Install

1. You need a Mac with Xcode. The project was built with Xcode 27.2, and older versions may not open it. The
   watch needs watchOS 26.6 or later and must be paired with an iPhone.
2. Turn on Developer Mode on the watch, and on the iPhone if Xcode asks for it.
3. Open `AnalogCal.xcodeproj`. Under **Signing & Capabilities**, set **Team** to your own Apple account for
   all three targets. If Xcode says a bundle identifier isn't available, replace `AnalogCal.AnalogCal` at the
   start of all three bundle identifiers with something of your own.
4. Choose your watch as the run destination and press **Run**.

With a free Apple account, Apple's signing for the app lasts 7 days. After that the app won't open until you
run it from Xcode again. Xcode connects to the watch over the network, so Wi-Fi that blocks connections between
devices (as some campus Wi-Fi does) can make installs fail or time out.

## Calendars and permissions

Events come from the watch's calendar. Google calendars sync in through the iPhone's Calendar app;
to include secondary or shared Google calendars, tick them at
[calendar.google.com/calendar/syncselect](https://calendar.google.com/calendar/syncselect).
The app asks for access to your calendars, to heart rate in Apple Health, and to send notifications for
reminders.

## Design files

`design/` holds the Amethyst and Chalk faces as SVG and PNG, and `design/tools/` the Python scripts
that draw them and render the demo (they need `rsvg-convert`, `ffmpeg`, Pillow and the Inter font).
