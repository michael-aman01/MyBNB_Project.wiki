**Schema**

## `USERS` 

column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
username        | string  | not null, unique
email           | string  | not null, unique
password_digest | string  | not null
session_token   | string  | not null, unique

- index on `username, unique true`
- index on `email, unique true`
- index on `session_token, unique true`
- `has_many listings`
- `has_many bookings`


## `LISTINGS`

column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
title           | string  | not null
price           | integer | not null
location        | string  | not null
user_id     | string    | not null

- index on `user_id, unique true`
- `user_id` references `users`
- `belongs_to user`
- `has_many reviews`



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
date		        | datetime | not null
listing_id	    | integer  | unique, not null, foreign key
user_id		      | integer  | unique, not null, foreign key

-`listing_id` references `listing`
-`user_id` references `user`
- `belongs_to user`

## `REVIEWS`

column          |  DT      |   restraints
----------------|----------|---------------------------    
id              | integer  | primary, not null, unique
date		        | datetime | not null
listing_id	    | integer  | unique, not null, foreign key
user_id		      | integer  | unique, not null, foreign key
content | text | not null

- `listing_id` references `listing`
- `user_id` references `user`
- `belongs_to user`
