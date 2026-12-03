---
title: Base
description: A Yapin bot for running a community server, with a dashboard for moderation, welcome, security, news, analytics, and messages. Closed source.
date: 2026-11-28
language: TypeScript / Svelte
website: https://base-yapin.vercel.app
stack:
  - SvelteKit
  - Tailwind CSS
  - Yapin bot API
  - Drizzle
---

<img class="project-banner" src="/images/base/banner.png" alt="Base banner with a violet background, the Boo character, and the words Your Yapin server helper" width="1200" height="420">

Base is a bot for [Yapin](https://yapin.gg). It helps the people who run a
community server look after it: moderation, welcome messages, security, news,
analytics, and a message composer, all managed from one dashboard.

I started it on November 28, 2026. I had wanted to build a Yapin bot for weeks,
and the bot API had reached the point where the idea in my head was finally
possible to build. Base is where I put that time.

Base is not a Yapmod project. It is a separate Yapin bot, not a Yapmod plugin,
and it does not require Yapmod. The Yapmod community server was the first server
to use it, which gave me a place to test it with real members, but that is the
only connection between the two.

<figure class="project-brand project-brand--base">
  <div class="project-brand-row">
    <div class="project-brand-mark">
      <img src="/images/base/logo.svg" alt="Base's Boo mark on a violet square" width="64" height="64" loading="lazy" decoding="async">
      <div>
        <p class="project-brand-name">base.</p>
        <p class="project-brand-tagline">Your Yapin’ server helper.</p>
      </div>
    </div>
    <div class="project-brand-colors" aria-label="Base brand colors">
      <span style="--swatch: #C9BFFF">Violet</span>
      <span style="--swatch: #171717">Ink</span>
      <span style="--swatch: #F8F8F2">Paper</span>
    </div>
  </div>
  <figcaption>The Boo mark, the lowercase wordmark, and the violet, ink, and paper palette from Base's own interface.</figcaption>
</figure>

## What Base does

Base is built around modules. You choose the ones your server needs, and each
one can be switched on or off without losing its settings. The bot handles the
Yapin side, and the dashboard is where the configuration lives.

### Moderation

Members can use `/report` to send a concern to a private staff inbox. Reviewers
can claim a report, close it, and link it to a moderation case. The same module
provides warnings, timeouts, kicks, bans, purges, slowmode, and a case history,
with `/moderation`, `/cases`, `/case`, `/warnings`, and `/myreports` as the
in-server shortcuts.

The part I care about most is what happens after someone submits a report. On
the member's side, that should be a private conversation. On the staff side, the
next moderator who comes along should be able to see what happened and whether
anybody has dealt with it yet.

### Welcome

Welcome greets people when they join. You can use a text embed or a generated
1000 × 400 PNG, and the image studio gives you control over the background,
title, subtitle, colors, alignment, font sizes, avatar, and dimming. A server's
banner can be used as the background, and the template fields cover the username,
server name, member count, user ID, and mention.

The editor previews the same PNG the bot sends. If an image render fails, Base
falls back to the text embed instead of leaving the join without a greeting.

<figure class="project-figure">
  <img src="/images/base/welcome.png" alt="Base's violet welcome image with the Boo character and the words Hey, I'm Base" width="1200" height="400" loading="lazy" decoding="async">
  <figcaption>The welcome image is generated from the server's settings: background, avatar, copy, and colors.</figcaption>
</figure>

### Security

Security combines two protections. A honeypot channel catches people who post
where they should not, and member verification puts a Yapin sign-in and a
Cloudflare Turnstile challenge between a new account and the rest of the server.
A successful check grants the access role you choose.

The settings are approved by an owner or administrator, and delegated staff can
turn protections off in an emergency. Verification and the honeypot can be
switched independently, and turning the module off keeps the saved
configuration.

### News

News publishes announcements to a Yapin channel and, optionally, to Base's
public news feed. The editor supports a visual mode and a JSON mode for one
embed, with an accent color, headline link, author, images, footer, up to ten
fields, and a row of up to five HTTPS buttons.

Posts can be saved as drafts or templates. A published post can be edited, moved
to another channel, or deleted. Webhook delivery is supported for servers that
already use one.

### Analytics

Analytics tracks messages, joins, departures, and invite sources. You can create
a tracked invitation and see how people find the server. Activity covers the last
90 days, and a tracked link can be revoked when it is no longer useful.

### Messages

`/compose` opens a private draft for the channel where the command was run. You
can write plain text, add one embed, or combine both, preview the result, and
send it as Base. The link expires after an hour, and both the author and Base
need posting access before anything is sent.

## The dashboard

The dashboard is a SvelteKit application with a Yapin sign-in. It lists the
servers where the signed-in account can manage Base, then opens the settings for
the server you pick. Owners and administrators can give other roles access to
Moderation, Welcome, Security, News, Analytics, or Messages without making them
administrators.

The first visit is an onboarding flow. Base sends the server owner a message
with a link, and the owner chooses the modules the server needs. If direct
messages are blocked, Base tries a writable text channel. New modules start
disabled.

The bot and the dashboard share the same backend, permissions, and settings. A
change made with a command shows up in the dashboard, and a change made in the
dashboard is what the bot uses the next time an event arrives.

## How it is built

Base is a TypeScript workspace. The bot client connects to Yapin and stays
online; the dashboard is SvelteKit with Svelte 5, Tailwind CSS v4, and shared
components; the API owns the modules, permissions, settings, and persistence.
Drizzle handles the schema and migrations, with SQLite locally and Turso for the
hosted database.

The bot is not a single script with every feature in one file. Each module has
its own commands and events, and the loader discovers them at startup. The
catalogue, panels, sessions, settings, and writes live in the API, so the bot
handlers and the dashboard are both adapters over the same services. That is
what lets `/welcome` and the Welcome page agree about the same server.

<aside class="project-note">
  <p><strong>Base is not open source.</strong> The source lives in a private repository. The website and the support server are the public parts.</p>
</aside>

## Why I built it

I had wanted to build a bot for weeks. Yapin's bot API is small enough to learn
in an afternoon and broad enough to build something useful with: commands,
buttons, modals, embeds, member events, roles, channels, and a way to sign in
with Yapin. Base is the project where I used all of it at once.

The Yapmod server gave me the first real place to run it. That server needed
moderation, a welcome flow, and a way to post news, and those needs shaped the
first modules. Once the bot was useful there, the dashboard became the part I
wanted to make good enough for someone else to run.

[Website](https://base-yapin.vercel.app/) ·
[Support server](https://yapin.gg/invite/LZfzTzjNHM) ·
[Public news](https://base-yapin.vercel.app/news) ·
[Privacy](https://base-yapin.vercel.app/privacy) ·
[Terms](https://base-yapin.vercel.app/terms)
