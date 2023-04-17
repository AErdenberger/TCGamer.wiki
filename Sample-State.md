```json
{
	entities: {
		users: {
                    id: 1
                    username: named_user
                    email: thisisdefinitelyauser@gmail.com
                },
		cards: {
                    id: 543
                    name: "Archangel Elspeth"
                    game: MTG
                    rarity: "Mythic Rare"
                    printing: regular
                    foil: true
                    price: 7.70
                },
                comments: {
                id: 1
                body: "This went really well in my Ghave EDH deck!"
                author_id: 1
                card_id: 543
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
		postErrors: []
	}
}
```