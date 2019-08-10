This step of the tutorial comes after [[we've added roll-back steps for our first migration|Tutorial: Going Backward (Reversions)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## What Is a View?

Starting with the notion that a view is primarily a `SELECT` statement stored under a particular name in the database, XMigra groups views together with user defined database functions (UDFs) and, on databases which support them, stored procedures.  In XMigra parlance, these database object are collectively known as "access artifacts" -- rather than providing storage for data, these objects are tools used to access (retrieve, store, and/or update) data in the database.  Some RDBMSs provide extensions to the basic concepts of some of these database object types (e.g. SQL Server's indexed views and PostgreSQL's materialized views) which may not be suitable for use as XMigra access artifacts.

The main characteristic of XMigra access artifacts is that they contain code for retrieving data but not an effectively uncontrolled amount of data (as does a table or an index).  The limited information contained in any of these access artifacts and the low contention for the artifacts means that dropping and recreating them is inexpensive.  The nature of these objects, consisting as they do of code, also makes it desirable to treat them during the development process in the same manner as other code: each one should be defined in a file that can be updated when a code change becomes desirable (or at least necessary).

## Defining the View

Having a contacts table is great for storing our contact information, but mail-merging directly from that table get cumbersome: first name and last name are separate fields and the rules for handling a contact number for a business are not clear.  We can create a "full name" view to help us with this.

XMigra helps us out again when it comes to getting started with a new view (or other access artifact):

```console
$ VISUAL=atom xmigra new --view contact_fullnames
```

which opens up the newly created file in my editor (use `EDITOR` instead of `VISUAL` if you prefer a console editor like `vi` or `emacs`):

[[images/tutorial/new_view.png]]

Looking at this we see that the file is declaring creation of a view (`define: view`) and providing some SQL (`sql: |` followed by a block of SQL)...except what is that `[{filename}]` thing?  That doesn't look like SQL!

XMigra supports a _filename metavariable_, a text pattern in the SQL of access artifacts that is replaced with name of the file (without the `.yaml` extension) before the SQL is added to the upgrade script.  A [later section](#access-artifact-file-names) gives additional details on the benefits of and XMigra's tools surrounding this metavariable.

Let's change the SQL to be (remember, it has to be indented in the `.yaml` file with spaces):

```SQL
CREATE VIEW [{filename}]
AS SELECT
  *,
  COALESCE(first_name || ' ', '') || last_name as full_name,
  COALESCE(last_name || first_name, last_name, company) as sort_key
FROM contacts;
```

Save this file, and you are ready to generate a new upgrade script that includes your new view using `xmigra upgrade`!

### What if My View References Another View?

...which references another view, which puts the data in a box and mails it...

Let's say we look up contact IDs by full name quite frequently.  It might be helpful to have a view for that (`EDITOR=cat` will dump the new file to STDOUT):

```console
$ EDITOR=cat xmigra new --view contact_names_and_ids
---
define: function
sql: |
  CREATE VIEW [{filename}]
  AS SELECT <<<query>>>;
```

Let's fix the view SQL (in the editor of your choice) with a real definition (don't forget the YAML indentation):

```sql
CREATE VIEW [{filename}]
AS SELECT full_name, id
FROM contact_fullnames
WHERE full_name IS NOT NULL;
```

Ah, but now we have a dependency on the `contact_fullnames` view.  Let's add a declaration for this to the file:

```yaml
referencing:
  - contact_fullnames
```

XMigra's dependency declaration system for views (and user-defined functions) will resolve the correct order of definition when generating an upgrade script.  Each source file that needs to declare one or more dependencies should include this top-level `referencing` key mapping to a sequence of names of the pre-requisite artifacts.  Please be careful about the case of the entries and any YAML special characters -- the casing of the dependency must match the case of the access artifact source file base name whether or not the file system is case sensitive.

### Yey!  I Never Have To Make Another ALTER VIEW Migration -- Ever!

This is an over-simplification.  XMigra's access artifact system generally works as long as you keep access artifacts as a segregated layer on top of storage.  But any user-defined functions or views that get tied into storage (e.g. as part of a computed column in a table -- yech, just make a view!) have to be managed through migrations.  This is generally a self-inflicted problem and not inherent in XMigra's model.

## The Other Kinds of Access Artifact

In addition to views, XMigra also supports user-defined functions (`xmigra new --function`) and, for RDBMSs supporting them, stored procedures (`xmigra new --procedure`).  Stored procedures do not participate in dependency resolution but otherwise these artifacts are, _mutatis mutandis_, treated the same as views by XMigra.

## Access Artifact File Names

Having a metavariable in the source code file means that it is harder to copy the SQL for defining your access artifact over to an ad hoc query tool (e.g. SQL Server Management Studio or a command-line `psql` client).  XMigra imposes no requirement to use the metavariable, so where is the benefit and how can we address the negative consequences?

### The Metavariable In (or Out Of) the Code

First, it is usually a questionable choice to copy the code to an ad hoc tool in order to run it.  In most scenarios, the object of your `CREATE` statement already exists, in which case you either need an `ALTER` instead of a `CREATE` or a `DROP` before you create.  Conveniently, the `DROP` option is what XMigra implements for you in an upgrade script (so long as upgrade scripts were used to define these objects).

If the reason for pasting the creation SQL into the tool is for assistance (Intellisense, etc.), XMigra does provide a command for rendering the SQL as it would look without the metavariable: `xmigra render`.  The path to the artifact file to be rendered must be passed as the command line argument:

```console
$ xmigra render access/contact_fullnames.yaml
CREATE VIEW contact_fullnames
AS SELECT
  *,
  COALESCE(first_name + ' ', '') + last_name as full_name,
  COALESCE(last_name + first_name, last_name, company) as sort_key
FROM contacts;
```

### Renaming the Access Artifact

XMigra requires that the SQL given in an access artifact source file create the appropriate type of object (as indicated by the `define` key) in the database _having the same name as the source file_ (excluding the `.yaml` extension).  This makes locating the source file that defines the access artifact easy.  It also makes spelling errors in the access artifact name (either in the file name or the `CREATE` statement) obvious very quickly.  But if you have to write the name into the SQL _and_ give it as the file name, **it's not [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).**

The purpose of the metavariable is to remove a redundancy between the name of the file and the name of the database object it creates.  This means that renaming the source file for the object will result in renaming the object created without any need to modify the SQL.  Using the metavariable makes it all DRY again.

### But I Use "[{filename}]" as a Column Name in Seven of My Tables!

First, you need some help :)

XMigra understands that there are occasional cases where a different metavariable string would be preferable, so it can be changed to the string of your choice with a setting in the `database.yaml` file (remember to use YAML syntax if there are YAML special characters):

```yaml
filename metavariable: (((THISFILE)))
```

## Nothing New Under the Sun

There is nothing special about the `xmigra new` command when used with one of the `--view`, `--function`, or `--procedure` flags.  It just builds a skeleton file in the correct directory with the given name and (possibly) opens it in an editor.  If you prefer to create the files by hand, XMigra won't give you any grief about it.

## Moving On

Now that you've created an access object, we can look at [[XMigra's support for managing indexes|Tutorial: Create an Index]].  Or you can head back to the [[Table of Contents|Tutorial]].
