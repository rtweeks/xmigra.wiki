This step of the tutorial comes after [[the schema project is set up|Tutorial: Setup]].

**Note:** This step is for explanation of XMigra's paradigm and most general migration functionality; XMigra provides a much more developer-friendly way to create, modify, and destroy tables or other database constructs described in [[Create a Table Declaratively|Tutorial: Create a Table Declaratively]].

Let's use a small business data-tracking system as our tutorial example and start out with a contact list.

## Create the Contacts Table

I like to use [Atom](https://atom.io) (a GUI smart editor) for editing my text files, so I'll specify that tool with the `VISUAL` environment variable.  XMigra always prefers `VISUAL` to `EDITOR` (which indicates a CUI editor that will take over the terminal/console) when given, but `EDITOR=vim` would work, too.

```
$ VISUAL=atom xmigra new create_contacts_table
```

## Edit the Migration File

The `xmigra new` command opens up the migration file it just created:

[[images/tutorial/first_migration_skeleton.png]]

XMigra uses the YAML data representation language heavily, mostly for the literal block style that will allow us to embed SQL without any modification except indentation.  The generated file contains a skeleton of the YAML needed for a migration but there are three things in this file we need to modify to make this migration fully functional: the SQL, the description, and the list of changes.

### SQL

At the moment, the generated migration skeleton is one of the rough edges of the XMigra tool.  Ideally, the `sql` key in this skeleton would come with a literal block value and look like:

```
sql: |
  <<<<< INSERT SQL HERE >>>>>
```

Let's edit the file to look like this:

```
sql: |
  CREATE TABLE contacts (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    street VARCHAR(80),
    street2 VARCHAR(50),
    city VARCHAR(50),
    state VARCHAR(10),
    country VARCHAR(25) DEFAULT 'USA',
    postal_code VARCHAR(15),
    company VARCHAR(80)
  );
```

### Description

This field gets added to databases on which the XMigra upgrade scripts are run.  It allows DBAs a first-pass understanding of what changes have been applied.  One typical use is to include a short description and an issue-tracking reference.  Let's make it:

```
description: "Add contacts table"
```

### Changes

When XMigra [[looks for history of objects|Tutorial: Reviewing Structural Change History]], this is the field it references.  We should list here all of the items we view as being changed by this migration in any way we expect we might reference them, so let's set it this way (`public` being the default schema name in PostgreSQL):

```
changes:
  - public
  - public.contacts
  - contacts
```

(Don't forget to use YAML quoting if the items contain YAML special characters -- like square brackets, which are often used in Microsoft SQL Server name escaping.)

### What's "starting from"?

Each migration records the previous migration in the migration chain, guaranteeing a fully ordered migration chain.  Since the first migration in the chain has no previous migration, XMigra uses a special value -- "empty database" -- to indicate this condition.

## The structure/head.yaml File

Although XMigra did not open this file in the editor, it did generate it with the content:

```yaml
---
latest change: 2016-01-03 create_contacts_table
```

This indicates that our migration is the most recent migration included in the migration chain.  Use of `xmigra new` (or `xmigra new --migration`) keeps this file pointed at the most recent migration.  Of course, if this is modified in separate branches, a conflict will occur when the changes are merged together -- but this is a feature and not a bug, and XMigra provides [[assistance for resolving the condition|Tutorial: Changes in the "structure" Directory (Branched)]].

## Generating the Upgrade Script

XMigra effects changes to the database via an upgrade script, but never runs the script itself.  The `xmigra upgrade` command just dumps the upgrade script to STDOUT.  In the grand Unix tradition, this can be piped to a command-line database client for execution -- but XMigra doesn't know anything about that.  It can also be sent to a file for compliance management or a review procedure; it's all the same to XMigra.

```console
$ xmigra upgrade
-- XMigra Tutorial Upgrade Script
-- *********************************************************
-- ***                    WARNING                        ***
-- *********************************************************
-- 
-- THIS SCRIPT IS FOR USE ONLY ON DEVELOPMENT DATABASES.
-- 
-- IF RUN ON AN EMPTY DATABASE IT WILL CREATE A DEVELOPMENT
-- DATABASE THAT IS NOT GUARANTEED TO FOLLOW ANY COMMITTED
-- MIGRATION PATH.
-- 
-- RUNNING THIS SCRIPT ON A PRODUCTION DATABASE WILL FAIL.


BEGIN;
CREATE OR REPLACE FUNCTION enable_plpgsql() RETURNS VOID AS $$
  CREATE LANGUAGE plpgsql;
$$ LANGUAGE SQL;

SELECT
  CASE
  WHEN EXISTS(
    SELECT 1
    FROM pg_catalog.pg_language
    WHERE lanname = 'plpgsql'
  )
  THEN NULL
  ELSE enable_plpgsql()
  END;

DROP FUNCTION enable_plpgsql();

CREATE OR REPLACE FUNCTION f_raise(text)
RETURNS VOID
LANGUAGE plpgsql AS
$$
BEGIN
  RAISE EXCEPTION '%', $1;
END;
$$;

CREATE OR REPLACE FUNCTION f_alert(text)
RETURNS VOID
LANGUAGE plpgsql AS
$$
BEGIN
  RAISE NOTICE '%', $1;
END;
$$;

CREATE OR REPLACE FUNCTION f_resolvename(varchar(100), varchar(100)) 
RETURNS OID 
LANGUAGE plpgsql AS
$$
DECLARE
  Statement TEXT;
  Result OID;
BEGIN
  Statement := 'SELECT ' || quote_literal($1) || '::' || $2 || '::oid;';
  EXECUTE Statement INTO Result;
  RETURN Result;
EXCEPTION
  WHEN OTHERS THEN RETURN NULL;
END;
$$;

SELECT
  CASE
  WHEN current_database() IN ('postgres', 'template0', 'template1')
    THEN f_raise('Invalid target database.')
  END;

CREATE OR REPLACE FUNCTION xmigra_27c1a7131d266eec6995d52deaec61d1() RETURNS VOID AS $$
BEGIN
RAISE NOTICE 'Ensuring version tables:';

IF NOT EXISTS(
  SELECT * FROM information_schema.schemata
  WHERE schema_name = 'xmigra'
) THEN
  CREATE SCHEMA xmigra;
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' AND table_name = 'applied'
) THEN
  CREATE TABLE xmigra.applied (
    "MigrationID"          varchar(80) PRIMARY KEY,
    "ApplicationOrder"     SERIAL,
    "VersionBridgeMark"    boolean DEFAULT FALSE NOT NULL,
    "Description"          text NOT NULL
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' AND table_name = 'previous_states'
) THEN
  CREATE TABLE xmigra.previous_states (
    "Changed"                   timestamp NOT NULL,
    "MigrationApplicationOrder" int NOT NULL,
    "FromMigrationID"           varchar(80),
    "ToRangeStartMigrationID"   varchar(80) NOT NULL,
    "ToRangeEndMigrationID"     varchar(80) NOT NULL,
    
    CONSTRAINT PK_previous_states PRIMARY KEY (
      "Changed",
      "MigrationApplicationOrder"
    )
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' AND table_name = 'access_objects'
) THEN
  CREATE TABLE xmigra.access_objects (
    "type" varchar(40) NOT NULL,
    "name" varchar(150) PRIMARY KEY,
    "order" SERIAL
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' and table_name = 'indexes'
) THEN
  CREATE TABLE xmigra.indexes (
    "IndexID" varchar(80) PRIMARY KEY,
    "name" varchar(150) NOT NULL
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' and table_name = 'branch_upgrade'
) THEN
  CREATE TABLE xmigra.branch_upgrade (
    "ApplicationOrder" SERIAL,
    "Current" varchar(80) PRIMARY KEY,
    "Next" varchar(80) NULL,
    "UpgradeSql" text NULL,
    "CompletesMigration" varchar(80) NULL
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.views
  WHERE table_schema = 'xmigra' and table_name = 'last_applied_migrations'
) THEN
  CREATE VIEW xmigra.last_applied_migrations AS
  SELECT
    row_number() OVER (ORDER BY a."ApplicationOrder" DESC) AS "RevertOrder",
    a."Description"
  FROM
    xmigra.applied a
  WHERE
    a."ApplicationOrder" > COALESCE((
      SELECT ps."MigrationApplicationOrder"
      FROM xmigra.previous_states ps
      JOIN xmigra.applied a2 ON ps."ToRangeStartMigrationID" = a2."MigrationID"
      ORDER BY ps."Changed" DESC
      LIMIT 1
    ), 0);
END IF;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_27c1a7131d266eec6995d52deaec61d1();
DROP FUNCTION xmigra_27c1a7131d266eec6995d52deaec61d1();

CREATE TEMP TABLE temp$xmigra_migrations (
  "MigrationID"              varchar(80) NOT NULL,
  "ApplicationOrder"         int NOT NULL,
  "Description"              text NOT NULL,
  "Install"                  boolean DEFAULT FALSE NOT NULL
) ON COMMIT DROP;
INSERT INTO temp$xmigra_migrations ("MigrationID", "ApplicationOrder", "Description")
VALUES ('zY609VCdISMgyOE3e8UBhA==', 1, 'Add contacts table');

CREATE TEMP TABLE temp$xmigra_updated_indexes (
  "IndexID"    varchar(80) PRIMARY KEY
) ON COMMIT DROP;

CREATE OR REPLACE FUNCTION xmigra_8ec59513177251e855444533e8b8a134() RETURNS VOID AS $$
DECLARE
VersionBridge INT;
BEGIN
        
        
RAISE NOTICE 'Checking preceding migrations:';

IF NOT (EXISTS (
SELECT * FROM xmigra.branch_upgrade
WHERE "Next" = '4+IYUpGa6LzVwf96t5kAbw=='
LIMIT 1
))
THEN
  VersionBridge := (
    SELECT COALESCE(MAX("ApplicationOrder"), 0)
    FROM xmigra.applied
    WHERE "VersionBridgeMark"
  );
  
  IF EXISTS (
    SELECT * FROM xmigra.applied a
    WHERE a."ApplicationOrder" > VersionBridge
    AND a."MigrationID" NOT IN (
      SELECT m."MigrationID" FROM temp$xmigra_migrations m
    )
  ) THEN
    RAISE EXCEPTION 'Unknown in-branch migrations have been applied.';
  END IF;
END IF;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_8ec59513177251e855444533e8b8a134();
DROP FUNCTION xmigra_8ec59513177251e855444533e8b8a134();

CREATE OR REPLACE FUNCTION xmigra_c03c4b691d0d51a79515f30ec45172d9() RETURNS VOID AS $$
DECLARE
VersionBridge INT;
BEGIN
IF NOT (EXISTS (
SELECT * FROM xmigra.branch_upgrade
WHERE "Next" = '4+IYUpGa6LzVwf96t5kAbw=='
LIMIT 1
))
THEN
  RAISE NOTICE 'Checking migration chain continuity:';
  
  VersionBridge := (
    SELECT COALESCE(MAX(m."ApplicationOrder"), 0)
    FROM xmigra.applied a
    INNER JOIN temp$xmigra_migrations m
      ON a."MigrationID" = m."MigrationID"
    WHERE a."VersionBridgeMark"
  );
  
  IF EXISTS(
    SELECT *
    FROM xmigra.applied a
    INNER JOIN temp$xmigra_migrations m
      ON a."MigrationID" = m."MigrationID"
    INNER JOIN temp$xmigra_migrations p
      ON m."ApplicationOrder" - 1 = p."ApplicationOrder"
    WHERE p."ApplicationOrder" > VersionBridge
    AND p."MigrationID" NOT IN (
      SELECT a2."MigrationID" FROM xmigra.applied a2
    )
  ) THEN
    RAISE EXCEPTION 'Previously applied migrations interrupt the continuity of the migration chain.';
  END IF;
  
  RAISE NOTICE '    done';
END IF;

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_c03c4b691d0d51a79515f30ec45172d9();
DROP FUNCTION xmigra_c03c4b691d0d51a79515f30ec45172d9();

CREATE OR REPLACE FUNCTION xmigra_62b925090d8fb362c2f40545b3500d5e() RETURNS VOID AS $$
DECLARE
VersionBridge INT;
BEGIN
RAISE NOTICE 'Selecting migrations to apply:';

IF (EXISTS (
SELECT * FROM xmigra.branch_upgrade
WHERE "Next" = '4+IYUpGa6LzVwf96t5kAbw=='
LIMIT 1
))
THEN
  VersionBridge := (
    SELECT MAX(m."ApplicationOrder")
    FROM temp$xmigra_migrations m
    INNER JOIN xmigra.branch_upgrade bu
      ON m."MigrationID" = bu."CompletesMigration"
  );
  
  UPDATE temp$xmigra_migrations
  SET "Install" = TRUE
  WHERE "ApplicationOrder" > VersionBridge;
ELSE
  VersionBridge := (
    SELECT COALESCE(MAX(m."ApplicationOrder"), 0)
    FROM xmigra.applied a
    INNER JOIN temp$xmigra_migrations m
      ON a."MigrationID" = m."MigrationID"
      WHERE a."VersionBridgeMark"
  );
  
  UPDATE temp$xmigra_migrations
  SET "Install" = TRUE
  WHERE "MigrationID" NOT IN (
    SELECT a."MigrationID" FROM xmigra.applied a
  );
END IF;

INSERT INTO xmigra.previous_states (
  "Changed",
  "MigrationApplicationOrder",
  "FromMigrationID",
  "ToRangeStartMigrationID",
  "ToRangeEndMigrationID"
)
SELECT
  CURRENT_TIMESTAMP,
  -- Application order of last installed migration --
  COALESCE(
    (
      SELECT "ApplicationOrder" FROM xmigra.applied
      ORDER BY "ApplicationOrder" DESC
    ),
    0
  ),
  ( -- Last installed migration --
    SELECT "MigrationID" FROM xmigra.applied
    ORDER BY "ApplicationOrder" DESC
    LIMIT 1
  ),
  m."MigrationID",
  ( -- Last migration to install --
    SELECT "MigrationID" FROM temp$xmigra_migrations
    WHERE "Install"
    ORDER BY "ApplicationOrder" DESC
    LIMIT 1
  )
FROM temp$xmigra_migrations m
WHERE "Install"
ORDER BY "ApplicationOrder" ASC
LIMIT 1;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_62b925090d8fb362c2f40545b3500d5e();
DROP FUNCTION xmigra_62b925090d8fb362c2f40545b3500d5e();

CREATE OR REPLACE FUNCTION xmigra_5a0b251751c96fd90a0a802900123181() RETURNS VOID AS $$
BEGIN
RAISE NOTICE 'Checking for production status:';

IF EXISTS(
  SELECT * FROM temp$xmigra_migrations
  WHERE "MigrationID" = 'zY609VCdISMgyOE3e8UBhA=='
  AND "Install"
) THEN
  CREATE TABLE xmigra.development (
    info varchar(200) PRIMARY KEY
  );
END IF;

IF NOT EXISTS(
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' AND table_name = 'development'
) THEN
  RAISE EXCEPTION 'Development script cannot be applied to a production database.';
END IF;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_5a0b251751c96fd90a0a802900123181();
DROP FUNCTION xmigra_5a0b251751c96fd90a0a802900123181();

CREATE OR REPLACE FUNCTION xmigra_2c9a7f54f197f88d3e57e57a6720d224() RETURNS VOID AS $$
DECLARE
AccessObject RECORD;
BEGIN
RAISE NOTICE 'Removing data access artifacts:';

FOR AccessObject IN 
SELECT "name", "type" 
FROM xmigra.access_objects 
ORDER BY "order" DESC 
LOOP
  EXECUTE 'DROP ' || AccessObject."type" || ' ' || AccessObject."name" || ';';
END LOOP;

DELETE FROM xmigra.access_objects;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_2c9a7f54f197f88d3e57e57a6720d224();
DROP FUNCTION xmigra_2c9a7f54f197f88d3e57e57a6720d224();

CREATE OR REPLACE FUNCTION xmigra_049d62a2ab5a9f90467b6ba4cc951762() RETURNS VOID AS $$
DECLARE
IndexName varchar(150);
BEGIN
RAISE NOTICE 'Removing undesired indexes:';

FOR IndexName IN
SELECT xi."name"
FROM xmigra.indexes xi
WHERE xi."IndexID" NOT IN (
  SELECT "IndexID"
  FROM temp$xmigra_updated_indexes
)
LOOP
  EXECUTE 'DROP INDEX ' || IndexName || ';';
END LOOP;

DELETE FROM xmigra.indexes
WHERE "IndexID" NOT IN (
  SELECT ui."IndexID"
  FROM temp$xmigra_updated_indexes ui
);

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_049d62a2ab5a9f90467b6ba4cc951762();
DROP FUNCTION xmigra_049d62a2ab5a9f90467b6ba4cc951762();

CREATE OR REPLACE FUNCTION xmigra_e905f096177ce43b9f451e443cc3a53d() RETURNS VOID AS $$
DECLARE
UpgradeCommands text;
CompletedMigration RECORD;
BEGIN
IF (EXISTS (
SELECT * FROM xmigra.branch_upgrade
WHERE "Next" = '4+IYUpGa6LzVwf96t5kAbw=='
LIMIT 1
))
THEN
  RAISE NOTICE 'Migrating from previous schema branch:';
  
  FOR UpgradeCommands IN
  SELECT bu."UpgradeSql"
  FROM xmigra.branch_upgrade bu
  WHERE bu."Next" = '4+IYUpGa6LzVwf96t5kAbw=='
  ORDER BY bu."ApplicationOrder" ASC
  LOOP
    EXECUTE UpgradeCommads;
  END LOOP;

  SELECT "CompletesMigration" AS applied, "Current" AS old_branch
  INTO CompletedMigration
  FROM xmigra.branch_upgrade
  WHERE "Next" = '4+IYUpGa6LzVwf96t5kAbw==';
  
  DELETE FROM xmigra.applied WHERE "MigrationID" = CompletedMigration.applied;
  
  INSERT INTO xmigra.applied ("MigrationID", "VersionBridgeMark", "Description")
  VALUES (CompletedMigration.applied, TRUE, 'Branch upgrade from branch ' || CompletedMigration.old_branch || '.');
  
  RAISE NOTICE '    done';
END IF;

DELETE FROM xmigra.branch_upgrade;


END;
$$ LANGUAGE plpgsql;

SELECT xmigra_e905f096177ce43b9f451e443cc3a53d();
DROP FUNCTION xmigra_e905f096177ce43b9f451e443cc3a53d();

INSERT INTO xmigra.branch_upgrade ("Current") VALUES ('4+IYUpGa6LzVwf96t5kAbw==');

CREATE OR REPLACE FUNCTION xmigra_cd481ca3682de1496c62c7e0c508f718() RETURNS VOID AS $$
BEGIN
IF EXISTS (
  SELECT * FROM temp$xmigra_migrations
  WHERE "MigrationID" = 'zY609VCdISMgyOE3e8UBhA=='
  AND "Install"
) THEN
  RAISE NOTICE 'Applying "2016-01-03 create_contacts_table.yaml":';
  
  EXECUTE 'CREATE TABLE contacts (
id SERIAL PRIMARY KEY,
first_name VARCHAR(50),
last_name VARCHAR(50),
street VARCHAR(80),
street2 VARCHAR(50),
city VARCHAR(50),
state VARCHAR(10),
country VARCHAR(25) DEFAULT ''USA'',
postal_code VARCHAR(15),
company VARCHAR(80)
);
';
  
  INSERT INTO xmigra.applied ("MigrationID", "Description")
  VALUES ('zY609VCdISMgyOE3e8UBhA==', 'Add contacts table');
  
  RAISE NOTICE '    done';
END IF;

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_cd481ca3682de1496c62c7e0c508f718();
DROP FUNCTION xmigra_cd481ca3682de1496c62c7e0c508f718();

COMMIT;
```

The first part of the output is the [[script prefix given during setup|Tutorial: Setup]].  Following that is a warning comment because we generated the upgrade script in _development_ mode (the default) instead of [[production mode|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]].  Next comes a lot of set up, including the `f_raise`, `f_alert`, and `f_resolvename` functions used by some XMigra internals (PostgreSQL only) and the XMigra schema (`xmigra`) and tracking tables (`xmigra.applied`, `xmigra.previous_states`, `xmigra.access_objects`, `xmigra.indexes`, and `xmigra.branch_upgrade`) and the `xmigra.last_applied_migrations` view.

Finally, we get to the SQL provided in our migration starting with `CREATE OR REPLACE FUNCTION xmigra_cd481ca3682de1496c62c7e0c508f718()` -- a function used solely for this upgrade operation.  Why does XMigra write the upgrade in a function?  This technique is used for a PostgreSQL database because pgSQL does not have the conditional execution constructs needed to execute the migration _only if it has not yet been applied_.  This conditional execution is what gives XMigra upgrade scripts the property of idempotency -- the database will be in the same state if you run the script once or a hundred times.

## Moving On

We've added a migration that creates a table.  Now it's time to look at [[creating a production upgrade script|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]] or return to the [[Table of Contents|Tutorial]].

