# Sample State

{  
entities: {  
  users: {  
    1: {  
      id: 1,  
      name: 'Daniel',  
	email: 'daniel@gmail.com',  
      listing_ids: [1,2],  
      reservation_ids: [],  
      review_ids: []  
	}  
    2: {  
      id: 2,  
      name: 'Ben',  
	email: 'ben@yahoo.com',  
      listing_ids: [3],  
      reservation_ids: [1],  
      review_ids: [1]  	
    }  
  },  
  listings: {  
    1: {  
      id: 1,  
      lister_id: 1,  
      pictures: 'url.com/1476',  
	description: "Make sure to try hot pot while you're here!",  
	latitude: 40.7596,  
	longitude: -73.8299,  
        reservation_ids: [],  
        review_ids: []
    },  
    2: {  
      id: 2,  
      lister_id: 1,  
      pictures: 'url.com/1478',  
	description: "Better than Paris, more of a fairytale Europe feel.",  
	latitude: 44.8378,  
	longitude: -0.5792,  
        reservation_ids: [1],  
        review_ids: [1]
    },  
    3: {  
      id: 3,  
      lister_id: 2,  
      pictures: 'otherurl.com/489',  
	description: "West coast best coast!",  
	latitude: 33.7701,  
	longitude: -118.1937,  
        reservation_ids: [],  
        review_ids: []
    },  
  },  
  reservations: {  
  	1: {  
    	id: 1,  
      reserver_id: 2,  
      listing_id: 1,  
	start_date: 01-07-2023,  
	end_date: 01-13-2023  
    },  
  },  
  reviews: {  
  	1: {  
    	id: 1,  
      reviewer_id: 2,  
      listing_id: 1,  
	review_text: 'This was fun to visit, but California has better beaches!',  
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