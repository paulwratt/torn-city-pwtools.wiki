# pwtools wiki for Torn City
Various tools and other bits and pieces for [Torn City](https://torn.com/), a "text based" browser RPG game by [Chedburn Networks LTD](http://chedburn.net/), development based in the UK.

## RApest (ReAttack Pest) - Userscript
Allows, after _mugging_, to add the profile to either the Friendslist or Blacklist. If the edited comment contains **ATM** then when that list is shown, and their status is "OK", then a button hot-linked to attack will be shown.

For example if I where to successfully attack, defeat, then _mug_ [profiles.php?XID=1](https://www.torn.com/profiles.php?XID=1) a series of buttons would appear on the following _Attack_ _Log_ _page_ that allows adding the profile to either the Friendslist (light-grey +) or the Blacklist (black-ish +), adding the comment "**ATM** - 100Mil limit". Some time later (after they were out of hospital), when I viewed the list, at the end of the name tag image (in this case _Chedburn_), there would be a button with the _mouseover_ text "RApest: Use ATM". If I were to then click that button, I would be taken to the profile attack page (NOT their profile info page).

## RApest (ReAssault Pest) - Extension
Provides an in-game list of previous attacks via Torn API, hot-link profiles to attack page. Also allows export to external url, an attack log, and if in a faction, "respect value" and "fair fight" multiplier information. Require user have access to a PHP server. (unfinished at this time)
