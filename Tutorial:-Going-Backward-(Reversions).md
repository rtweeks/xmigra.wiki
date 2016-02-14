This step of the tutorial comes after [[we've built the first production upgrade script|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Running Backwards

We are all, every programmer who has ever crafted a single line of code, each and every one of us, absolutely perfect and infallible in all the code we've written, and not a one of us has ever written a bug in a program or script, right?  Riiiiiiigggggghhht.  We all write buggy code and anyone who has worked on a large enough database has written a bug into a database upgrade script.  XMigra can (for some database systems including Microsoft SQL Server and PostgreSQL) help you find syntax errors before your script rolls out to production, but those aren't the errors that are the scariest.  The scariest errors are the ones that look fine in test and only appear when the actual usage patterns of production hit the new database: the server buckles, pages are slow or time out, and the support queue fills up faster than Wal-Mart on Black Friday morning.

In that case, what you need is a way to back those changes out.  This isn't a case where you can wait for the next rollout -- you need to get that database back to a previous point in the migration chain _right now_.  (You can feel the VP breathing down your neck now, can't you.)  You can write the perfect SQL to reverse those migrations _and_ remove all the relevant records from XMigra's bookkeeping tables under these conditions, right?  Of course this is a bad idea.  But if you plan ahead for this contingency, XMigra can help out in this situation, too.

## Providing the Reversal Steps

For each migration `.yaml` file you have in your `structure` subdirectory, you can optionally provide a `.sql` file with the same base name (e.g. `2016-01-03 create_contacts_table.sql` for `2016-01-03 create_contacts_table.yaml`) in the `rollback` subdirectory.  XMigra isn't super picky about these files -- unlike migrations, you are allowed to add, change, or delete these files at any point.  Each `.sql` file should provide the SQL commands to roll back the corresponding migration file.  Also, you don't _have_ to provide a rollback for each migration, but you won't be able to roll back the most recent migration lacking a rollback or any migration before that.

Let's add `rollback/2016-01-03 create_contacts_table.sql` with these contents:

```SQL
-- rollback/2016-01-03 create_contacts_table.sql
DROP TABLE contacts;
```

## Generating a File with Migration Reversions

Rolling back doesn't consist of only rolling back the changes in the migration -- the information XMigra uses to track the migrations applied also needs to be rolled back so later scripts can still be applied.  The `xmigra reversions` command melds the SQL in the reversal scripts with the SQL necessary to revert the bookkeeping records, too.

```console
$ xmigra reversions
-- Run the reversion scripts below (separated by -- ======= -- dividers) in
-- the order given to revert changes as far as desired.  Migrations should
-- always be reverted in the order given in this file.  If any migration is
-- not reverted and one further down this file is, XMigra will no longer be
-- able to update the database schema.

-- The query:
-- 
--     SELECT * FROM xmigra.last_applied_migrations ORDER BY "RevertOrder";
-- 
-- lists the migrations applied by the last upgrade script run against this
-- database.

========================================
-- REVERT Add contacts table (2016-01-03 create_contacts_table.yaml):

DROP TABLE contacts;

DELETE FROM xmigra.applied WHERE "MigrationID" = 'zY609VCdISMgyOE3e8UBhA==';
```

## How Far Do I Go?

XMigra will build a reversions file that will take you as far back as there are rollback scripts to work from.  You may not want to go that far.  How far should you go?  Oftentimes it is just the migrations from the most recent rollout that you'll need to walk back, and XMigra makes that available through a view named `xmigra.last_applied_migrations`.  You can find out which migrations were applied (in the correct order for reversion) with the `SELECT` statement given in the comments at the top of the reversions file.

## The Reversion File Isn't Magic

Armed with your reversions file, you are fully ready to do battle with the upgrade beast...no, not quite.  You've done the part where you have to plan ahead and provide the SQL for reverting your migrations (but you get to write it in a calm, controlled environment) and XMigra has coupled that with the SQL necessary to revert the migration tracking records.  But XMigra just doesn't know how far back you will be wanting to take this database, and so it can't compile the code to put the other parts of the system you'll learn about in upcoming chapters back to their state at the point you decide to stop.  You'll need to check out a working copy at the corresponding revision, build the `xmigra upgrade` script from that point, and run it against the database.  Depending on your deployment procedure, you may already have an upgrade script for the state prior to the rollout saved, and so it may make sense to roll the migrations back to that point and then run the older upgrade script.

## Moving On

XMigra can help coordinate a contingency for a bad rollout with reversion scripts.  Getting the views, user defined functions, (stored procedures, when applicable) and indexes back to where they were requires running an upgrade script generated from the sources at the same point in the revision history where the migration rollback stopped.  You are now ready to [[add a view to the database|Tutorial: Create a View]] or you can return to the [[Table of Contents|Tutorial]].
