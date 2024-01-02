# Welcome to the BnB Pro wiki!

##  Features
  * Spot (Full Create, Read, Update, Delete functions)
  * Review ( Create, Read, Update(API only), Delete functions)
  * Image upload using AWS S3 and Multer

## Features in Works
  * Search Bar functionality
  * Booking Implementation  
  * Review Image upload using AWS S3/Multer

## API Docs

[API DOCS](https://github.com/goonkiloz/bnb-pro-full-build/wiki/Api-Docs)

## Schema

<img width="742" alt="bnb-pro-db-schema" src="https://github.com/goonkiloz/bnb-pro-full-build/assets/101352416/8dca7e29-62bb-428b-8d98-c89875c5bca8">

## Pseudocode for Redux State
```

 const airbnb = {
  session: {
    user: {
      // User data
      id: 'userId',
      firstName: 'User First Name',
      lastName: 'User Last Name',
      email: 'User Email',
      username: 'Username'
    }
  },
  spots: {
    id: {
      // Spot data
      ownerId: 'Id of user that owns spot',
      address: 'address',
      city: 'city',
      state: 'state',
      country: 'country',
      lat: 'latitude',
      lng: 'longitude',
      name: 'Name of spot',
      description: 'description',
      price: 'price',
      avgRating: 'average rating of spot',
      previewImage: 'image to be previewed on landing page'
    },
  },
  reviews: {
    id: {
      // Review data
      spotId: 'spot review is for',
      userId: 'user review is from',
      review: 'review text',
      stars: 'stars for review',
      User: {
        id: 'id of user review is from',
        firstName: "User First Name",
        lastName: "User Last Name"
    },
    ReviewImages: [
        {
            id: "id of image",
            url: "url of image"
        }
    ]
    },
  }
}

```

