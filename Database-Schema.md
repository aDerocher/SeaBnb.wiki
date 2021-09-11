### Users
| Column Name  | Data Type | Details           |
|--------------|-----------|-------------------|
| ID           | Integer   | Not Null, Primary |
| fName        | vchar     | Not Null, 50      |
| lName        | vchar     | Not Null, 50      |
| email        | vchar     | Not Null, 100, unique     |
| profilePhoto | vchar     |                   |
| hostScore    | int       |                   |
***


### Spots
| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| ID          | Int       | Not Null, primary |
| name        | vchar     | Not Null, (50)    |
| location    | vchar     | Not Null          |
| price       | int       | Not Null          |
| host        | int       | ref:userId        |
| description | vchar     | Not Null          |
| reviews     | int       | ref: reviewId     |
| rules       | int       | ref: ruleId       |
| amenities   | int       | ref: amenityId    |
***


### Bookings
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| ID          | Int       | Not Null             |
| Guest       | Int       | Not Null, ref:userId |
| Spot        | Int       | Not Null, ref:spotId |
| checkIn     | Date      | Not Null             |
| checkOut    | Date      | Not Null             |
***


### Reviews
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| ID          | Int       | Not Null             |
| Guest       | Int       | Not Null, ref:userId |
| Spot        | Int       | Not Null, ref:spotId |
| checkIn     | Date      | Not Null             |
| checkOut    | Date      | Not Null             |
***


### Reviews
| Column Name | Data Type | Details           |
|-------------|-----------|-------------------|
| ID          | Int       | Not Null, Primary |
| author      | int       | Not Null          |
| score       | int       | Not Null          |
| content     | vchar     | Not Null          |
***


## BONUS
***

### Messages
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| ID          | Int       | Not Null             |
| Guest       | Int       | Not Null, ref:userId |
| Spot        | Int       | Not Null, ref:spotId |
| checkIn     | Date      | Not Null             |
| checkOut    | Date      | Not Null             |