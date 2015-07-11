This wiki page's purpose is to track my open issues I stumble upon during development.
 
| [:wrench: General](#general) | [:pencil2: TextCard](#textcard) | [:partly_sunny: WeatherCard](#weathercard) | [:memo: TodoCard](#todocard) |
| --- | --- | --- | --- |


***


## General
- [ ] "stamping" a card doesn't work
- [ ] Changing a card's theme is broken
- [x] ~~**Settings dialog:** If the first theme color isn't selected, the `box-shadow` is cut off~~
- [x] ~~The timer's background color remains grey when the header bar color is enabled~~
- [x] ~~When activating the edit mode of any card, the buttons are jumping to the new position without animation~~
- [ ] When snackbar is visible, all underlying content _(i.e. the footer button)_ should move as well according [the styleguide](https://www.google.com/design/spec/components/snackbars-toasts.html)
- [x] ~~When opening a dialog, the button seems to be still focused and closes the dialog if the user doesn't change the focus.~~

## TextCard
- [ ] modifying text doesn't work
- [ ] the tooltip isn't fading out properly (i.e. when clicking outside the card)

## WeatherCard
- [ ] When weather API fails, the entire module fails. no error message nor retry
- [ ] Geolocation not at best accuracy

## TodoCard
- [ ] Removes wrong items when deleting
- [ ] "Clear completed" doesn't work
- [ ] Doesn't count all completed tasks