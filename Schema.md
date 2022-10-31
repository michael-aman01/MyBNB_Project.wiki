**Schema**

## `USERS` 

column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
username        | string  | not null, unique
email           | string  | not null, unique
first_name           | string  | not null
last_name           | string  | not null
birthdate           | string  | not null
password_digest | string  | not null
session_token   | string  | not null, unique

- index on `username, unique true`
- index on `email, unique true`
- index on `session_token, unique true`
- `has_many listings`
- `has_many bookings`


## `LISTINGS`

| column name  | DT | restraints      |
| ------------ | --------- | ------------- |
|`id`          | bigint    | not null, primary key |
|`user_id`    | bigint    | not null, foreign key |
|`street_address`| string  | not null, unique |
|`city`        | string    | not null |
|`zip_code`    | string    | not null |
|`state`       | string    | not null |
|`country`     | string    | not null |
|`type`| string   | not null |
|`max_guests`  | integer   | not null |
|`price` | integer   | not null |
|`cleaning_fee`| integer   | not null |
|`description` | text      | not null |
|`num_beds`    | integer   | not null |
|`num_baths`   | float   | not null |
|`num_bedrooms`| integer   | not null |

- index on `user_id, unique true`
- `user_id` references `users`
- `belongs_to user`
- `has_many reviews`
- `has_many bookings`


## `IMAGES`
column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
listing_id	    | integer | unique, not null, foreign key
url 		        | string  | unique, not null

-`listing_id` references `listings`
-`belongs_to listing`

## `BOOKINGS`

column          |  DT      |   restraints
----------------|----------|---------------------------    
id              | integer  | primary, not null, unique
start_date		        | datetime | not null
end_date		        | datetime | not null
listing_id	    | integer  | unique, not null, foreign key
user_id		      | integer  | unique, not null, foreign key
num_guests	      | integer  | not null

-`listing_id` references `listing`
-`user_id` references `user`
- `belongs_to user`
- `has_one posting`


## `REVIEWS`

| column name  | DT | restraints      |
| ------------ | --------- | ------------- |
|`id`          | bigint    | not null, primary key |
|`user_id`     | bigint    | not null, foreign key |
|`listing_id`  | bigint    | not null, foreign key |
|`location`    | int       | not null |
|`host_rating`| int      | not null |
|`check_in`    | int       | not null |
|`description` | text      | not null |
|`cleanliness` | int       | not null |
|`accuracy`    | int       | not null |

- `listing_id` references `listing`
- `user_id` references `user`
- `belongs_to user`
