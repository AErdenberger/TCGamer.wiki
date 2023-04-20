```
{
	entities: {
		users: {
                    id: 1,
                    username: "named_user",
                    email: "thisisdefinitelyauser@gmail.com"
                },
		cards: {
                    id: 543,
                    name: "Archangel Elspeth",
                    game: "MTG",
                    rarity: "Mythic Rare",
                    printing: "regular",
                    imageUrl: "https://cards.scryfall.io/large/front/3/5/35ed6263-bdd7-4013-ac8c-9b652d71a0db.jpg?1680824366",
                    foil: true,
                    price: 7.70
                },
                comments: {
                    id: 1,
                    body: "This went really well in my Ghave EDH deck!",
                    authorId: 1,
                    cardId: 543
                },
                cart_items: {
                    id: 1,
                    buyer_id: 1,
                    card_id: 543,
                    quantity: 1
	}
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		commentErrors: []
	}
}
```