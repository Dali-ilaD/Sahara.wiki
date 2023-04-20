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
                  sellerId: 1,
                  name: 'Food Jar',
                  description: 'Keep your food fresh and clean',
                  price: 6
                },
                2:{
                  id: 2,
                  sellerId: 2,
                  name: 'Car cleaner',
                  description: 'have you ride shine brighter than a diamond',
                  price: 34.99
                },
                3:{
                  id: 3,
                  sellerId: 3,
                  name: 'Keyboard',
                  description: 'the clackiest and smoothest',
                  price: 499.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  authorId: 3,
                  productId: 3,
                  reviewBody: 'When I use this Food Jar, its as if I put my food in a time machine.',
                  ratingScore: 5
                },
                2: {
                  id: 2,
                  authorId: 1,
                  productId: 4,
                  reviewBody: 'My car shines so bright now that I don't even use my headlights at night anymore.',
                  ratingScore: 5
                },
                3: {
                  id: 3,
                  authorId: 2,
                  productId: 2,
                  reviewBody: 'This keyboard is so good I finally finished the novel that I started writing 20 years ago',
                  ratingScore: 4
                }
            },
    cartItems:{
                1: {
                  id: 1,
                  productId: 1,
                  quantity: 23
                },
                2: {
                  id: 2,
                  productId: 2,
                  quantity: 34
                }
                3: {
                  id: 3,
                  productId: 3,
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