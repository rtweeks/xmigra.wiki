This step of the tutorial comes after [[we've created an index on our contacts table|Tutorial: Create an Index]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Sometimes One Just Isn't Enough

With a growing business, we now would like to keep track of more than a list of contacts.  It might be nice to keep notes on conversations we've had linked to the contact with whom we spoke (I'll ignore conferences with multiple people).  Let's create a `conversation_notes` table, and for that we'll need a new migration:

```console
$ xmigra new create_conversation_notes_table
Warning: This command has extended the production migration chain.

Backing up your development database now may be advantageous in case you need
to accept migrations developed in parallel from upstream before merging your
work back to the mainline.

```

Don't panic.  Getting a warning might be scary, but if you read the warning you'll realize it could be so much worse if you don't follow the best practice.  I mean, you _could_ blow away and rebuild your development database; depending on how much seed data you have (or how valuable/tricky the test cases you've loaded in your development environment are) this may be too expensive and a database backup might be a good idea before you go start upgrading.

There are several ways to specify a handler other than the default "warn on standard error" handler: you can define an executable file called `on-prod-chain-extended` or `on-prod-chain-extended-local` (add `.bat` when working on Windows), or give an executable command name (no spaces) as the value of the `xmigra-on-production-chain-extended` git attribute on the `database.yaml` file.  With these, you could have XMigra trigger a command to automatically take a backup of your database and, if the executable exists, XMigra will forgo the warning.

## The Second Migration

Our new migration file looks mostly like:

```yaml
# structure/2016-02-06 create_conversation_notes_table.yaml
---
starting from: 2016-01-03 create_contacts_table
sql: "<<<<< INSERT SQL HERE >>>>>\n"
description: "<<<<< DESCRIPTION OF MIGRATION >>>>>"
changes:
- "<<<<< WHAT THIS MIGRATION CHANGES >>>>>"
```

This really isn't different from our [[first migration that created the contacts table|Tutorial: Create a Table]], except that the `starting from` lists our previous migration instead of `empty database`.  If you are following along on your own, the date in the `starting from` field will be different because it will be the date you created the first migration file (as will be the date included in that migration file's name).  Let's fill in the placeholders to make it:

```yaml
# structure/2016-02-06 create_conversation_notes_table.yaml
---
starting from: 2016-01-03 create_contacts_table
sql: |
  CREATE TABLE conversation_notes (
    id BIGSERIAL PRIMARY KEY,
    contact_id INTEGER NOT NULL
      CONSTRAINT FK_conversation_notes_contact REFERENCES contacts (id)
      ON DELETE CASCADE
      ON UPDATE CASCADE,
    timepoint timestamp with time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
    content text NOT NULL
  );
description: Add conversation_notes table
changes:
- public
- public.conversation_notes
- conversation_notes
```

Nothing here that wasn't explained when we created the first table.  In the generated upgrade script, this SQL will follow the SQL of the first migration we created, which is important because of the foreign key set up in this SQL.

## Being Good About the Rollback

We should be good database-ecosystem citizens and provide a rollback for our operations team.  That's in `rollback/2016-01-03 create_contacts_table.sql`:

```sql
DROP TABLE conversation_notes;
```

Because the rollback sequence occurs in the reverse order of the migration chain, this table will get dropped before the table it references with the foreign key relation.

## Moving On

That's all for creating our second table.  Next up is [[adding a column to an existing table|Tutorial: Add a Column]].  And, as always, there is also the [[Table of Contents|Tutorial]].
