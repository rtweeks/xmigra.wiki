This step assumes you've been through the tutorial up through [[modifying a declarative table|Tutorial: Change a Declarative Table]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Hitting the Big Time

Once our little information retention system starts to acquire both value to the company and a meaningfully large amount of personal data (or perhaps before, if we are farsighted) we will want to put some access controls on the data.  Data security is a critical issue for all production databases with valuable data and, in light of that truth, XMigra offers assistance assigning access permissions to database objects.

XMigra's approach to database permissions is object-based: The permissions file that lays out which permission grants XMigra scripts is organized at the top level by the objects on which permissions are granted.  The organizational hierarchy of the `permissions.yaml` file (located in the root directory of the XMigra schema project, the same folder containing `database.yaml`) is: object, subject, permission(s).  XMigra only `GRANT`s and does not `DENY` permissions and only `REVOKE`s permissions previously granted by a XMigra permission-granting script (or upgrade script, if permissions are included).

## Setting the Table

Role-based security is the industry best-practice, so let's set up a couple of roles to use.  XMigra doesn't make any special accommodation for roles, so we'll use a migration to establish our roles.  Assignment of users to roles is left to the operations team and is outside the scope managed by XMigra (once the roles are established).  Let's create the migration file:

```console
$ VISUAL=atom xmigra new create_security_roles
Warning: This command has extended the production migration chain.

Backing up your development database now may be advantageous in case you need
to accept migrations developed in parallel from upstream before merging your
work back to the mainline.

```

and set the contents to:

```yaml
# structure/2019-08-07 create_security_roles.yaml
---
starting from: 2019-08-07 orders-VKBY6Q764SLE.decl
sql: |
  CREATE ROLE clerk;
  CREATE ROLE manager;
description: "Add roles"
changes:
- public
- roles
- clerk
- manager
```

This will give us two roles with which to work: `clerk` and `manager`.

## Doling Out the Goods

XMigra tracks the permissions it grants in the `permissions.yaml` file in the same folder as the `database.yaml` file.  We're going to give the `clerk` role permission to `SELECT` from all the tables in the `public` schema and the `manager` role permission to `SELECT`, `INSERT`, `UPDATE`, or `DELETE` on those same tables.

```yaml
# permissions.yaml
ALL TABLES IN SCHEMA public:
  clerk: SELECT
  manager: [INSERT, SELECT, UPDATE, DELETE]
```

We can now generate a script that both grants these permissions and records that XMigra's permission system granted these:

```console
$ xmigra permissions
-- XMigra Tutorial Upgrade Script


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

-- ------------ SET UP XMIGRA PERMISSION TRACKING OBJECTS ------------ --

CREATE OR REPLACE FUNCTION xmigra_2ec7d09a071d44b3b68a8773f2e5538a() RETURNS VOID AS $$
BEGIN
RAISE NOTICE 'Setting up XMigra permission tracking:';

IF NOT EXISTS (
  SELECT * FROM information_schema.schemata
  WHERE schema_name = 'xmigra'
) THEN
  CREATE SCHEMA xmigra;
END IF;

IF NOT EXISTS (
  SELECT * FROM information_schema.tables
  WHERE table_schema = 'xmigra' AND table_name = 'revokable_permissions'
) THEN
  CREATE TABLE xmigra.revokable_permissions (
    permissions varchar(200) NOT NULL,
    "object" varchar(150) NOT NULL,
    "role" oid NOT NULL
  );
END IF;


END;
$$ LANGUAGE plpgsql;

SELECT xmigra_2ec7d09a071d44b3b68a8773f2e5538a();
DROP FUNCTION xmigra_2ec7d09a071d44b3b68a8773f2e5538a();
CREATE OR REPLACE FUNCTION xmigra.ip_prepare_revoke(varchar(200), varchar(150), varchar(80)) RETURNS VOID AS $$
BEGIN
  INSERT INTO xmigra.revokable_permissions (permissions, "object", "role")
  SELECT $1, $2, r.oid
  FROM pg_catalog.pg_roles r
  WHERE r.rolname = $3;
END;
$$ LANGUAGE plpgsql;

-- ------------- REVOKING PREVIOUSLY GRANTED PERMISSIONS ------------- --

CREATE OR REPLACE FUNCTION xmigra_62be95f1993d3352fa07c6d8d7439769() RETURNS VOID AS $$
DECLARE
PermissionGrant RECORD;
BEGIN
RAISE NOTICE 'Revoking previously granted permissions:';

FOR PermissionGrant IN
SELECT p.permissions, p."object", r.rolname AS "role"
FROM xmigra.revokable_permissions p
INNER JOIN pg_catalog.pg_roles r
  ON p."role" = r.oid
LOOP
  EXECUTE 'REVOKE ' || PermissionGrant.permissions || ' ON ' || PermissionGrant."object" || ' FROM ' || PermissionGrant."role";
END LOOP;

RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_62be95f1993d3352fa07c6d8d7439769();
DROP FUNCTION xmigra_62be95f1993d3352fa07c6d8d7439769();


-- ---------------------- GRANTING PERMISSIONS ----------------------- --

CREATE OR REPLACE FUNCTION xmigra_bc81e3091aebe561e2c4a591213cae20() RETURNS VOID AS $$
BEGIN
RAISE NOTICE 'Granting SELECT on ALL TABLES IN SCHEMA public to clerk:';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO clerk;
    PERFORM xmigra.ip_prepare_revoke('SELECT', 'ALL TABLES IN SCHEMA public', 'clerk');
RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_bc81e3091aebe561e2c4a591213cae20();
DROP FUNCTION xmigra_bc81e3091aebe561e2c4a591213cae20();

CREATE OR REPLACE FUNCTION xmigra_e225ac0af4d4c48219a6689ec63d8a88() RETURNS VOID AS $$
BEGIN
RAISE NOTICE 'Granting INSERT, SELECT, UPDATE, DELETE on ALL TABLES IN SCHEMA public to manager:';
GRANT INSERT, SELECT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO manager;
    PERFORM xmigra.ip_prepare_revoke('INSERT, SELECT, UPDATE, DELETE', 'ALL TABLES IN SCHEMA public', 'manager');
RAISE NOTICE '    done';

END;
$$ LANGUAGE plpgsql;

SELECT xmigra_e225ac0af4d4c48219a6689ec63d8a88();
DROP FUNCTION xmigra_e225ac0af4d4c48219a6689ec63d8a88();

COMMIT;
```

