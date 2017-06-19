Welcome to the COP4710_CollegeEventWebsite wiki!

3 user levels: 

super admin: creates profile for University

admin: President of student organization, can post about events/create them (associated with 1 university and 1 or more RSOs.

student: looks up event data. can create RSO or join and existing one.

University Profile: name, location, description, number_of_students, pictures, etc.

RSO: need minimum of 6 students to create one. data stored about rso includes: 

Events: name, category (types of events(social, fundraising, tech talks, etc.)), description, time, date, location, phone, email, university, privacy (public, private, protected(RSO only))(private events can be seen by
the students of the host university)(RSO events can only be seen by members of the RSO. ), note: events can be created without an RSO but needs super admin approval. After an event has been published, users can add, remove, and edit comments on the
event, as well as rating the event with up to 5 stars. The application should offer some social
network integration, e.g. posting from the application to Facebook or Google.

# Schema #

**privilege denotes student, admin, or superAdmin**
Enjoyer(+nid+: Integer*PRIMARY KEY*, privilege: String, email: String, password: String, RSOAffiliations: [Integer] *FOREIGN KEY to RSO table/rid*, uid: Integer *what university they are associated with*, name: String, events: [Integer] * FOREIGN KEY to Event*)

University(+uid+: Integer *PRIMARY KEY*,name: String, location: String, description: String, number_of_students: Integer, pictures: LONGBLOB)

Event(+eid+: Integer, category: String, description: String, time: String, date: String, phone: String, email: String, name: String, rating: Double)

Comments(+cid+: Integer *PRIMARY KEY*, eid: Integer *FOREIGN KEY to event, nid: Integer *FOREIGN KEY to the user/enjoyer*, date: String)

RSO(+rid+: Integer, number_of_members: Integer, events: [Integer] *store the event ids, list of ints*, name: String

      



