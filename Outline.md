# Functionality outline
This document aggregates the expected functionality of _trex_.
It is far from a functional specification in both formality and depth.
But it helps in identifying the problem and pruning its domain, thus facilitating further documentation efforts.


## User aspect
A central entity is the _traveller_, essentially corresponding to a user.
Travellers possess an account so they can contact and keep in touch with other travellers via logging in to the system.
There should be a key page called _diary_, where information snippets relevant to the traveller are displayed, such as fellow travellers' stories, shared photos and so on.

It so happens that a certain portion of people like to travel in company, so a kind of grouping (_gang_) for travellers is feasible.
A gang obviously travels together, though it's lifecycle doesn't necessary bind to a single occasion.
The site should help communication between gang members with group chat, notifications about departure etc.

Integration with social media should be considered (e.g. posting/tweeting when a waypoint is reached).


## Geographical aspect
The entity called _trek_ encompasses the geographical approach of a voyage taken by one or more travellers.
It's made up of _waypoints_ with the start- and endpoint optionally being the same.
Any route taken from a waypoint to another is called _trip_.

Waypoints serve several important roles, e.g. they could be associated with sites of interest or travellers can tag their uploaded photos with them.
Although the term waypoint may share some common functionality with trip, the former expresses something more of a stationary nature while the latter refers to change in both location and time.

Integration with one or more geographic information system (i.e. Google Maps) is crucial.
It would help in assembling statistics about the travellers habits (e.g. travelled distance, revisited places or other travellers) and would minimize errors stemming from inadequately given geo info.
GIS integration should be tightly coupled with adding new waypoints to facilitate user experience, for example suggestions could help the traveller on the relevant screen.


## Business aspect
The site could provide business value through recommending third-party services and/or serving as a middleman in conducting the necessary transactions for mentioned services.

Different kind of services could be associated with waypoints and trips:
- the location pinpointed by a waypoint could be home to shops of all sorts, restaurants or accomodational possibilities
- each trip phase of a trek entails movement, so airlines or ridesharing sites come into play here
- the trek as a whole (or at least part of it) could be organised by a travelling agency

Linkage between inner entities and provided services could be introduced after the traveller created the trek, or one could be created from a recommendation.

---
Sketch for entities involved [here](https://drive.google.com/file/d/0B4MG-S1XwtA1ZGEwQklPV1BxQUU).