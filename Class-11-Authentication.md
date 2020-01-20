# Authentication

## User Modeling 
When creating authentication we model the user like any other real-life thing. Some data like emails, user name and addresses can be saved in the database as plain text. Other things, like passwords, socials, credit card info should be encrypted. When it's encrypted it is seen as a hash that not even developers with database permissions. 

## Cryptography 
Cryptography is the science of encoding message so they can only be read by someone who has the key necessary to decode the string.

## Types of cryptography

### Hash Algorithm
This method takes the message itself and turns it into a hash that is difficult to reverse. One flaw about hashing is that the same message will always result in the same hash. If someone were to take a dictionary file and hash every word, letter, number combo they could then compare a hash they wish to decode by comparing it to every hash the dictionary produced.

