---
layout: splash
title: "Suffer Island"
permalink: /
header:
  overlay_color: "#1a1a1a"
  actions:
    - label: "Join the Discord"
      url: "https://discord.gg/PKMjMtXvqj" # front matter can't use site.discord_url; keep in sync with _config.yml
excerpt: "A community for games designed purely to make you su... HAVE FUN!"
games:
  - title: "Blood on the Clocktower"
    excerpt: "Social deduction, lies and betrayal. Play or just watch."
  - title: "Survival games"
    excerpt: "Minecraft survival series where staying alive is the whole game."
  - title: "Brand-new formats"
    excerpt: "Life Series and Naked and Afraid style challenges, plus formats you won't find anywhere else."
---

## What is Suffer Island?

We're building a community for people who like social deduction, survival challenges and brand-new formats. Want to watch or play? Join our Discord.

{% include feature_row id="games" %}

{% assign latest = site.posts.first %}
{% if latest %}

## Latest news

**[{{ latest.title }}]({{ latest.url | relative_url }})**, {{ latest.date | date: "%B %-d, %Y" }}. [All news](/news/)
{% endif %}

## Why is it called that?

Well, ʖᒷᓵᔑ⚍ᓭᒷ ╎ℸ̣'ᓭ designed ℸ̣𝙹 ᒲᔑꖌᒷ you suffer, ᓭ╎ꖎꖎǁ. ᔑリ↸ リ𝙹ℸ̣ ᔑℸ̣ ᔑꖎꖎ ʖᒷᓵᔑ⚍ᓭᒷ I ᒷリ⋮𝙹ǁ watching you suffer.

## Join the team

Applications for **builders**, **developers** (Java, plugins), **Blockbench modellers** and **artists** are open now. [See the open roles](/applications/) or [apply here](https://forms.gle/4sNXk279jced1zsZ9).
