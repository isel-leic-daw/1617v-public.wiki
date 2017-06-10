# Project requirements 

# Release 3

## Goals

Add support for token based access control, using the [OpenID Connect](opened connect) (OIDC) protocol, on both the API and browser-based client application. 

## Requirements

* Client application obtains user identity using the OIDC protocol.
* Web API uses access tokens for access control.
* Client application obtains access tokens using the OIDC protocol.
* Implement the OpenID Provider (OP) (e.g using [MITREid Connect](https://github.com/mitreid-connect/)), using username and password authentication.

## Delivery

* The release 3 must be delivery until July 10, via the creation of a 1.0.0 tag on the GitHub repository.

# Release 2

## Goals

Create an academic management user interface, running on the browser and using exclusively the HTTP API developed for Release 1 (except for loading of static content such as HTML, javascript and images).
If required, that HTTP API can be changed to cater for the release 2 requirements

## Requirements

* The home page should show:
  * the paginated list of all courses, if the user is not authenticated.
  * the teacher details, if the user is a teacher.
  * the student details, if the user is a student.

* The application should support the navigability and actions presented in the following [diagram](https://raw.githubusercontent.com/isel-leic-daw/1617v-public/master/img/daw.png).
[[https://raw.githubusercontent.com/isel-leic-daw/1617v-public/master/img/daw.png]]

* An administrator can perform all actions.

* An anonymous user can only access the courses list and details.

* Support for bookmarking and deep-linking is highly valued.

## Delivery

* The release 2 must be delivery until May 29 (end of week 12), via the creation of a 0.2.0 tag on the GitHub repository.

# Release 1

## Goals 

Create an academic management system accessible via an HTTP API.

## Domain

* Users
  * There are two types of users: teachers and students.  
  * Each user has a name and an email address.
  * Each student has a unique number.
  * Each teacher has a unique number.
  * Only administrators can create users.

* Course (a curricular unit such as "Software Laboratory")
  * A course has an unique name (e.g. "Software Laboratory") and an unique acronym (e.g. "LS").
  * A course has a coordinator teacher.
  * For each semester, there may be zero or more classes ("turmas").
  * Only administrators can create or remove courses.

* A semester is characterized by
  * The year (start year and end year), such as "1415".
  * The semester in the year ("winter" or "summer").
  * It is usual to represent a semester with a string such as "1415v".

* Class ("turma")
  * A class is associated with one course and one semester. There may be multiple classes for the same course in any given semester, with different identifiers (e.g. "D1" and "N1").
  * A class has one or more teachers, and a teacher teaches in one or more classes on a given semester.
  * A class has zero or more students.
  * A class can be created or edited by the course's coordinator or by an administrator.
  * The set of students can be edited by the course coordinator, by any class teacher or by an administrator. If the class has auto-enrollment enabled, then the students can also join or leave a class.  

* Groups
  * A group is a set of one or more students, formed in the context of a class. The maximum number of students may be different for each class.
  * Groups can be created by the course coordinator, by any class teacher or by an administrator.
  * Any student can join a group if it is enrolled in the class and the group's student limit wasn't reached yet.
  * Any student can leave a group.

## Additional requirements

* Listings should support pagination and search.

* Authentication should use the [HTTP Basic scheme] (https://tools.ietf.org/html/rfc7617). Better authentication mechanisms will be introduced in future releases.

* Error information should use the format described in the [Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807) specification.

* The release 1 delivery must also include all the API documentation required to use it. Namely, it should be possible to create an API client just by using this documentation or the external documents referenced by it. However, the documentation should not hinder the API evolution.

## Delivery

* Release 1 must be delivery until April 25 (end of week 7), via the creation of a 0.1.0 tag on the GitHub repository.