---
title: Cards by Set
note: |-
  This is the listing of all cards by set. To navigate sets, see the [Sets page](/sets.html).

  To see cards by alphabetical listing, see the standard [Cards page](/cards.html).

  To see cards by chronological order / per game, see the [Chronological Cards page](/chronological-cards.html).
---
{%- assign sets = site.sets | sort: "number" -%}
{%- for set in sets -%}
{%- assign cards = site.cards | where:"set.name", set.title -%}
{%- for card in site.cards -%}
{%- if card.alternates -%}
{%- for alt in card.alternates -%}
{%- if alt.set.name == set.title -%}
{%- assign cards = cards | push: alt -%}
{%- endif -%}
{%- endfor -%}
{%- endif -%}
{%- endfor -%}
{%- assign cards-in-set = cards | size -%}
{%- assign cards = cards | sort: "set.number" -%}
<h2 id="{{set.title}}">{{set.title}}</h2>
<ol>
{%- for card in cards -%}
    <li value="{{card.set.number}}"><a href="{{card.url}}">{{card.title}}</a></li>
{%- endfor -%}
</ol>
{%- endfor -%}
