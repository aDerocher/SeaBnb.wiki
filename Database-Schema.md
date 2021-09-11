### Users
| Column Name  | Data Type | Details           |
|--------------|-----------|-------------------|
| ID           | Integer   | Not Null, Primary |
| fName        | vchar     | Not Null, 50      |
| lName        | vchar     | Not Null, 50      |
| email        | vchar     | Not Null, 100     |
| profilePhoto | vchar     |                   |
| hostScore    | int       |                   |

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