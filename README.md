<img src="images/logo.png" width="88" alt="Glassine logo">

# Glassine

Glass widgets for your Windows 11 desktop.

![Glassine's music card in four shapes: poster, wide, square and pill](images/cards.png)

**[Download the latest version](https://github.com/xiaoeden-dev/glassine/releases/latest)** (Windows 11, 64-bit, about 3 MB)

It comes with a music card and a weather card, and more widgets are planned.

## The music card

- Shows what is playing in Spotify or YouTube Music, with the cover, and picks it up by itself.
  Ordinary YouTube videos are ignored.
- Play, pause, skip and jump to any point in the song.
- Float it anywhere on the desktop, or let it slide up when you hover the taskbar.
- Four shapes in any size, with your choice of monitor, colours, frost, corners and typeface.
- Stays away while nothing is playing, and hides during full-screen games and films.

## The weather card

- The weather now, the next hours and the coming days, in colours that match the conditions outside.
- Six looks to pick from: Glow, Horizon, Words, Dial, Blocks and Pixel. Each has options of its own.
- Real glass that lets your desktop through, or solid colour.
- Search for any town, or let Glassine find where you are. That works behind most VPNs too.
- Four shapes in any size, by day and by night.
- Slow, calm movement, with a switch to keep it still.
- Keeps the last forecast while you are offline.

## The app

![The Glassine window with two screens and the cards on them](images/window.png)

- The Desk shows all your screens as they stand. Drag a card there to move it.
- Six styles change the colours of every card in one click.
- You choose how much memory and processor time Glassine may use, and it keeps to that.
- Your own shortcuts, and your whole setup saved in one file.
- Minimise or close the window and it goes to the icon near the clock. The cards stay.

## Installing

1. Download `Glassine-Setup-0.0.5.exe` from the [latest release](https://github.com/xiaoeden-dev/glassine/releases/latest) and open it.
2. Windows may say "Windows protected your PC", because Glassine does not have a paid Windows certificate yet. Choose
   **More info**, then **Run anyway**. Only do this for a file you downloaded from this page.
3. Pick a folder and finish. It needs no administrator password.

Glassine's icon sits near the clock. Click it to open the window. To remove Glassine, use
Settings > Apps > Installed apps in Windows.

## Updating

From 0.0.2 on, Glassine updates itself: open its window, click the cog, choose **Updates**, then **Update and
restart**. Your settings stay. Version 0.0.1 cannot do this yet, so install the latest
version over it once.

The Updates page shows what a new version brings before you download it. From 0.0.3 on, a small window
also tells you when one is out. You can put it off, skip that version, or switch the window off.

## Good to know

- Glassine needs no account and does not send what you play anywhere. To tell music from videos,
  it reads the titles of your browser tabs on your own PC.
- A few times a day it asks this page on GitHub if there is a newer version. You can switch that off
  under Updates. Nothing is installed until you say so, and only updates signed by Glassine's maker
  are accepted.
- Forecasts and the town search come from [Open-Meteo](https://open-meteo.com/), which gets the place you
  picked and what you type in the search. "Find my place" is off until you turn it on. It asks Windows
  and [GeoJS](https://www.geojs.io/), which goes by your internet address. The name of the nearest town
  may come from [Photon](https://photon.komoot.io/), which gets the spot rounded to about a kilometre.
- A VPN in your own time zone can still fool "Find my place" if your connection has no IPv6. Then pick
  your town by hand.
- In Firefox, music playing in a background tab is harder to recognise than in Chrome or Edge.
- Found a problem? [Open an issue](https://github.com/xiaoeden-dev/glassine/issues) and say which player and browser you use.

## Licence

Copyright © 2026 Nadun Senanyaka (xiaoeden). All rights reserved.

Glassine is free to use, but it is not open source, so its source code is not here. You may not
copy, change, re-upload or sell it. The full terms are in [LICENSE.txt](LICENSE.txt), and the
free parts it is built with are credited in [THIRD-PARTY.txt](THIRD-PARTY.txt).

Spotify and YouTube Music are trademarks of their owners. Glassine is not connected to either.
