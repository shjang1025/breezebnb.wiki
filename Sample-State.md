``` json
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "email": "test1@test.com",
        "username": "user1",
        "password_digest": "pw1",
        "session_token": "st1",
        "gender": "Male"
      },
      "2": {
        "id": 2,
        "email": "test2@test.com",
        "username": "user2",
        "password_digest": "pw2",
        "session_token": "st2",
        "gender": "Female"
      }
    },
    "likes": {
      "1": {
        "id": 1,
        "user_id": 1,
        "room_id": 2
      },
      "2": {
        "id": 2,
        "user_id": 2,
        "room_id": 1
      }
    },
    "rooms": {
      "1": {
        "id": 1,
        "title": "Cozy Apartment",
        "description": "A cozy apartment with an ocean view",
        "price": 200,
        "location": "San Francisco",
        "category": "Apartment",
        "max_person": 2,
        "user_id": 1
      },
      "2": {
        "id": 2,
        "title": "Cozy Cabin",
        "description": "Tiny cabins nestled in nature outside Seattle",
        "price": 270,
        "location": "Seattle",
        "category": "Cabin",
        "max_person": 4,
        "user_id": 2
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "room_id": 1,
        "user_id": 2,
        "rating": 5,
        "comment": "Great place to get away from hectic life!"
      },
      "2": {
        "id": 2,
        "room_id": 2,
        "user_id": 1,
        "rating": 4,
        "comment": "Nice location!"
      }
    },
    "reservations": {
      "1": {
        "id": 1,
        "user_id": 1,
        "room_id": 2,
        "start_date": "2024-03-23",
        "end_date": "2024-03-25"
      },
      "2": {
        "id": 2,
        "user_id": 2,
        "room_id": 1,
        "start_date": "2024-03-25",
        "end_date": "2024-03-28"
      }
    }
  }
}

```