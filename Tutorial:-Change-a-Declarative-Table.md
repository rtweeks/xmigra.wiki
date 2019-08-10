This step of the tutorial comes after we've [[made all of our tables declarative|Tutorial: Make an Existing Table Declarative]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Preparing

Declarative changes work best if you are working in a clean working tree or working copy.  Mistakes often create a need to roll back to the committed file contents.  If `git status` (or `svn status`) shows any files as modified, you may want to commit those changes to your repository before continuing.

## Making Changes

It's not particularly useful to have two files -- one declarative and one migration -- for a table, so where does the benefit of the declarative system come in?  Its value is in tracking the "current expected structure" (declarative) and helping to generate migrations.  It also provides the information necessary to statically cross-check code that accesses the database with the expected database structure if you want your build tools to do so.

When I gave the declarative for the orders table, I left out the date of the order.  Let's add that column and see what happens.  You'll need to modify the `structure/declarative/orders.yaml` file to add an entry for the `placed` column that looks like:

```yaml
- name: placed
  type: date
  nullable: false
```

Just add this to the existing list of columns -- it doesn't really matter where.

Now, we'll generate a migration to implement this change:

```console
$ EDITOR=cat xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-07 conversation_notes-SP6JJ2CX7UTR.decl
does: revision
of object: orders
to realize: "/MiVyLaPeGlS8+gvgQOMXw=="
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  index af81156..30ad4bc 100644
  --- a/database/structure/declarative/orders.yaml
  +++ b/database/structure/declarative/orders.yaml
  @@ -16,6 +16,10 @@ columns:
     nullable: false
     default: "''"
  +- name: placed
  +  type: date
  +  nullable: false
  +
   constraints:
     FK_orders_to_contacts:
       link to: contacts
sql: ALTER TABLE orders ADD COLUMN placed date NOT NULL;
implementation qualification: suggested command sequence
description: Declarative revision of orders
```

Let's reformat a little and accept the proposed SQL with this diff:

```udiff
    constraints:
      FK_orders_to_contacts:
        link to: contacts
-sql: ALTER TABLE orders ADD COLUMN placed date NOT NULL;
-implementation qualification: suggested command sequence
+sql: |
+  ALTER TABLE orders ADD COLUMN placed date NOT NULL;
 description: Declarative revision of orders
```
Now, test that all is good:

```console
$ xmigra upgrade >/dev/null && echo ok
ok
```

It doesn't really matter what change you make to a declarative file -- XMigra will want an implementing migration to memorialize that change in the migration chain.  The `!table` declarative schema supports automatic generation of suggested SQL for adding, removing and changing columns in and constraints on the named table, but there are (as of version 1.6) no checks that the table in the database matches the structure given in the declarative file.

## Cleaning Up Messes

On a bad day, you might get a programmer who forgets about declarative support and writes a raw migration to modify a table that is managed declaratively.  Because of the rules of migration immutability, we can't go back and "make it right;" what we can do is bring the declarative file in line with the current structure, then remove the SQL from the implementing migration (which should essentially be the same changes already applied through the raw migration(s)).

Let's imagine that our colleague Edwin (a randomly chosen name) was on call over the holiday and had to make a hotfix change to the order table so it can hold a shipping address.  He wasn't previously familiar with XMigra and just dug into the tutorial far enough to read about creating a new migration.  He ran:

```console
$ xmigra new add_shipping_address_to_orders
```

and put the following in the new migration:

```yaml
# structure/2019-08-07 add_shipping_address_to_orders.yaml
---
starting from: 2019-08-07 orders-2HTFT2GFOQEF.decl
sql: |
  ALTER TABLE orders ADD COLUMN shipping_address text;
description: Add shipping to orders
changes:
- public
- public.orders
- orders
```

He committed, merged and got this change out to customers (along with the modified code).  But the declarative for the orders table still says:

