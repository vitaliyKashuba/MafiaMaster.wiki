Welcome to the MafiaMaster wiki!

* Bug with listView and crash if players > 11
ListView elements count are how-many-fit-on-screen, while scrolling down - elements are generating or get property-replaced from existing els. It caused background color and status changing of players, which layouts re-generated after scroll.
To avoid it was added setting and refreshing status and color in 'PlayersAdapter.getView()' (its where layout creates).