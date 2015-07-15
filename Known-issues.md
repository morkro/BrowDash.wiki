This wiki page's purpose is to track my open issues I stumble upon during development.
 
| [:wrench: General](#general) | [:pencil2:Card](#textcard) | [:triangular_ruler:Card](#calculatorcard) | [:partly_sunny:Card](#weathercard) | [:calendar:Card](#calendarcard) | [:memo:Card](#todocard) | [:bell:Card](#notificationscard) |
| --- | --- | --- | --- | --- | --- | --- |


***


## General
**Cards**
- [ ] "stamping" a card doesn't work
- [ ] Changing a card's theme is broken
- [ ] When a card is active, the X cursor doesn't appear over `<header>` and closing isn't possible

**Other**
- [ ] When snackbar is visible, all underlying content _(i.e. the footer button)_ should move as well according [the styleguide](https://www.google.com/design/spec/components/snackbars-toasts.html)

## TextCard
- [ ] modifying text doesn't work
- [ ] the tooltip isn't fading out properly (i.e. when clicking outside the card)

## CalculatorCard

## WeatherCard
- [ ] When weather API fails, the entire module fails. no error message nor retry
- [ ] Geolocation not at best accuracy

## CalendarCard

## TodoCard
- [ ] Removes wrong items when deleting
- [ ] "Clear completed" doesn't work
- [ ] Doesn't count all completed tasks

## NotificationsCard

***

# History
- [x] ~~**Settings dialog:** If the first theme color isn't selected, the `box-shadow` is cut off~~
- [x] ~~The timer's background color remains grey when the header bar color is enabled~~
- [x] ~~When activating the edit mode of any card, the buttons are jumping to the new position without animation~~
- [x] ~~When opening a dialog, the button seems to be still focused and closes the dialog if the user doesn't change the focus.~~
- [x] ~~Edit and delete button are annoying and in wrong place when interacting a lot with a card~~
- [x] ~~"add card" button in footer seems to jump ~2px on hover~~
- [x] ~~In dialog it's possible to click between the list items, which causes the script to fail~~