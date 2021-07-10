
# Users
| Column Name | Data Type | Details
| ------------- | ------------- | ------------- |
| id  | Integer | not null, primary key  |
| f_name | String | not null  |
| l_name | String   | not null  |
| username  | String   | not null  |
| email  | String   | not null, unique |
| hashed_password | String  | not null  |
| profile_image | String  | not null |
| coin_balance | Integer | not null |