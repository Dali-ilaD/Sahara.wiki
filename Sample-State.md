# Sample State

```js
{
  entities:{
  users:{
            1:{
                id: 1,
                email: 'giveittome@hotmail.com',
                name: 'Givet Tomeh'
              },
            2:{
                id: 2,
                email: 'throw_down@gmail.com',
                name: 'Throwinit downersen'
              },
            3:{
                id: 3,
                email: 'dinosaur@yahoo.com',
                name: 'Dino Suar'
              }
          },
    products:{
                1:{
                  id: 1,
                  seller_id: 1,
                  name: 'Food Jar',
                  description: 'Keep your food fresh and clean',
                  price: 6
                },
                2:{
                  id: 2,
                  seller_id: 2,
                  name: 'Car cleaner',
                  description: 'have you ride shine brighter than a diamond',
                  price: 34.99
                },
                3:{
                  id: 3,
                  seller_id: 3,
                  name: 'Keyboard',
                  description: 'the clackiest and smoothest',
                  price: 499.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  author_id: 3,
                  product_id: 3,
                  review_body: 'When I use this Food Jar, its as if I put my food in a time machine.',
                  rating_score: 5
                },
                2: {
                  id: 2,
                  author_id: 1,
                  product_id: 4,
                  review_body: 'My car shines so bright now that I don't even use my headlights at night anymore.',
                  rating_score: 5
                },
                3: {
                  id: 3,
                  author_id: 2,
                  product_id: 2,
                  review_body: 'This keyboard is so good I finally finished the novel that I started writing 20 years ago',
                  rating_score: 4
                }
            },
    cart_items:{
                1: {
                  id: 1,
                  user_id: 3,
                  product_id: 1,
                  quantity: 23
                },
                2: {
                  id: 2,
                  user_id: 3,
                  product_id: 2,
                  quantity: 34
                }
                3: {
                  id: 3,
                  user_id: 3,
                  product_id: 3,
                  quantity: 14
                }
             }
  },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email or password"],
      review: ["review can not be empty"],
    },
    session: { currentUserId: 5 }
}

```