```yaml
# structure/declarative/orders.yaml
--- !table
columns:
- name: id
  type: SERIAL
  primary key: true

- name: contact_id
  type: integer
  nullable: false

- name: total
  type: decimal(16, 4)

- name: details
  type: text
  nullable: false
  default: "''"

- name: placed
  type: date
  nullable: false

constraints:
  FK_orders_to_contacts:
    link to: contacts
    columns:
      contact_id: id
```

and doesn't include the `shipping_address` column.  We can fix this by making the edit:

```yaml
--- !table
columns:
- name: id
  type: SERIAL
  primary key: true

- name: contact_id
  type: integer
  nullable: false

- name: total
  type: decimal(16, 4)

- name: details
  type: text
  nullable: false
  default: "''"

- name: placed
  type: date
  nullable: false

- name: shipping_address
  type: text

constraints:
  FK_orders_to_contacts:
    link to: contacts
    columns:
      contact_id: id
```

and generating the "implementing migration":

```console
$ EDITOR=cat xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-07 add_shipping_address_to_orders
does: revision
of object: orders
to realize: AG3YKyEkasKdVbXawWN53Q==
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  index 30ad4bc..ded4f51 100644
  --- a/database/structure/declarative/orders.yaml
  +++ b/database/structure/declarative/orders.yaml
  @@ -20,6 +20,9 @@ columns:
     type: date
     nullable: false
  +- name: shipping_address
  +  type: text
  +
   constraints:
     FK_orders_to_contacts:
       link to: contacts
sql: ALTER TABLE orders ADD COLUMN shipping_address text;
implementation qualification: suggested command sequence
description: Declarative revision of orders
```

We want to set the `sql` section to an empty string (because Edwin already made the change with his migration), remove the `implementation qualification` and, while we're at it, adjust the description, like this:

```udiff
      FK_orders_to_contacts:
        link to: contacts
-sql: ALTER TABLE orders ADD COLUMN shipping_address text;
-implementation qualification: suggested command sequence
-description: Declarative revision of orders
+sql: ""
+description: Resynchronize the declarative for orders
```

That will fix up the state of the orders declarative, and we can commit our changes.  If we were statically checking the database access code against the declarative files, Edwin would have had a much harder time getting us into this mess.

Don't forget to commit this to your repository.

## Filing a Table in the Bit Bucket

When you are done with a table, you can implement its deletion from the system by deleting the declarative and creating an implementing migration.  We've been told that keeping orders in the database is just not useful (hah!), so let's drop that table.  To keep tab-completion working on your command line, I recommend issuing the commands on a single line:

```console
$ rm structure/declarative/orders.yaml && xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-07 orders-TCDRLDRJ73EA.decl
does: destruction
of object: orders
to realize: DELETED
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  deleted file mode 100644
  index ded4f51..0000000
  --- a/database/structure/declarative/orders.yaml
  +++ /dev/null
  @@ -1,30 +0,0 @@
  ---- !table
  -columns:
  -- name: id
  -  type: SERIAL
  -  primary key: true
  -
  -- name: contact_id
  -  type: integer
  -  nullable: false
  -
  -- name: total
  -  type: decimal(16, 4)
  -
  -- name: details
  -  type: text
  -  nullable: false
  -  default: "''"
  -
  -- name: placed
  -  type: date
  -  nullable: false
  -
  -- name: shipping_address
  -  type: text
  -
  -constraints:
  -  FK_orders_to_contacts:
  -    link to: contacts
  -    columns:
  -      contact_id: id
sql: DROP TABLE orders;
implementation qualification: suggested command sequence
description: Declarative destruction of orders
```

Does it surprise you that XMigra is still only willing to _suggest_ `DROP TABLE orders;` as the right SQL for this?  Maybe you want a migration that `does: destruction` by moving the table to another database or dumping it to a flat file.  XMigra doesn't want to take the blame for getting that wrong.  As usual, we need to remove the `implementation qualification` line to make the migration functional.

## Moving On

We've seen a couple ways we can use XMigra's declarative system to generate migrations for modifying the database.  Our next area of exploration is [[permissions management|Tutorial: Assign Permissions]] or you can return to the [[Table of Contents|Tutorial]].
