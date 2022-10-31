

```  
{
    entities: {
        listings: {
            1: {
                id: 1,
                user_id: 1,
                street_address: '123 sesame st.',
                city: 'San Francisco',
                zip_code: '94108',
                state: 'California',
                country: 'USA',
                property_type: 'apartment',
                max_guests: 12,
                price: 150,
                cleaning_fee: 50,
                description: 'Beautiful beach front property',
                num_bedrooms: 1,
                num_beds: 1,
                num_baths: 2.5
            }      
        },
    
        reviews: {
            20: {
                id: 20,
                user_id: 1,
                listing_id: 1,
                description: 'Had an awesome weekend',
                cleanliness: 1,
                accuracy: 3,
                location: 3,
                check_in: 5
            }
        },
         "images":{
        "1": {
            "post_id": "1",
            "image_url": "https://www.photo.com/2"
        }
      },
        bookings: {
            1: {
                id: 1,
                user_id: 1,
                listing_id: 1,
                num_guests: 2,
                start_date: '2023-01-01',
                end_date: '2023-01-10'
            }
        },
    
        currentUser: {
            1: {
                id: 1,
                first_name: 'michael',
                last_name: 'aman',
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