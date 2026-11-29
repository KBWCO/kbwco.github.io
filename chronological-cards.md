---
title: Cards by Game / Chronological
note: |-
  This is the chronological (/per game) listing of all cards. To find cards by set, see the [Sets page](/sets.html).

  To see cards by alphabetical listing, see the standard [Cards page](/cards.html).

  To see cards by set listing, see the [Cards by Set page](/cards-by-set.html).
---
{%- assign games = site.games | sort: "number" -%}
{%- for game in games -%}
{%- capture all-cards-created -%}
    {%- include cards-created-in-game.html game=game -%}
{%- endcapture -%}
<h2 id="{{game.title}}">{{game.title}} ({{game.played-date}})</h2>
<ol>
{%- assign cardtitles = all-cards-created | split:":==!:" -%}
{%- for cardtitle in cardtitles -%}
    {%- assign card = site.cards | where: "title", cardtitle | first -%}
    <li><a href="{{card.url}}">{{card.title}}</a></li>
{%- endfor -%}
</ol>
{%- endfor -%}
