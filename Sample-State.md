# Sample State

```
{  
entities: {  
  users: {  
    1: {  
      id: 1,  
      name: 'Daniel',  
	email: 'daniel@gmail.com',  
      listingIds: [1,2],  
      reservationIds: [],  
      reviewIds: []  
	}  
    2: {  
      id: 2,  
      name: 'Ben',  
	email: 'ben@yahoo.com',  
      listingIds: [3],  
      reservationIds: [1],  
      reviewIds: [1]  	
    }  
  },  
  listings: {  
    1: {  
      id: 1,  
      listerId: 1,  
      pictures: 'url.com/1476',  
	description: "Make sure to try hot pot while you're here!",  
	latitude: 40.7596,  
	longitude: -73.8299,  
        reservationIds: [],  
        reviewIds: []
    },  
    2: {  
      id: 2,  
      listerId: 1,  
      pictures: 'url.com/1478',  
	description: "Better than Paris, more of a fairytale Europe feel.",  
	latitude: 44.8378,  
	longitude: -0.5792,  
        reservationIds: [1],  
        reviewIds: [1]
    },  
    3: {  
      id: 3,  
      listerId: 2,  
      pictures: 'otherurl.com/489',  
	description: "West coast best coast!",  
	latitude: 33.7701,  
	longitude: -118.1937,  
        reservationIds: [],  
        reviewIds: []
    },  
  },  
  reservations: {  
  	1: {  
    	id: 1,  
      reserverId: 2,  
      listingId: 1,  
	startDate: 01-07-2023,  
	endDate: 01-13-2023  
    },  
  },  
  reviews: {  
  	1: {  
    	id: 1,  
      reviewerId: 2,  
      listingId: 1,  
	reviewText: 'This was fun to visit, but California has better beaches!',  
	rating: 4  
    },  
  },  
  ui: {  
    loading: false,  
    modal: false  
  },  
  errors: {  
    login: ["Incorrect username or password"],  
  },  
  session: { currentUserId: 1 },  
 }  
}
```