This wiki page's purpose is to track my open issues I stumble upon during development.
 
| [:wrench: General](#general) | [:pencil2: TextCard](#textcard) | [:partly_sunny: WeatherCard](#weathercard) | [:memo: TodoCard](#todocard) |
| --- | --- | --- | --- |


***


## General
##### Bugs
- [ ] "stamping" a card doesn't work
- [ ] Changing a card's theme is broken
- [ ] **Settings dialog:** If the first theme color isn't selected, the `box-shadow` is cut off
- [ ] The timer's background color remains grey when the header bar color is enabled

## TextCard
##### Bugs
- [ ] modifying text doesn't work
- [ ] the tooltip isn't fading out properly

## WeatherCard
##### Bugs
- [ ] When weather API fails, the entire module fails. no error message nor retry
- [ ] Geolocation not at best accuracy

##### Features
- [ ] Card should update itself after some time.
- [ ] Possibility to add a specific city

## TodoCard
##### Bugs
- [ ] Removes wrong items when deleting
- [ ] "Clear completed" doesn't work
- [ ] Doesn't count all completed tasks