As with an upgrade script, there is setup code first, then the code that comes from `permissions.yaml`.  All of the permissions specified in that file are granted after the 

```sql
-- ---------------------- GRANTING PERMISSIONS ----------------------- --
```

line.  After each `GRANT` there is a call to `xmigra.ip_prepare_revoke`, a function that inserts a record into the `xmigra.revokable_permissions` table to indicate that the permission(s) can be revoked when the next XMigra permission-granting script runs.  These records, and the code in this script that applies them, prevent permissions from accumulating when they are removed from `permissions.yaml`.

## One Big Happy...Script

Because of XMigra's upgrade strategy of destroying and recreating access artifacts, all permissions on the old objects (views, user-defined functions, and stored procedures) are typically lost during each upgrade.  While it is possible to run the permission-granting script as a separate step of the upgrade or rollout process, XMigra also has a provision for applying the permissions _during_ the upgrade script itself.  Just pass the `--grants-included` flag when running `xmigra upgrade` to have all of the permission grants listed in `permissions.yaml` included in the upgrade script as part and parcel of the upgrade transaction.

XMigra doesn't mind if you mix and match grants included in an upgrade script and separate permission scripts -- when trying to get the permissions assigned _just right_, sometimes it is necessary to try a few different configurations, and why go through a full schema upgrade when all you want to change are the granted permissions?

## Permissions on Access Artifacts

As noted earlier, access artifacts are destroyed and recreated in each upgrade, essentially removing all grants from them each time.  In terms of applying SQL scripts to the database, the easiest way to address this "problem" is by adding `grants in upgrade: true` to the schema project's `database.yaml` file; compliance procedures may, however, require a separate script for permission grants.

## Subtleties

When permissions are granted, the object on which they are granted is specified in SQL syntax (possibly with YAML escaping) in the `permissions.yaml` file.  In our example, we assigned permissions on `ALL TABLES IN SCHEMA public` which, in PostgreSQL, is pretty self explanatory: all the tables in schema **public**.  A similar object in Microsoft SQL Server would be `SCHEMA::dbo`, which happens to be valid YAML.  Use YAML escaping (probably single or double quotes) as necessary if YAML special characters (like square brackets, double quotes, or a space after a colon) are necessary in the object name.

Another subtlety of permission granting is that XMigra stores a database-internal reference to the subject of the `GRANT` for future `REVOKE`s.  If the subject is renamed, XMigra will still revoke the permission, using the new name, when the next XMigra permission script is run.  If the grantee is deleted/dropped, XMigra will not attempt to revoke the permission when the next script is run.

Finally, it is important to note that permissions are applied after all migrations and access artifact manipulations occur, so that all the new objects are available.  This is particularly important in PostgreSQL, since `ALL TABLES IN SCHEMA x` only applies to tables and views that exist at the time of the statement; XMigra does not currently support `ALTER DEFAULT PRIVILEGES` through the `permissions.yaml` mechanism.

## Moving On

Having covered XMigra's support for managing permissions, it's time to move on to [[altering a view|Tutorial: Alter a View]] or head back to the [[Table of Contents|Tutorial]].
