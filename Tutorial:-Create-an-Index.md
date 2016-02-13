This step of the tutorial comes after [[we've created a view|Tutorial: Create a View]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## There Are Indexes and There Are Indexes

Indexing is one of the most valuable features of a relational database and most RDBMSs incorporate indexes into many different features.  The primary key constraint on a table, for instance, can be considered as a kind of index (in Microsoft SQL Server, the primary key usually forms a "clustered index"), since it specifies an organization for the records of the table.  Both PostgreSQL and Microsoft SQL Server use an (unique) index to implement `UNIQUE` constraints.  These kinds of indexes, the ones affecting which records can be stored in a particular table, are best created or dropped through a migration script (like [[here|Tutorial: Create a Table]] or [[here|Tutorial: Add a Column]], but using SQL that creates or drops an index).

XMigra makes a special provision for when you (or your DBA) thinks an additional index will speed up access without unduly slowing down insertion or deletion of records (the inherent trade-off of indexing).  With a good file naming scheme, this can help developers understand the indexes that exist on the tables of the database which _may_ lead to access strategies that leverage these existing indexes in applications accessing the database.

## Creating the Index Definition

In our sample database we recognize that, as our business grows, scanning the table of contacts by last name could become quite a burden, especially for something like an auto-complete list; to implement that feature, we'd need lightning fast retrieval of the matching records.  Let's add an index on that field to increase retrieval speed.

As with the last step, the `xmigra new` command, this time with the `--index` flag, will create the skeleton file for us and open it in an editor.  The name given for the index definition file must be unique to the entire XMigra schema, so incorporating the name of the table into the name of the index is a good idea.  Let's make the file:

```console
$ VISUAL=atom xmigra new --index contacts_last_name
```

There is no output from this command (if it is successful), but it does open an editor window with the file contents:

```yaml
# indexes/contacts_last_name.yaml
---
sql: |
  CREATE INDEX [{filename}]
  ON <<<table>>> (<<<columns>>>);
```

What we see here is obviously not valid SQL.  We need to fill out the table and columns to be indexed but we also, contrary to how it [[works with views|Tutorial: Create a View]], have to replace `[{filename}]` with the base name of this file (excluding the `.yaml` extension).  This last necessity is an open bug -- the XMigra command should have handle that task for us.

[[As with access artifacts|Tutorial: Create a View]], XMigra requires this SQL to define an index with the same name as the file containing it.  XMigra explicitly does not provide the filename metavariable in these files because dealing [idempotently](https://en.wikipedia.org/wiki/Idempotence) with a rename (especially if the old name is later reused) is hideously difficult, especially because Git and Subversion have a hard time recognizing and expressing the rename to XMigra.  (This is irrelevant to access artifacts because they all get destroyed and recreated in each upgrade.)  Therefore, renaming an index definition file causes XMigra to drop the old index and create a new index.  The need to manually change the index name in the definition is intended to remind XMigra users of this fact, since the change to the file will also indication a drop/re-create.

Let's make the file look like this:

```yaml
# indexes/contacts_last_name.yaml
---
sql: |
  CREATE INDEX contacts_last_name
  ON contacts (last_name);
```

Save the file and the index becomes part of any upgrade script generated from these source files.

## How This Impacts Generated Upgrade Scripts

XMigra tracks index names and a hash of the content of the corresponding definition file.  If the content of the index definition file as read for the upgrade script generation differs from the definition of the same file as applied to the database by a previous upgrade script, the index will be dropped and re-created with the new definition.  If the index simply did not exist prior to the new upgrade script, it will be created.  Indexes created by XMigra upgrades that no longer have a definition file are just dropped.

The moral of this story is: don't commit changes to your index definition file unless you accept that the index may be dropped and re-created.

## Moving On

You now know how to leverage XMigra's index management, so it's time to examine [[extending the migration chain by creating another table|Tutorial: Create a Second Table]].  Or you can always go back to the [[Table of Contents|Tutorial]].
