# Zen Customization

<p align="center">
  <a href="https://zen-browser.app/"><img alt="Zen Browser" src="https://img.shields.io/badge/Zen_Browser-202020?style=plastic&amp;logo=zenbrowser&amp;logoColor=white"></a>
  <img alt="CSS" src="https://img.shields.io/badge/CSS-663399?style=plastic&amp;logo=css&amp;logoColor=white">
  <img alt="SVG" src="https://img.shields.io/badge/SVG-FFB13B?style=plastic&amp;logo=svg&amp;logoColor=black">
  <a href="LICENSE"><img alt="GNU GPL v3.0" src="https://img.shields.io/badge/License-GPL--3.0-blue?style=plastic"></a>
</p>

Catppuccin Mocha Red styling for Zen Browser in dark mode. It centers the logo and search box on the Home and New Tab pages, adds an animated search border, and applies the palette to Settings and Add-ons.

## Windows profile location

```text
C:\Users\USERNAME\AppData\Roaming\zen\Profiles\PROFILE\chrome
```

Replace `USERNAME` with your Windows username and `PROFILE` with the full name of your Zen profile folder. To find your active profile, open `about:support` in Zen and click **Open Folder** next to **Profile Folder**. [Zen Browser profile guide](https://docs.zen-browser.app/guides/manage-profiles)

## Installation

1. Create a folder named `chrome` inside your Zen profile folder if it does not already exist.
2. Place [`userContent.css`](userContent.css) and [`logo.svg`](logo.svg) together inside `chrome`. If you already have a `userContent.css` file, merge the stylesheet into your existing file to keep your custom rules.
3. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. [Zen Browser customization guide](https://docs.zen-browser.app/guides/live-editing)
4. Restart Zen Browser and use a dark color scheme to see the changes.
