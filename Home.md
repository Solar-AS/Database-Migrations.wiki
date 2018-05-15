## What is a Database Migration?

Database migration, in this context, refers to an _incremental_ (often _reversible_), _developer-driven_ process to **manage the schema** of an _application database_ _alongside the code_ that utilizes such database.

## Why do we need Database Migrations?

There are already a number of engineering practices (and tools that implement them) that take care of the different artifacts in use during the process of software development.

* Version control for code integrity and versioning
* Continuous integration for build integrity and repeatability
* Continuous deployment for artifact integrity and repeatability
*...

Yet, there are teams that do treat their data storage differently than what they treat other artifacts.
* hand-slapped SQL scripts
* source versioned SQL scripts
* ...

Such practices prevent answering (quickly or completely) pretty important questions:
* what is the state of a database in a given server and environment?
* has a given change been applied in a given environment?
* does this new developer have a ready-to-work database?


Database migration help answering those and other questions.

## Schema only?

But they do not come without drawbacks.
Schema and data are so intimately related that we have some relatively-common scenarios that Database Migrations cannot solve.

E.g. data-breaking changes