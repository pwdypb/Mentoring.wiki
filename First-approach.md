## First approach

- associate aspects with microservices
- make use of two microservices in 1st round

### Trek service
- incoming request with email and image
- creates trek or associates image with that trek
- treks consists of a single waypoint for now

### User service
- incoming request with an email
- creates a user and returns ID