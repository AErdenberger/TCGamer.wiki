## HTML

* `GET / ` - `StaticPagesController#FrontendIndex`

## API Endpoints

## Users

* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

## Session

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Cards

* `GET /api/cards` - Show all of the cards
* `GET /api/cards/:card_id ` - Show a specific card, and all comments on the card

## Comments

* `POST /api/comments` - Create a comment on a card
* `DELETE /api/comments/:id` - Remove your own comment on a card
* `PUT/PATCH /api/comments/:id` - Edit your own comment on a card

## Cart_Items

* `GET /api/cart_items` - Show logged in user's cart
* `POST /api/cart_items` - Add an item to the cart
* `DELETE /api/cart_items/:id` - Remove a specific item from the cart
* `PUT/PATCH /api/cart_items/:id` - Edit an item in the cart (most likely changing quantity)