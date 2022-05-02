For any system design, needs to consider following

* Minimum Viable Product (MVP)

* Estimation of scale

* Design goal

* API to be accessed by end users

* Final system design

## Minimum Viable Product 

Support the basic use cases for an OTT platform.
- Register user accounts.
- Play or skip a video file.
- Display list of movies or TV shows.
- Search movies or TV shows.

## Estimation of scale

- Determine the user profile data based on number of users.
- Determine movie & TV metadata
- The metadata can be stored in a relational DB. If user profile contains id, email, name, phone number etc. and if this is combined 2 KB then for 200 million users, the size of the profile data = 200 * 1000 000 * 2 KB
                                            = 200 * 1000 * 2 MB
                                            = 400 GB
 This 400 GB data can be stored easily in a relation database without sharding.
- But the movie file, trailer file or thumbnail needs to be stored in BLOB storage like AWS s3, HDFS etc.