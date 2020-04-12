## users

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null
username        | string    | not null, indexed, unique
bio             | text      | null
email           | string    | not null, indexed, unique
session_token   | string    | not null, indexed, unique
password_digest | string    | not null
profile_url     | string    | null
