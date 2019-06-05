## Get XMigra

```console
$ gem install xmigra '~>1.6'
```

Or add `gem 'xmigra', '~>1.6'` (possibly with `:group => :development`) to your `Gemfile` and run `bundle install`.

## Set Up a Version Controlled Project

```console
$ mkdir tutorial
$ cd tutorial
$ git init
```

**Note 1:** This is _not_ a tutorial on using Git.  If you receive an error when running any git command, please refer to a Git tutorial like [this one](https://try.github.io/levels/1/challenges/1).

**Note 2:** Git is used as the version control system in this tutorial although XMigra also currently supports Subversion.  For the purposes of demonstration, it seems to me that setting up a Git repository is simpler than setting up one in Subversion.  Where XMigra differs between using Subversion and Git, it will be noted.

## Create a Subfolder for Database Files

All files used by XMigra for a project live in one filesystem subtree.  Create a folder to hold the XMigra files as part of the project.

```console
$ mkdir database
$ cd database
```

## Initialize the XMigra Schema

```console
$ xmigra init
====== Supported Database Systems ======

   1. Microsoft SQL Server
   2. PostgreSQL

Target system: 2



=========== Git Integration ============

Master repository URL (empty for none):



Enter a script comment.  This comment will be prepended to each
generated script exactly as given here.
Input ends on a line containing nothing but a single '.'.
-- XMigra Tutorial Upgrade Script
.
```

This creates a `database.yaml` file in the `tutorial/database` folder, containing:
```yaml
---
system: PostgreSQL
script comment: "-- XMigra Tutorial Upgrade Script\n"
```

Just add that to the Git repository and commit:

```console
$ git add database.yaml
$ git commit -m "Add XMigra schema setup"
[master (root-commit) 45e1ba8] Add XMigra schema setup
 1 file changed, 3 insertions(+)
 create mode 100644 database/database.yaml
```

## Ready to Roll

At this point, the XMigra schema is ready to collect migrations, capture index, user-defined function and/or view definitions (and/or stored procedure definitions if you chose _Microsoft SQL Server_ above -- PostgreSQL doesn't support those).  Continue on to [[Create a Table|Tutorial: Create a Table]] or return to the [[Table of Contents|Tutorial]].
