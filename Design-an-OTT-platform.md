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
- Read/write ratio.
- Query per second.

## Design goal
- Availability - determines if the site is available
- Consistency 
- Latency

Availability is more important than consistency. CAP Theorem.
Latency is also very important design goal for the OTT platform. 
What would happen to latency if a very large file needs to be loaded ?

## API
How does outside world access Netflix ?

Perform following use cases using the API 
1. Sign in/ sign up
1. Search based on genre, caste or movie file name
1. Given a movie icon play or resume
1. Display list of movies.

## Final design

![image](https://user-images.githubusercontent.com/61991580/166415082-cc35d8e4-9342-49ca-b49e-721356a8a321.png)

**Search use case**

- Since the search is based on movie name, genre or the cast, text search is useful here. 
For bigger string, elastic search is required where bigger string is broken into smaller words. Example of elastic search is email or chat message search.

- To search list of movies based some text, search is made across different tables and display the results. 
Now when user select a movie icon and select play, if the movie file is located in different geographic location than the user, then loading the few GB movie file, would take long time and end user experience would be bad.

- Movie file is broken into chunks and store into the BLOB storage. To address the latency issue, movie file chunks are transferred to user nearest CDN location and CDN path(URL) is returned. The CDN URL is stored along with original location in movie_path table.
When user select the movie icon, a specific chunk file is loaded using the CDN URL retrieved from movie_path table. AKMAI, Cloud front, Cloud flare etc. are Content Delivery Network providers.
- CDN is used for static large files.
 

**Schema Definitions**


![image](https://user-images.githubusercontent.com/61991580/166418938-b286b348-db76-4f47-b0bb-3f6eac5fb76c.png)


**Sparse and dense distribution of movie file chunks** 

- Sparse distribution uses smaller chunks.

![image](https://user-images.githubusercontent.com/61991580/166421172-7bdd2135-a645-401f-9794-e4c7faea6fb8.png)

- Metadata of movie file read is synchronous operation but movie file read itself is asynchronous operation.

