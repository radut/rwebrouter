<p align="center">
  <img src="https://radut.github.io/rwebrouter/media/icon.png" width="128" alt="">
</p>
<h1 align="center">rWebRouter</h1>
<p align="center">
  <b>Every link opens in the right browser.</b><br>
  Ordered rules send each link to the browser, or the Chrome or Firefox profile, it belongs in, on Mac, iPhone, iPad
  and Linux. One config file for all of them; no account, no server.
</p>
<p align="center">
  <a href="https://github.com/radut/rwebrouter/releases/download/v1.0.2/rWebRouter-1.0.2-mac.dmg"><b>Download for Mac</b></a> ·
  <a href="https://apps.apple.com/app/rwebrouter/id6822012788"><b>iPhone &amp; iPad (App Store)</b></a> ·
  <a href="https://github.com/radut/rwebrouter/releases/download/v1.0.2/rwebrouter_1.0.2_amd64.deb"><b>Linux .deb</b></a> ·
  <a href="https://github.com/radut/rwebrouter/releases/download/v1.0.2/rWebRouter-1.0.2-x86_64.AppImage"><b>AppImage</b></a> ·
  <a href="https://radut.github.io/rwebrouter/">Website</a> ·
  <a href="https://radut.github.io/rwebrouter/#keyboard">Keyboard</a> ·
  <a href="https://radut.github.io/rwebrouter/#install">Install</a> ·
  <a href="https://radut.github.io/rwebrouter/#faq">FAQ</a>
</p>
<p align="center">
  macOS 15, iOS and iPadOS 18, Ubuntu 24.04 (or Debian 13; other x86_64 distributions with the AppImage) or newer
</p>

<p align="center">
  <img src="https://radut.github.io/rwebrouter/media/ios/ios-rule-editor.v2.webp" width="200" alt="iPhone: a rule for *.work.example that opens in Chrome, with a live test">
  <img src="https://radut.github.io/rwebrouter/media/ios/ios-ask.v3.webp" width="200" alt="iPhone: Ask every time lists Chrome – Work, Firefox, Edge – Personal and Open here">
  <img src="https://radut.github.io/rwebrouter/media/mac/rules.webp" width="666" alt="Mac Settings, Rules: four ordered rules sending work sites to Chrome – Work and everything else to Firefox – Personal">
  <img src="https://radut.github.io/rwebrouter/media/linux/rules.webp" width="797" alt="rWebRouter Settings on Linux, Rules tab with the same four rules">
</p>

## Features

- **Rules, top to bottom.** Each link goes to the browser of the first rule that matches. A rule *applies to* the links
  its entries match or, set to *does not apply to*, to every link except those. Entries: domain and subdomains
  (`*.work.example`), exact host, host wildcard (`meet*.example.org`), URL contains, URL regex.
- **Browser profiles.** Rules can open a Chrome, Chromium, Edge, Brave or Vivaldi profile or a Firefox profile.
  Settings finds the installed browsers and their profiles: one click adds "Chrome – Work".
- **Ask every time.** A rule, or the links that match no rule, can ask: a small popup lists every browser, or only the
  ones you picked, under names of your own and in your order.
- **Links that match no rule** go to the browser you pick for that; on iPhone they can open right in the app.
- **Test** shows which rule and browser take a link (on Linux, the exact command).
- **One config everywhere.** Export the JSON on one device, import it on the others.
- **Mac**: a menu-bar app with no window of its own; hold <kbd>⌥ Option</kbd> while clicking a link to pick the
  browser yourself. **iPhone & iPad**: a small browser that routes, plus a share extension. **Linux**: `rwebrouter`
  (the default-browser handler, with a command line) and rWebRouter Settings (GTK 4).

## Install

- **Mac**: open [the disk image](https://github.com/radut/rwebrouter/releases/download/v1.0.2/rWebRouter-1.0.2-mac.dmg),
  drag rWebRouter to Applications and start it. Signed with Developer ID and notarized by Apple. Then Settings →
  General → Links on this Mac open with → rWebRouter.
- **iPhone & iPad**: install it from the [App Store](https://apps.apple.com/app/rwebrouter/id6822012788), then
  Settings → Rules → +. Share a link to rWebRouter from any app to route it.
- **Linux (Debian, Ubuntu)**: `sudo apt install ./rwebrouter_1.0.2_amd64.deb`, then `rwebrouter make-default`.
- **Linux (other x86_64)**: `chmod +x rWebRouter-1.0.2-x86_64.AppImage` and run it; it adds itself to the app menu.
  The settings window uses the system's Python 3 with GTK 4 and libadwaita.

Every release lists SHA-256 checksums: `sha256sum --ignore-missing -c SHA256SUMS`. All files:
[releases](https://github.com/radut/rwebrouter/releases).

## Keyboard

| Action | Mac | Linux |
|---|---|---|
| Pick the browser for this one link | <kbd>⌥</kbd> + click | |
| In the chooser: open that line | <kbd>1</kbd> … <kbd>9</kbd> | <kbd>1</kbd> … <kbd>9</kbd> |
| In the chooser: move, then open | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Return</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>Return</kbd> |
| In the chooser: copy the link instead | <kbd>⌘</kbd><kbd>C</kbd> | <kbd>Ctrl</kbd><kbd>C</kbd> |
| Close the chooser, open nothing | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Settings | <kbd>⌘</kbd><kbd>,</kbd> | `rwebrouter` |
| Where would this link go? | Settings → Test | `rwebrouter test <url>` |

## Privacy

No account, no server, no analytics in the apps or on the website, no cookies. Rules and recent links stay on your
device, and a link only ever goes to the browser you route it to.
[Privacy policy](https://radut.github.io/rwebrouter/privacy.html).

## FAQ

**Can rWebRouter be the default browser on iPhone?** Only apps Apple grants the default-browser entitlement can be;
rWebRouter has requested it. Until then, share links to it or open them in it.

**Is the Mac app a browser?** No. It receives links as the default browser and passes each one on to the browser your
rules choose.

**Which browsers work?** Chrome, Chromium, Edge, Brave, Vivaldi, Firefox, Safari, Opera, DuckDuckGo, Zen and Arc,
depending on the platform, plus any app that opens web links. On Linux, browsers installed as deb, snap or flatpak are
found.

**How do I move my rules to another device?** General → Export… writes one JSON file; General → Import… on the other
device reads it.

More questions: [FAQ](https://radut.github.io/rwebrouter/#faq).

## Source and license

rWebRouter is free to use under its [terms](https://radut.github.io/rwebrouter/terms.html); its source code is not
published. The Linux packages include open-source components, whose notices ship with them. Questions and requests:
[issues](https://github.com/radut/rwebrouter/issues).

---

Chrome is a trademark of Google LLC. Firefox is a trademark of the Mozilla Foundation in the U.S. and other countries.
Safari is a trademark of Apple Inc., registered in the U.S. and other countries. Microsoft Edge is a trademark of the
Microsoft group of companies. Brave, Vivaldi, Opera, DuckDuckGo, Zen and Arc are trademarks of their respective owners.
rWebRouter is an independent app and is not affiliated with, endorsed or sponsored by any of them.

[Privacy](https://radut.github.io/rwebrouter/privacy.html) · [Terms](https://radut.github.io/rwebrouter/terms.html) ·
[Support](https://radut.github.io/rwebrouter/support.html)
