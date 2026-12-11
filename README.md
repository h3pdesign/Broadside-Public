# Broadside — public website

<p align="center">
  <a href="https://youtu.be/QWbe6JGMkro" title="Watch the Broadside promo video on YouTube">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/cover-light-text.webp">
      <img src="assets/readme/cover-dark-text.webp" alt="Broadside: your feeds as a newspaper. Watch the promo video." width="720">
    </picture>
  </a>
</p>

<p align="center"><a href="https://youtu.be/QWbe6JGMkro"><strong>▶ Watch the promo video</strong></a></p>

Standalone GitHub Pages marketing site for Broadside, modeled on the Morphia and Liquid Record public websites. This repository contains only public website content and selected App Store screenshots, not the app source.

Live site: https://h3pdesign.github.io/Broadside-Public/ (English) and https://h3pdesign.github.io/Broadside-Public/de/ (German)

## Hosting

GitHub Pages serves the `main` branch root. `.nojekyll` enables direct static serving. There are no JavaScript dependencies, trackers, cookies, external fonts, or third-party embeds.

## Preview

Run `python3 -m http.server 8080` in this folder, then open http://localhost:8080.

## App Store release

Broadside is live on the App Store as "Broadside Newspaper" (app id 6839681018). Since December 4, 2026 both pages carry the `apple-itunes-app` smart banner meta tag and the primary buttons link to https://apps.apple.com/app/broadside-newspaper/id6839681018. The public TestFlight beta is https://testflight.apple.com/join/rrdjZYj8.

Pricing (€4.99 per month, €19.99 per year, €39.99 Lifetime in Germany, 7-day free trial on the subscriptions) comes from the app's StoreKit configuration and App Store metadata as of November 27, 2026. Verify against the live listing after release. Local prices may vary. English and German pages must stay in sync.

Screenshots are the raw app captures of version 1.0 composed into real Apple device bezels (Apple Design Resources: iPhone 18 Pro Max, iPad Pro 13", MacBook Pro 16") with transparent backgrounds, in `assets/screenshots/devices` (added 2026-12-10 from the 1.2 captures: widgets, margins, settings, Duo unfolded, Watch; iPhone 700 px, iPad 1000 px, Mac 1600 px wide, WebP with alpha). They have no baked-in captions, so both languages share them and captions live in the HTML.

## Rights

Copyright © 2026 h3p. App branding, screenshots, and website content are reserved to their owner. Public availability does not grant a license to redistribute the app or its assets.
