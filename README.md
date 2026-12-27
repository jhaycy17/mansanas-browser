# Mansanas Browser for Apple TV 3

<img src="icon.png" width="120" alt="Mansanas logo">

[![Download for Apple TV 3](https://img.shields.io/badge/DOWNLOAD-APPLE%20TV%203-00c49a?style=for-the-badge)](https://github.com/jhaycy17/mansanas-browser/releases/latest)
[![Version 1.3.1](https://img.shields.io/badge/VERSION-1.3.1-0a66c2?style=for-the-badge)](https://github.com/jhaycy17/mansanas-browser/releases/latest)
[![Price: free](https://img.shields.io/badge/PRICE-FREE-2ea44f?style=for-the-badge)](https://github.com/jhaycy17/mansanas-browser/releases/latest)
[![Donate with PayPal](https://img.shields.io/badge/DONATE-PAYPAL-e0286a?style=for-the-badge)](https://www.paypal.com/paypalme/jhaycy17)

A web browser with Live TV, YouTube, music, radio (Filipino stations, or stations from your country), photo search and weather for a **jailbroken Apple TV 3**.
Unofficial. Not affiliated with Apple, Google or YouTube.

## Screenshots

| Home | YouTube |
|---|---|
| ![Home](screenshots/home.png) | ![YouTube](screenshots/youtube.png) |
| **Music** | **Radio** |
| ![Music](screenshots/music.png) | ![Radio](screenshots/radio.png) |
| **Weather** | **Settings** |
| ![Weather](screenshots/weather.png) | ![Settings](screenshots/settings.png) |

## Download

**[Mansanas-Installer.zip](https://github.com/jhaycy17/mansanas-browser/raw/main/Mansanas-Installer.zip)** (Windows)

## New in 1.3: Live TV

- 43 free channels in categories: Philippines, news, movies, kids, fun, sports and more
- Add your own M3U playlist (type the link or send it from your phone)
- Left and right change the channel, up and down change the volume

## Requirements

- Apple TV 3, jailbroken, with OpenSSH
- A Windows PC on the same network

Tested on one Apple TV 3 (AppleTV3,2). Use at your own risk.

## Install

1. Extract the zip.
2. Double-click `INSTALL.bat`.
3. Type the IP address of your Apple TV.
4. Wait for **Done!**

If your Apple TV still uses the default root password, change it after installing.

## FAQ

**Which websites work?**
Simple sites work best: Wikipedia, news articles and blogs. The Apple TV's browser engine is old, so heavy modern sites may look wrong or stay blank. Netflix and Roblox will not work.

**What is Reader mode?**
On an article page, press MENU and choose Reader mode to see just the text and pictures in large letters.

**Why does Google open DuckDuckGo?**
Google search no longer works on this old browser.

**Is it safe to sign in to websites?**
Mansanas uses its own TLS connection (Mbed TLS) and checks site certificates, but it has not been independently reviewed. Avoid signing in to important accounts.

**Do I need a jailbreak?**
Yes. Mansanas installs only on a jailbroken Apple TV with OpenSSH.

**Does it work on other Apple TV models?**
The installer accepts Apple TV 3 only. It was tested on an AppleTV3,2.

**Is it free?**
Yes. Donations are optional.

**The installer asks for a password.**
It tries the default root password first. If you changed it, type your own.

**How do I update?**
Download the latest installer and run `INSTALL.bat` again.

**Where do the Live TV channels come from?**
They are free streams run by the broadcasters or their streaming services, picked from the [iptv-org](https://github.com/iptv-org/iptv) list and by testing them on an Apple TV 3. Mansanas does not host or own any of them. A channel can stop working, show ads or be unavailable in your country.

**Can I add my provider's channels?**
Yes. Open Live TV and add your M3U playlist link. Use only playlists you have the right to watch.

**How do I change the volume?**
Press UP or DOWN while Live TV, music or radio is playing. For YouTube videos, use the Volume item in the extra options menu.

**A radio station or video will not play.**
Stations are run by other people and can go offline. Try another one. YouTube changes often, so videos may stop working until there is an update.

**How does it know my country for the radio?**
It asks Cloudflare which country your internet connection is in. You can also pick the country yourself with the Country button on the Radio screen.

**How do I remove it?**
Delete `/Applications/AppleTV.app/Appliances/Mansanas.frappliance` on the Apple TV, then restart the Apple TV.

## Credits and notices

- Weather data by [Open-Meteo](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- Live TV channel links found through [iptv-org](https://github.com/iptv-org/iptv); channels belong to their owners
- Radio stations outside the Philippines from [Radio Browser](https://www.radio-browser.info/)
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) (Apache License 2.0)
- [Mozilla CA certificate list](https://curl.se/docs/caextract.html) (MPL 2.0)
- [meriyah](https://github.com/meriyah/meriyah) (ISC License)
- [astring](https://github.com/davidbonnet/astring) (MIT License)
- [yt-dlp/ejs](https://github.com/yt-dlp/ejs) (Unlicense)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) `plink`, used by the installer (MIT License)

YouTube is a trademark of Google LLC. Apple TV is a trademark of Apple Inc. Radio stations, videos and music belong to their owners.

## Support

[Donate via PayPal](https://www.paypal.com/paypalme/jhaycy17)
