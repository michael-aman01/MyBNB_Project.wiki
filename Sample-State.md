
```  
{
    entities: {
        listings: {
            1: {
                id: 1,
                user_id: 1,
                streetAddress: '123 sesame st.',
                city: 'San Francisco',
                zipCode: '94108',
                state: 'California',
                country: 'USA',
                propertyType: 'apartment',
                maxGuests: 12,
                price: 150,
                cleaningFee: 50,
                description: 'Beautiful beach front property',
                numBedrooms: 1,
                numBeds: 1,
                numBaths: 2.5
            }      
        },
    
        reviews: {
            20: {
                id: 20,
                userId: 1,
                listingId: 1,
                description: 'Had an awesome weekend',
                cleanliness: 1,
                accuracy: 3,
                location: 3,
                checkIn: 5
            }
        },
         <!-- "images":{
        "1": {
            "post_id": "1",
            "image_url": "https://www.photo.com/2"
        } -->
      },
        bookings: {
            1: {
                id: 1,
                userId: 1,
                listingId: 1,
                numGuests: 2,
                startDate: '2023-01-01',
                endDate: '2023-01-10'
            }
        },
    
        currentUser: {
            1: {
                id: 1,
                firstName: 'michael',
                lastName: 'aman',
                email: 'michaelaman@mybnb.com',
                bio: '30 yr old fullstack developer from SF-Bay Area'
            }
        }
    },
      "ui": {
        "loading": "true/false",
        "modal": "true/false"
      },
      "errors": {
        "login": ["Incorrect username/password combination"],
        "bookingForm": ["booking details cannot be blank"]
      },
      "session": { "currentUserId": 25 }
    }
  }
}
```