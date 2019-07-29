## How does it work?

The implementation of the Launcher Creator is based on a paradigm that uses _Capabilities_ and _Generators_ to do its work, all of which will be explained below.

_Capabilities_ are classes that bundle one or more _Generators_ to add a set of features to a generated project that together implement a useful and fleshed-out use-case.

Generators on the other hand are packages of files and resources that are used to add features and make changes to a user's project. Each Generator generally only makes a very specific and limited set of changes, using the UNIX philosophy of "Do one thing and do it well".


| Capabilities | Generators |
| --- | --- |
| _manage_ | _do_ |
| Manage the creation of fully working code | Create highly specific pieces of code or configuration |
| Are completley independent of each other | Are generally very dependent on the work done by other Generators |
| Don't make changes to the project | Make changes to the project |
| Don't have resources, never copy any files | Can have resources, can copy, create and change files |
| Can have complex heuristics | Are generally very simple |
| Are visible to the user | Never show up in the UI |
| Get their input from the user | Get their input from Capabilities or other Generators |


More specifically, a "Database" _Capability_ might call on a _Generator_ that would create a mySQL database service, while using another to create the _Secret_ that will store the database's connection information. Yet another
_Generator_ would create the Java code based on the Vert.x framework and copy that to the user's project. The
choice of database (mySQL, PostgreSQL, etc) and code language and framework (Node.js, Vert.x, Spring Boot, etc)
could be options that the user can pass to the _Capability_. In that aspect a _Capability_ can be as complex as
you want it to be.

And again on the other hand, a Generator named "mysql" might create the necessary OpenShift/K8s Resources to set up a database service on OpenShift. Another one named "node-database" might create the code to connect to a database from Node.js. And so forth.