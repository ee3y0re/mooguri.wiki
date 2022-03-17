```
 {
  entities: {

    users: {
      1: {
        id: 1,
        username: "0reoC8kies",
        email: "vanillabean@abbymail.com",
      },
      2: {
        id: 2,
        username: "StrawB3rrie5",
        email: "iceyice@abbymail.com",
      },
      3: {
        id: 3,
        username: "MonstrCookies123",
        email: "smoothestsmoothie.abbymail.com",
      },
      4: {
        id: 4,
        username: "demoKUPO"
        email: "moogleMoo@abbymail.com"
      }
    },

    products: {
      1: {
        id: 1,
        productName: "Shadowscapes Tarot",
        description: "By author, Barbara Moore, and artist, Stephanie Pui-Mun Law.",
        price: 30.66,
        category: "metaphysical",
        seller_id: 3,
        availability: 3,
      },
      2: {
        id: 2,
        productName: "Moldavite Pendant",
        description: "This crystal opens up the heart chakra. Side effects may include cold sweats, crying episodes, and rapid transformation.",
        price: 20.00,
        category: "metaphysical",
        seller_id: 3,
        availability: 16,
      },
      3: {
        id: 3,
        productName: "Pride ring, LGBTQ+ ring, rainbow ring, pressed flowers, resin ring, resin band, pressed flower ring, charity ring, gift.",
        price: 10.94,
        category: "jewelry",
        seller_id: 2,
        availability: 25,
        description: "Ring made of resin and pressed rainbow flowers. Avoid exposing ring to intense temperatures and moisture.",
      },
      4: {
        id: 4,
        productName: "Silver Pave Long Chain with Ear Cuff Earrings, Star Earrings, Korean Fashion Jewelry, Chain Earrings, Wedding, Bridesmaid, Gift Wrap E34",
        price: 24.50,
        category: "jewelry",
        seller_id: 2,
        availability: 36,
        description: "Silver cubic zirconia with a clip-on closure. Made of brass.",
      },
      5: {
        id: 5,
        productName: "Custom Neon Sign",
        price: 32.49,
        category: "decoration",
        seller_id: 1,
        availability: 5,
        description: "A motto, a momento, and a message in general. Please provide your choice of words in a message to the seller.",
      },
      6: {
        id: 6,
        productName: "Steven Universe Nap Time, Print, Poster, Anime, Manga, Art, Gift",
        price: 17.00,
        category: "decoration",
        seller_id: 1,
        availability: 5,
        description: "Colors may vary slightly. Give it to your best Steven-Universe-fan-friend! Or hang it on your wall, ya Steven-Universe-fan!",
      },
    },

    shopping_cart: {
      buyerId: 4,
      productId: [1, 4, 6],
    },

    comments: {
      1: {
        id: 1,
        body: "My skin is clear, the sun is shining, I'm getting a bonus on my paycheck, and I met the love of my life!",
        commenterId: 2,
        productId: 2,
      },
      2: {
        id: 2,
        body: "It's okay. I just like the color green",
        commenterId: 1,
        productId: 2,
      },
      3: {
        id: 3,
        body: "This was a gift for my mother's sister's husband's mom's sister's daughter's cousin. They loved this gift so much!",
        commenterId: 3,
        productId: 4,
      },
      4: {
        id: 4,
        body: "We are the crystal gems~ ^^",
        commenterId: 2,
        productId: 6,
      }
    },

  },
  errors: {
    login: ["Please input the correct email and/or password."],
    paymentForm: ['Please select a valid payment method.'],
    reviewForm: ["Please complete the review before submitting."],
  },
  session: {
    currentUserId: 4
  }

}
```