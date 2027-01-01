# VEIL 0.1.5 (Alpha)

A calm, fast desktop for Windows: 16 themes with animated wallpapers, widgets, a dock, a notch and your own bar.
Free, no account, no ads, no tracking. For Windows 11 and Windows 10 22H2, 64-bit.

![VEIL with the Gothic theme: a lady in a cathedral before a red rose window](images/gothic.jpg)

<table>
<tr><td width="50%"><img src="images/steppe.jpg" alt="VEIL with the Steppe theme: a ger under the Milky Way"><br><b>Steppe</b></td><td width="50%"><img src="images/seraph.jpg" alt="VEIL with the Seraph theme: a dark angel under a ring of light"><br><b>Seraph</b></td></tr>
<tr><td width="50%"><img src="images/whiteout.jpg" alt="VEIL with the Whiteout theme: a white can in splintering ice"><br><b>Whiteout</b></td><td width="50%"><img src="images/abyss.jpg" alt="VEIL with the Abyss theme: jellyfish in deep water"><br><b>Abyss</b></td></tr>
<tr><td width="50%"><img src="images/nocturne.jpg" alt="VEIL with the Nocturne theme: a veil before the moon"><br><b>Nocturne</b></td><td width="50%"><img src="images/midnight-city.jpg" alt="VEIL with the Midnight City theme: a skyline at night"><br><b>Midnight City</b></td></tr>
<tr><td width="50%"><img src="images/kyoto-rain.jpg" alt="VEIL with the Kyoto Rain theme: a wet street with lanterns"><br><b>Kyoto Rain</b></td><td width="50%"><img src="images/pixel-quest.jpg" alt="VEIL with the Pixel Quest theme: a castle in the clouds"><br><b>Pixel Quest</b></td></tr>
</table>

Nine of the sixteen themes, drawn by VEIL with sample games and songs. The bar at the bottom is VEIL's own; it is off until
you turn it on.

## New in 0.1.5

- **Calls on the notch:** while you talk in Discord, Teams, Zoom, Telegram, a browser and others, the notch shows the call with
  **Mute** and **Deafen**. Mute turns your microphone off in Windows, so others see no sign of it in the call program.
- **Mute in Discord too** (off by default): set two shortcuts in Discord once, and its own sign follows the notch. Settings > Notch
  says which. Then mute on the notch or in Discord, not both in one call.
- **Volume of each app:** sliders on the Controls page of the notch for the apps that have sound open.
- **The song's own volume:** the wheel on the notch and on the music widget turns only the program that plays, not the whole PC.
- **Drag the line of a song** to another place, on the music widget and on the notch.

## New in 0.1.4

- **Fixed: "Show desktop", Start, quick settings and notifications** on VEIL's bar did nothing while FACEIT was running.

## New in 0.1.2 and 0.1.3

- **Fixed: CPU, memory, network and weather widgets.** The processor always showed 0 or 1 %; the others often stood still.
  Weather now starts by itself with the city of your time zone, and understands names in Cyrillic letters.
- **Updates by themselves:** from this version on, VEIL tells you when there is a new one and installs it as soon as you say yes.
- **Several screens:** the notch and VEIL's bar are on each of them.
- **Fixed: played hours** from Steam are those of your account only.
- Discord, Teams, Zoom and others in fullscreen are no longer taken for games.
- New typefaces for clocks and widgets: Montserrat and Bebas Neue.

**You have 0.1.0 or 0.1.1?** They cannot update themselves. Install this version once over the old one; your settings stay.

**0.1.0 эсвэл 0.1.1 суулгасан бол** энэ хувилбарыг нэг удаа дээрээс нь суулгана. Тохиргоо тань хэвээр үлдэнэ. Үүнээс хойш VEIL шинэ
хувилбар гармагц өөрөө мэдэгдэж, та зөвшөөрмөгц суулгана.

## Install

1. Download [VEIL-Setup-x64.exe](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/VEIL-Setup-x64.exe) and run it. No administrator rights are needed.
2. Windows may say "Windows protected your PC", because this early version is not code signed yet. Compare the file with
   [SHA256SUMS.txt](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/SHA256SUMS.txt) if you want to be sure. If you trust it: **More info**, then **Run anyway**.
3. Five short questions, then **Finish**. Nothing on your desktop changes before that.

No installation wanted? Extract [VEIL-Portable-x64.zip](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/VEIL-Portable-x64.zip) into a folder and start `VEIL.exe`.

**Remove it:** Windows Settings > Apps > VEIL > Uninstall. Your own wallpaper and taskbar come back.

## Суулгах заавар

1. [VEIL-Setup-x64.exe](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/VEIL-Setup-x64.exe) файлыг татаад ажиллуулна. Администраторын эрх хэрэггүй.
2. "Windows protected your PC" гэсэн цонх гарч магадгүй. Энэ нь програм тоон гарын үсэггүй гэсэн үг, вирус олдсон гэсэн үг
   биш. Файлаа шалгах бол [SHA256SUMS.txt](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/SHA256SUMS.txt)-тэй харьцуулна. Итгэж байвал **More info**, дараа нь **Run anyway** дарна.
3. Таван богино асуултад хариулаад **Finish** дарна. Үүнээс өмнө таны дэлгэц өөрчлөгдөхгүй.

Суулгахгүйгээр ашиглах бол [VEIL-Portable-x64.zip](https://github.com/n0zZz/VEIL/releases/download/v0.1.5/VEIL-Portable-x64.zip)-ийг хавтас руу задлаад `VEIL.exe`-г нээнэ.

**Устгах:** Windows Settings > Apps > VEIL > Uninstall. Таны өмнөх дэвсгэр зураг, taskbar буцаж ирнэ.

## Good to know

- Tested on one Windows 11 PC with one and with two monitors. Not tested yet: Windows 10, HDR, laptops, FPS in real games.
- If Smart App Control is on in Windows Security, Windows does not run unsigned programs like this one.
- The network is used for two things: the weather widget sends a place name to open-meteo.com, and once a day VEIL asks github.com
  for a new version (Settings > Updates turns it off). The portable edition does not update itself.
- The program is in English. Screen readers cannot read the settings window yet.
- Tray icons are one click away, behind the arrow on the bar.
- Hours played come from Steam. Other games are counted from the first time you play them with VEIL running.

This page holds the finished program only, not its source code. Terms of use: [LICENSE.txt](LICENSE.txt).

The photograph in Seraph is by [Marcin Sajur](https://unsplash.com/photos/a-woman-with-dark-wings-painted-behind-her-mZ2yfyR3f9A) (Unsplash
License), changed for VEIL. The Moon in Nocturne uses maps from NASA's Scientific Visualization Studio; NASA does not endorse VEIL.
