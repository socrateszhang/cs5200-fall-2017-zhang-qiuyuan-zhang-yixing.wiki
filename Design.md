# The design about the Movie Review project

### Class Diagram
![Class Diagram](https://github.com/socrateszhang/MovieReview/blob/master/class_diagram.jpg)

### Description
#### Users
 * There are four kind of users: admin, regular, critic, producer.
 * Admin have can create, read, update and delete other users.
 * Regular user can write comments on movie.
 * Critic can write professional comments on movies.
 * Producer can create, update and delete movies.
 * Users can also like other users.
#### Domain objects
 * A person is one of an actor or a director.
 * An actor can actor many movies.
 * A director can director many movies.
 * A movie can be acted by many actors and directed by many directors.

