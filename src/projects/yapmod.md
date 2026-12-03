---
title: Yapmod
description: An open-source client mod for Yapin with themes, plugins, and the tools to build them.
date: 2026-10-20
language: TypeScript / Rust
source: https://github.com/yapmod
stack:
  - SolidJS
  - Tauri
  - React Native
  - Browser extensions
---

<img class="project-banner" src="/images/yapmod/banner.svg" alt="Yapmod's pink cat mark and wordmark on a softly dotted background" width="870" height="351">

Yapmod is an open-source client modification for [Yapin](https://yapin.gg), a
chat application with servers, voice calls, and screen sharing. It lets you
change how Yapin looks with CSS themes and extend how it works with JavaScript
plugins, from the settings of the app you already use.

I started it in October 2026 as a desktop application. It has since become a
shared client, a browser extension, a desktop app, a mobile app, and a set of
tools for building plugins. Yapmod is an independent community project.

<figure class="project-brand">
  <div class="project-brand-row">
    <div class="project-brand-mark">
      <img src="/images/yapmod/app-icon.png" alt="Yapmod app icon: a pink cat on a rounded pink square" width="64" height="64" loading="lazy" decoding="async">
      <div>
        <p class="project-brand-name">Yapmod</p>
        <p class="project-brand-tagline">Yapin, made yours.</p>
      </div>
    </div>
    <div class="project-brand-colors" aria-label="Yapmod brand colors">
      <span style="--swatch: #DD5A8C">Pink</span>
      <span style="--swatch: #F5EEDC">Cream</span>
      <span style="--swatch: #608CFA">Blue</span>
    </div>
  </div>
  <figcaption>The cat mark, the wordmark, and the pink, cream, and blue that run through the site, the apps, and the plugin interface.</figcaption>
</figure>

## One client, four places to use it

The [client](https://github.com/yapmod/client) builds into one JavaScript file
that runs inside Yapin. The [Chrome and Firefox extension](https://github.com/yapmod/web)
loads it into a browser tab. The [desktop app](https://github.com/yapmod/desktop)
loads the same client in a Tauri window on macOS, Windows, and Linux. The
[mobile app](https://github.com/yapmod/mobile) wraps it in an Expo and React
Native shell for iOS and Android.

That separation is the most useful change I made. A fix to the plugin system can
reach all four places without rebuilding each host. The desktop host handles
native notifications, launch at login, window controls, transparency and blur,
and app updates. The mobile host handles phone notifications, an in-app browser,
and a three-finger recovery gesture. Its own integration with Yapmod's settings
is a plugin too.

The client itself is built with SolidJS. Yapin is a React application, so the
client lives beside another interface rather than replacing it. Themes are CSS.
Plugins are JavaScript that registers settings pages, controls, and behavior
with the client. Both are stored locally in the browser or app.

## The first desktop app

The [original codebase](https://github.com/ilyeshdz/yapmod) used Tauri and Rust
to open Yapin in the system WebView and inject my own client code into the page.
It grew quickly: native notifications, a system tray, themes, a plugin system,
community catalogs, and application updates. The interface moved to SolidJS, and
I added a browser extension target too.

A lot of the work was in the details around those features. Making settings
survive a restart. Getting window controls to work inside Yapin's own title bar.
Sorting out Linux AppImage packaging. Keeping plugins working when the page
replaced the elements they were attached to.

I had already started separating the client from its host and updating it
independently, but the desktop application and the modification still lived in
one codebase. Maintaining them together was becoming difficult. In November, I
archived that version and rebuilt the foundations.

## The rewrite

The new client shipped as 1.0 on November 19, 2026. The desktop app followed on
November 20. The extension shipped the same day. On November 23 I published the
mobile build, an APK for Android and an IPA for iOS. Of everything I shipped that
month, the phone version is the one that makes me happiest about the rewrite.
Someone had asked me a perfectly reasonable question about using Yapmod on their
phone. A month earlier my best answer was that I had built it for my Mac. Now I
could send them a file.

The releases kept coming after that first week. The client is at 1.6.0, the
typed SDK at 1.7.0, the desktop app at 1.3.0, the extension at 1.0.1, and the
mobile app at 0.1.0. The desktop app gained theme-aware transparency and
background blur, and an optional integration with [Yaplay](https://github.com/ilyeshdz/yaplay),
the overlay I built separately. The mobile app gained runtime client updates,
in-app browser links, and automatic recovery when the page is lost in the
background.

<figure class="project-figure">
  <img src="/images/yapmod/desktop-settings.webp" alt="Yapmod Desktop settings showing notifications, launch at login, app versions, and updates" width="1196" height="896" loading="lazy" decoding="async">
  <figcaption>Yapmod Desktop's settings, including native notifications, launch at login, and app updates.</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/yapmod/website.webp" alt="The Yapmod website with the headline Yapin, made yours and download buttons for desktop, extension, and mobile" width="1440" height="1000" loading="lazy" decoding="async">
  <figcaption>The Yapmod site is the front door for the client, the extension, the desktop app, the mobile app, and the release notes.</figcaption>
</figure>

## Most of the rewrite was the plugin system

I wanted plugins to have a proper place in the application. They can register
settings pages, use shared SolidJS controls, and save preferences through a
typed, reactive storage API. They can also contribute profile and role actions,
member annotations, local avatar decorations, link previews, and prompt policies.
Turning a plugin off removes its registered UI and resources while keeping its
preferences for the next time it is enabled.

Yapin is a React application, so integrating another interface into it means
dealing with elements that can disappear and be recreated during navigation. The
client watches the relevant parts of the page and mounts its settings again when
needed. Plugin authors can register a section without having to solve that
problem themselves.

There are constraints beyond the interface too. Yapin's Content Security Policy
rules out `eval` and `new Function`, so the runtime executes plugins through
temporary inline scripts. Loading, replacing, and unloading a plugin all need to
leave the page in a usable state.

The API has grown with the official collection. The [typed SDK](https://github.com/yapmod/client/releases/tag/types-v1.7.0)
now describes profile, member, decoration, preview, and local storage APIs, plus
manifest feature requirements and the shared UI components. The client release
that goes with it lets plugins use those features without shipping their own
versions of the same controls.

## The official collection

The [official collection](https://github.com/yapmod/official-collection) is
where the API gets used in public. It holds seven plugins maintained by Yapmod:

- **Link Previews** shows platform-specific cards for social posts, videos,
  music, and code, with a fallback for other websites.
- **Local Badges** lets you design personal badges for your own profile. They
  stay in your browser.
- **Profile Item Details** inspects artwork and role colors on an open profile,
  or previews decorations from My Profile.
- **Local Decorations** imports avatar decorations and wears them locally in
  conversations and on your profile.
- **Quiet Popups** dismisses install and notification prompts, Plus offers, and
  other interruptions on desktop and mobile.
- **Role Inspector** shows a server role's permissions directly from its popup
  on a member profile.
- **Server Aliases** adds private aliases, colors, and notes to server members
  while keeping their original names visible.

The collection also publishes **Black**, a theme by ilyeshdz, and it uses the
same catalog workflow as the starters below. The seven plugins require Yapmod
Client 1.6.0 or later.

## Making it easier to build something

I built a plugin CLI with hot reload, published the TypeScript definitions, and
made a [plugin starter](https://github.com/yapmod/plugin-starter). The starter
builds a catalog with a download page and import URLs, so sharing a plugin is
part of the workflow rather than something you figure out at the end.

The [theme starter](https://github.com/yapmod/theme-starter) does the same for
CSS collections. Rose and Ocean are working examples. A theme can be a single
stylesheet, and a collection can be published from a public GitHub repository
without a server.

The documentation covers setup, themes, plugin development, the API, settings
and storage, lifecycle and cleanup, and distribution. It is written for someone
who has an idea and wants to see it in the Yapin tab they already have open. The
plugin CLI's hot reload is the part I use most: save a file, and the change
appears in the same Yapin tab.

My own [plugin collection](https://ilyeshdz.github.io/yapmod-plugin/) includes a
character counter in the message composer and a quick-reply shortcut. They give
me small, practical ways to use the API as it grows.

<figure class="project-figure">
  <img src="/images/yapmod/plugin-docs.webp" alt="Yapmod documentation showing the Your first plugin tutorial and a code example" width="1440" height="1000" loading="lazy" decoding="async">
  <figcaption>The plugin guide walks through a live character counter, from the first render to a build you can install.</figcaption>
</figure>

## What is in the organization

The work is split into repositories so each host can move on its own schedule.
This is the current map:

<div class="project-repos">
  <a class="project-repo" href="https://github.com/yapmod/client">
    <strong>client</strong>
    <span>The shared client, plugin API, and typed SDK. One bundle for every host.</span>
    <small>v1.6.0 · types v1.7.0</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/web">
    <strong>web</strong>
    <span>Chrome and Firefox extension with stable and pre-release client channels.</span>
    <small>v1.0.1</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/desktop">
    <strong>desktop</strong>
    <span>Tauri app for macOS, Windows, and Linux. Notifications, tray, transparency, and updates.</span>
    <small>v1.3.0</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/mobile">
    <strong>mobile</strong>
    <span>Expo and React Native app for iOS and Android with the client and mobile plugin built in.</span>
    <small>v0.1.0</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/official-collection">
    <strong>official-collection</strong>
    <span>Seven official plugins and the Black theme, maintained with the shared catalog workflow.</span>
    <small>Yapmod Client 1.6.0+</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/plugin-starter">
    <strong>plugin-starter</strong>
    <span>A public repository that builds a plugin catalog, download page, and import URLs.</span>
    <small>Template</small>
  </a>
  <a class="project-repo" href="https://github.com/yapmod/theme-starter">
    <strong>theme-starter</strong>
    <span>The same idea for CSS themes, with Rose and Ocean as working examples.</span>
    <small>Template</small>
  </a>
</div>

The documentation and release notes live on [yapmod.vercel.app](https://yapmod.vercel.app/).
The [releases page](https://yapmod.vercel.app/releases) lists every client, SDK,
desktop, extension, and mobile version in one place.

## What I want to keep building

The project now involves as much work on the tools for other developers as on
the app itself. That is the part I want to keep building: making a small change
to Yapin easy to write, try, and share.

The rewrite made that possible in a way the first version could not. A plugin
author can start from the starter, run the CLI, and see the change in the same
tab. A theme author can publish a stylesheet and a catalog without a server. The
desktop, extension, and mobile hosts can pick up a client fix without waiting for
three separate releases. I want to keep making that path shorter, on whichever
screen someone happens to use.

[Website and downloads](https://yapmod.vercel.app/) ·
[Documentation](https://yapmod.vercel.app/docs) ·
[Release notes](https://yapmod.vercel.app/releases) ·
[Yapmod community](https://yapin.gg/invite/yapmod)
