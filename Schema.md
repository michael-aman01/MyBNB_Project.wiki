**Schema**

## `USERS` 

column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
username        | string  | not null, unique
email           | string  | not null, unique
password_digest | string  | not null
session_token   | string  | not null, unique


## `LISTINGS`

column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
title           | string  | not null
price           | integer | not null
location        | string  | not null


## `IMAGES`
column          |  DT     |   restraints
----------------|---------|---------------------------    
id              | integer | primary, not null, unique
listing_id	    | integer | unique, not null, foreign key
url 		        | string  | unique, not null


## `BOOKINGS`

column          |  DT      |   restraints
----------------|----------|---------------------------    
id              | integer  | primary, not null, unique
date		        | datetime | not null
listing_id	    | integer  | unique, not null, foreign key
user_id		      | integer  | unique, not null, foreign key

## `REVIEWS`

column          |  DT      |   restraints
----------------|----------|---------------------------    
id              | integer  | primary, not null, unique
date		        | datetime | not null
listing_id	    | integer  | unique, not null, foreign key
user_id		      | integer  | unique, not null, foreign key
content | text | not null