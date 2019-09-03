This step assumes you've been following the tutorial up through [[dealing with branched changes in the "indexes" directory|Tutorial: Changes in the "indexes" Directory (Branched)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Show Me the Money

Now seeing this contact management and order processing system is such valuable intellectual property, Precision Doodads feels compelled to roll it out as a product.  The current system, even with its known shortcomings, will release as version 1.0 and Rachel's team will be handling patches for version 1.0 as Michael's team starts work on version 2.0.

The main shortcoming attributed to version 1.0 is the lack of line item tracking. Additionally, there is no easy way to tell if an order is complete and ready to be processed. Rachel's team will add these functionalities.

Version 2.0 is going to significantly extend the system for tracking orders.  An order ID is used to identify the `orders` record -- which will also contain line item information -- while the customer is organizing the order, but the order isn't _placed_ until all the details are gathered into a record in the `placed_orders` table; such records can be "superseded" by other records in the `placed_orders` with the same `order_id` and higher `fulfillment_id` values if the customer makes a change to the order. This will be possible through the use of PostgreSQL's `jsonb` data type, so the placed order record can actually contain the whole record.  Line item tracking will also be incorporated, and line items included in the `placed_orders` table record, once the functionality is implemented in version 1.x.

## The Game Plan

Precision Doodads is committed to getting v1.0 of Precision Order Fulfillment out to customers ASAP in all cases, while internally they'll be rolling out v1.1 as soon as it's ready. To get feedback from real-life users, Michael's team has lobbied for and obtained agreement to roll out to "test drivers" early...before v1.1 is available; this provides a large challenge to using XMigra for database schema management: the database for Precision Order Fulfillment v1.0 must be upgradable to either v1.1 _or_ v2.0, and eventually v1.1 must also be upgradable to v2.0, but v2.0 development cannot wait for v1.1's database schema to settle out (gotta keep those developers busy!), so the production migration chain is going to bifurcate.

XMigra supports this release strategy through the _branch upgrade_ feature. Adding a `structure/branch-upgrade.yaml` file to the version 1 branch allows specifying SQL to "cut across" from the version 1 migration chain to a specific point in the migration chain of version 2.

To support this development model, our teams are going to abandon the `master` branch in favor of `ver/M.x` (where M is a decimal number). This will allow the teams to maintain v1.x and v2.x as separate codebases and also be flexible enough to support v3.x when it comes along.

```console
$ git tag v1.0 master
$ git branch ver/1.x master
$ git branch ver/2.x master
```

## Leading Off, Rachel's Team (Version 1.1)

For the sake of sanity, before we have Michael's team start version 2, we'll look at how Rachel's team starts their branch for version 1.1.

```console
$ git checkout ver/1.x
Switched to branch 'ver/1.x'
```

Hearkening back to [[the first production script we generated|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]], Rachel's team needs their "version" branch to serve as the master branch. They need to change the `.gitattributes` file as if they did the following:

```console
$ patch -p2 <<END_PATCH
diff --git a/database/.gitattributes b/database/.gitattributes
index 4f977b7..df9b62c 100644
--- a/database/.gitattributes
+++ b/database/.gitattributes
@@ -1 +1 @@
-database.yaml xmigra-master=.#master
+database.yaml xmigra-master=.#ver/1.x
END_PATCH
patching file .gitattributes
$ git add .gitattributes
$ git commit -m "Create version branch for 1.x"
[ver/1.x e48a279] Create version branch for 1.x
 1 file changed, 1 insertion(+), 1 deletion(-)
```

As stated in that page **do not use this attribute value in a real project!** Reference a proper branch at a proper centralized repository URI, or you will defeat the utility of XMigra's Git integration.

## Off to the Races

Michael's team has to do basically the same initial operation as Rachel's team, only for ver/2.x:

```console
$ git checkout ver/2.x
Switched to branch 'ver/2.x'
$ patch -p2 <<END_PATCH
diff --git a/database/.gitattributes b/database/.gitattributes
index 4f977b7..df9b62c 100644
--- a/database/.gitattributes
+++ b/database/.gitattributes
@@ -1 +1 @@
-database.yaml xmigra-master=.#master
+database.yaml xmigra-master=.#ver/2.x
END_PATCH
patching file .gitattributes
$ git add .gitattributes
$ git commit -m "Create version branch for 2.x"
[ver/2.x 89ba3d1] Create version branch for 2.x
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Same warning: **do not use this attribute value in a real project!**  See the warning earlier on this page or the one on the [[production script introduction page|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]].

Michael's team needs to add the `placed_orders` table, so they create a new declarative table file with these contents:
```yaml
# structure/declarative/placed_orders.yaml
--- !table
columns:
- name: fulfillment_id
  type: SERIAL
  primary key: true

- name: order_id
  type: integer
  nullable: false

- name: when_placed
  type: timestamp
  nullable: false
  default: CURRENT_TIMESTAMP

- name: details
  type: jsonb
  nullable: false

constraints:
  FK_placed_orders_to_orders:
    link to: orders
    columns:
      order_id: id
```

Because their usage will require lookup of a `placed_orders` record from an `orders` record ID on a regular basis, the team also adds an index on that column:
```console
$ xmigra new --index placed_orders_order_id
$ patch indexes/placed_orders_order_id.yaml <<END_OF_PATCH
4c4
<   ON <<<table>>> (<<<columns>>>);
---
>   ON placed_orders (order_id, fulfillment_id DESC);
END_OF_PATCH
```

They also need a migration to implement the table creation:
```console
$ EDITOR=cat xmigra impdecl structure/declarative/placed_orders.yaml
---
starting from: 2017-02-27 contact_tags-SP6JJ2CX7UTR.decl
does: creation
of object: placed_orders
to realize: "+LyuYuNQdg3nPLMI5LMLEg=="
delta: |-
  +--- !table
  +columns:
  +- name: fulfillment_id
  +  type: SERIAL
  +  primary key: true
  +
  +- name: order_id
  +  type: integer
  +  nullable: false
  +
  +- name: when_placed
  +  type: timestamp
  +  nullable: false
  +  default: CURRENT_TIMESTAMP
  +
  +- name: details
  +  type: jsonb
  +  nullable: false
  +
  +constraints:
  +  FK_placed_orders_to_orders:
  +    link to: orders
  +    columns:
  +      order_id: id
sql: |-
  CREATE TABLE placed_orders (
    fulfillment_id SERIAL,
    order_id integer NOT NULL,
    when_placed timestamp CONSTRAINT DF_when_placed DEFAULT CURRENT_TIMESTAMP NOT NULL,
    details jsonb NOT NULL,
    CONSTRAINT PK_placed_orders PRIMARY KEY (fulfillment_id),
    CONSTRAINT FK_placed_orders_to_orders FOREIGN KEY (order_id)
      REFERENCES orders (id)
  );
implementation qualification: suggested command sequence
description: Declarative creation of placed_orders
$ patch "structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml" <<END_OF_PATCH
41d40
< implementation qualification: suggested command sequence
END_OF_PATCH
$ git add structure/declarative/placed_orders.yaml \
    indexes/placed_orders_order_id.yaml \
    structure/head.yaml \
    structure/2019-08-16\ placed_orders-NHEJVAMRJKQC.decl.yaml
$ git commit -m 'Add `placed_orders` table'
[ver/2.x bb5cd74] Add `placed_orders` table
 4 files changed, 70 insertions(+), 1 deletions(-)
 create mode 100644 database/indexes/placed_orders_order_id.yaml
 create mode 100644 database/structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml
 create mode 100644 database/structure/declarative/placed_orders.yaml
$ git tag v2.0
```

With the new table in place, Michael's team begins work on modifying the application code so management and fulfillment of completed orders is now based on the `placed_orders` table.

## Version 1.1 -- To Place or Not To Place

While the biggest shortcoming of version 1.0 is lack of line items for orders, the most critical need in order to get the product out the door is tracking of whether an order has been placed. Previously, we restricted the `placed` column of `orders` to not allow `NULL`, but now Rachel's team will allow that value for orders not yet complete (i.e. placed).  The team does it through the declarative system:

```console
$ git checkout ver/1.x
$ patch -p2 <<END_PATCH
diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
index ded4f51..bf26566 100644
--- a/database/structure/declarative/orders.yaml
+++ b/database/structure/declarative/orders.yaml
@@ -18,7 +18,7 @@ columns:

 - name: placed
   type: date
-  nullable: false
+  nullable: true

 - name: shipping_address
   type: text
END_PATCH
$ git add structure/declarative/orders.yaml
$ EDITOR=cat xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl
does: revision
of object: orders
to realize: LguCtKejsekDgl/d7G9mYA==
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  index ded4f51..bf26566 100644
  --- a/database/structure/declarative/orders.yaml
  +++ b/database/structure/declarative/orders.yaml
  @@ -18,7 +18,7 @@ columns:
   - name: placed
     type: date
  -  nullable: false
  +  nullable: true
   - name: shipping_address
     type: text
sql: ALTER TABLE orders ALTER COLUMN placed DROP NOT NULL;
implementation qualification: suggested command sequence
description: Declarative revision of orders
$ patch structure/2019-08-16\ orders-GZBN3U3UZJJO.decl.yaml <<END_PATCH
19d18
< implementation qualification: suggested command sequence
END_PATCH
patching file 'structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml'
$ git add structure/head.yaml \
    structure/2019-08-16\ orders-GZBN3U3UZJJO.decl.yaml
$ git commit -m "Allow 'unplaced' orders with NULL `placed` field"
bash: placed: command not found
[ver/1.x 58b6fcb] Allow 'unplaced' orders with NULL  field
 3 files changed, 21 insertions(+), 2 deletions(-)
 create mode 100644 database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml
```

Now, of course, the application needs some modification to allow orders to be started and retrieved without having been placed, and Rachel's team works on that before moving on to the next big database issue: line items.  After working out the code for unplaced orders (which we won't be covering), Rachel tags version 1.1:

```console
$ git tag v1.1
```

## Version 1.2 -- All Your Items Are Belong To Us

To implement line items, the team needs to add the new `order_lines` table:

```yaml
# structure/declarative/order_lines.yaml
--- !table
columns:
- name: id
  type: BIGSERIAL
  primary key: true

- name: order_id
  type: integer
  nullable: false

- name: description
  type: varchar(120)
  nullable: false

- name: quantity
  type: float
  nullable: false
  default: 1

- name: unit_price
  type: numeric(12, 4)
  nullable: false

constraints:
  FK_order_lines_to_orders:
    link to: orders
    columns:
      order_id: id
    on delete: cascade
    on update: cascade
```

and then they implement its creation:

```console
$ git add structure/declarative/order_lines.yaml
$ EDITOR=cat xmigra impdecl structure/declarative/order_lines.yaml
---
starting from: 2019-08-16 orders-GZBN3U3UZJJO.decl
does: creation
of object: order_lines
to realize: ysnxHX47X8t/8sN+mgGQ1A==
delta: |-
  +--- !table
  +columns:
  +- name: id
  +  type: BIGSERIAL
  +  primary key: true
  +
  +- name: order_id
  +  type: integer
  +  nullable: false
  +
  +- name: description
  +  type: varchar(120)
  +  nullable: false
  +
  +- name: quantity
  +  type: float
  +  nullable: false
  +  default: 1
  +
  +- name: unit_price
  +  type: numeric(12, 4)
  +  nullable: false
  +
  +constraints:
  +  FK_order_lines_to_orders:
  +    link to: orders
  +    columns:
  +      order_id: id
  +    on delete: cascade
  +    on update: cascade
sql: |-
  CREATE TABLE order_lines (
    id BIGSERIAL,
    order_id integer NOT NULL,
    description varchar(120) NOT NULL,
    quantity float CONSTRAINT DF_quantity DEFAULT 1 NOT NULL,
    unit_price numeric(12, 4) NOT NULL,
    CONSTRAINT PK_order_lines PRIMARY KEY (id),
    CONSTRAINT FK_order_lines_to_orders FOREIGN KEY (order_id)
      REFERENCES orders (id)
      ON UPDATE CASCADE
      ON DELETE CASCADE
  );
implementation qualification: suggested command sequence
description: Declarative creation of order_lines
$ patch structure/2019-08-17\ order_lines-7YXNZJCUN2XI.decl.yaml <<END_PATCH
50d49
< implementation qualification: suggested command sequence
END_PATCH
patching file 'structure/2019-08-17 order_lines-7YXNZJCUN2XI.decl.yaml'
$ git add structure/head.yaml \
    structure/2019-08-17\ order_lines-7YXNZJCUN2XI.decl.yaml
$ git commit -m "Add table for line items"
```

Now since there are line items, it's somewhat questionable to store a `total` in the `orders` table -- perhaps one gets changed in a desperate situation and the other not equivalently updated; who knows how the code might react to that situation.  So Rachel's team removes the `total` column from `orders`:

```console
$ patch -p2 <<END_OF_PATCH
diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
index bf26566..b8eaf41 100644
--- a/database/structure/declarative/orders.yaml
+++ b/database/structure/declarative/orders.yaml
@@ -8,9 +8,6 @@ columns:
   type: integer
   nullable: false

-- name: total
-  type: decimal(16, 4)
-
 - name: details
   type: text
   nullable: false
END_OF_PATCH
patching file structure/declarative/orders.yaml
$ git add structure/declarative/orders.yaml
$ EDITOR=cat xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-17 order_lines-7YXNZJCUN2XI.decl
does: revision
of object: orders
to realize: STytgfH+Q3Bbg70x8+t1DA==
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  index bf26566..b8eaf41 100644
  --- a/database/structure/declarative/orders.yaml
  +++ b/database/structure/declarative/orders.yaml
  @@ -8,9 +8,6 @@ columns:
     type: integer
     nullable: false
  -- name: total
  -  type: decimal(16, 4)
  -
   - name: details
     type: text
     nullable: false
sql: ALTER TABLE orders DROP COLUMN total;
implementation qualification: suggested command sequence
description: Declarative revision of orders
$ patch structure/2019-08-17\ orders-6SKSN7N64NZR.decl.yaml <<END_PATCH
21d20
< implementation qualification: suggested command sequence
END_PATCH
patching file 'structure/2019-08-17 orders-6SKSN7N64NZR.decl.yaml'
$ git add structure/head.yaml \
    structure/2019-08-17\ orders-6SKSN7N64NZR.decl.yaml
$ git commit -m "Remove total from orders (now use sum of line items)"
[ver/1.x b3db316] Remove total from orders (now use sum of line items)
 3 files changed, 22 insertions(+), 4 deletions(-)
 create mode 100644 database/structure/2019-08-17 orders-6SKSN7N64NZR.decl.yaml
```

Rachel's team also knows that the line items will need to be looked up by their corresponding order, especially now to gather the total of the order, so they create a new index:

```console
$ EDITOR=cat xmigra new --index order_lines_order_id
---
sql: |
  CREATE INDEX order_lines_order_id
  ON <<<table>>> (<<<columns>>>);
$ patch indexes/order_lines_order_id.yaml <<END_PATCH
4c4
<   ON <<<table>>> (<<<columns>>>);
---
>   ON order_lines (order_id);
END_PATCH
patching file indexes/order_lines_order_id.yaml
$ git add indexes/order_lines_order_id.yaml
$ git commit -m "Index order lines by order ID
[ver/1.x dfd7ae1] Index order lines by order ID
 1 file changed, 4 insertions(+)
 create mode 100644 database/indexes/order_lines_order_id.yaml
```

After more coding, Rachel's team tags this as version 1.2:

```console
$ git tag v1.2
```

## Introducing Version 2.1

We're back to Michael's team.  While they were modifying the placed-order processing, they made sure to handle placed orders that have either a `total` or an array of `line_items` in the `details`, even though their system only to this point creates the former.  Now that Rachel's team has implemented line items in orders, Michael's team is going to steal mercilessly from their work.

```console
$ git checkout ver/2.x # if they weren't here already
Switched to branch 'ver/2.x'
$ git merge v1.2
Auto-merging database/structure/head.yaml
CONFLICT (content): Merge conflict in database/structure/head.yaml
Auto-merging database/.gitattributes
CONFLICT (content): Merge conflict in database/.gitattributes
Automatic merge failed; fix conflicts and then commit the result.
```

Looking at the `.gitattributes` conflict, Michael's team sees they don't want that change at all:

```console
$ git diff .gitattributes
diff --cc database/.gitattributes
index e2ac2b4,df9b62c..0000000
--- a/database/.gitattributes
+++ b/database/.gitattributes
@@@ -1,1 -1,1 +1,5 @@@
++<<<<<<< HEAD
 +database.yaml xmigra-master=.#ver/2.x
++=======
+ database.yaml xmigra-master=.#ver/1.x
++>>>>>>> v1.2
$ git checkout --ours -- .gitattributes && git add .gitattributes
```

And of course, with `structure/head.yaml` being conflicted, they want to do an [[unbranch operation|Tutorial: Changes in the "structure" Directory (Branched)]]:

```console
$ xmigra unbranch
```

This fixes the conflict, but leaves an unstaged change in one of the _declarative implementation_ migrations -- let's look at the change:

```diff
diff --git a/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml b/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml
index f519440..f734bb8 100644
--- a/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml
+++ b/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml
@@ -1,5 +1,5 @@
 ---
-starting from: 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl
+starting from: 2019-08-16 placed_orders-NHEJVAMRJKQC.decl
 does: revision
 of object: orders
 to realize: LguCtKejsekDgl/d7G9mYA==
```

We can see this change puts the edit to the `orders` table _after_ the version 2.0 change introducing `placed_orders`.

Micheal's team stages this change and commits the merge:

```console
$ git add "structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml"
$ git commit -m "Merging version 1.2 changes"
[ver/2.x 37df98a] Merging version 1.2 changes
```

If this were a real situation, Michael's team would also have had code conflicts to resolve between the versions -- the merge would have been much messier.  We'll pretend they managed that magically and can now tag and release version 2.1:

```console
$ git tag v2.1
```

## What About Those Poor Version 1.2 Customers?

Rachel's and Michael's teams now have divergent migration chains. `xmigra unbranch` helped Michael's team incorporate the database changes from Rachel's team, but these migration chains are out in production -- what can they do to bring customers on version 1.2 up to version 2.1?  If we just try to run the upgrade from version 2.1, we won't get very far:

```console
$ createdb xmigra-tutorial
$ git checkout ver/1.x
Switched to branch 'ver/1.x'
$ xmigra upgrade --production | psql xmigra-tutorial
...
COMMIT
$ git checkout ver/2.x
Switched to branch 'ver/2.x'
$ xmigra upgrade --production | psql xmigra-tutorial
BEGIN
CREATE FUNCTION
 enable_plpgsql
----------------

(1 row)

DROP FUNCTION
CREATE FUNCTION
CREATE FUNCTION
CREATE FUNCTION
 case
------

(1 row)

CREATE FUNCTION
NOTICE:  Ensuring version tables:
NOTICE:      done
 xmigra_27c1a7131d266eec6995d52deaec61d1
-----------------------------------------

(1 row)

DROP FUNCTION
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
CREATE FUNCTION
ERROR:  Existing database is from a different (and non-upgradable) branch.
ERROR:  current transaction is aborted, commands ignored until end of transaction block
ERROR:  current transaction is aborted, commands ignored until end of transaction block
ERROR:  current transaction is aborted, commands ignored until end of transaction block
...
ROLLBACK
$ git checkout ver/1.x
```

This is where XMigra's _branch upgrade_ facility comes into play.  Rachel's team can create an file giving the SQL needed to upgrade a version 1.2 database into a version 2.1 database; this file is called `structure/branch-upgrade.yaml`, and Rachel's team's might look like this:

```yaml
# structure/branch-upgrade.yaml
---
starting from: 2019-08-17 orders-6SKSN7N64NZR.decl
resulting branch: ".#ver/2.x"
completes migration to: 2019-08-17 orders-6SKSN7N64NZR.decl
sql: |
  CREATE TABLE placed_orders (
    fulfillment_id SERIAL,
    order_id integer NOT NULL,
    when_placed timestamp CONSTRAINT DF_when_placed DEFAULT CURRENT_TIMESTAMP NOT NULL,
    details jsonb NOT NULL,
    CONSTRAINT PK_placed_orders PRIMARY KEY (fulfillment_id),
    CONSTRAINT FK_placed_orders_to_orders FOREIGN KEY (order_id)
      REFERENCES orders (id)
  );
  
  INSERT INTO placed_orders (order_id, when_placed, details)
  SELECT o.id
  , o.placed
  , json_agg(
    json_build_object(
      'contact_id', o.contact_id,
      'contact', json_build_object(
        'first_name', c.first_name,
        'last_name', c.last_name,
        'phone', c.phone,
        'email', c.email
      ),
      'line_items', (
        SELECT json_agg(
          json_build_object(
            'description', li.description,
            'quantity', li.quantity,
            'unit_price', li.unit_price
          )
        )
        FROM order_lines li
        WHERE li.order_id = o.id
      ),
      'details', o.details,
      'shipping_address', o.shipping_address
    ))::jsonb as details
  FROM orders o
  JOIN contacts c
    ON o.contact_id = c.id
  WHERE placed IS NOT NULL
  GROUP BY o.id, o.placed;
```

Let's look at the parts of this file.

First, we have `starting from`, just like a migration file.  This value indicates the point _in the current version branch_ from which the upgrade is valid; if additional migrations are added, this branch upgrade is no longer guaranteed to work and would need to be updated to, at least, change this value.

Second, we have the `resulting branch` and `completes migration to` values.  These values refer to the migration chain _on the other side_ of the branch upgrade -- they specify the version branch and point in the migration chain the database will have effectively achieved once the `sql` is applied. Because Michael's team _just_ merged the work from Rachel's team, the `completes migration to` has the same value for both version branches of the migration chain. Rachel's team got the value for `resulting branch` with the following commands:

```console
$ git checkout ver/2.x
Switched to branch 'ver/2.x'
$ xmigra branchid
.#ver/2.x
$ git checkout ver/1.x
Switched to branch 'ver/1.x'
```

Finally, the `sql` value is just like an that of a `sql` entry in a migration file: it gives the SQL to be executed in the database. In our case, it creates a `placed_orders` record for each `order` with a non-NULL `placed` value. The SQL here does two jobs:
* Add the missing `placed_orders` table
* Create `placed_orders` records for all `orders` that have already been placed

XMigra makes a couple tools available that Rachel's team can use to explore the differences between the version 1.2 and 2.1 database schemas. The easiest to use is `git diff`:

```console
$ git diff -R v2.1 -- structure/
diff --git b/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml a/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml
index f519440..f734bb8 100644
--- b/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml	
+++ a/database/structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml	
@@ -1,5 +1,5 @@
 ---
-starting from: 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl
+starting from: 2019-08-16 placed_orders-NHEJVAMRJKQC.decl
 does: revision
 of object: orders
 to realize: LguCtKejsekDgl/d7G9mYA==
diff --git b/database/structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml a/database/structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml
new file mode 100644
index 0000000..6d197c4
--- /dev/null
+++ a/database/structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml
@@ -0,0 +1,41 @@
+---
+starting from: 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl
+does: creation
+of object: placed_orders
+to realize: "+LyuYuNQdg3nPLMI5LMLEg=="
+delta: |-
+  +--- !table
+  +columns:
+  +- name: fulfillment_id
+  +  type: SERIAL
+  +  primary key: true
+  +
+  +- name: order_id
+  +  type: integer
+  +  nullable: false
+  +
+  +- name: when_placed
+  +  type: timestamp
+  +  nullable: false
+  +  default: CURRENT_TIMESTAMP
+  +
+  +- name: details
+  +  type: jsonb
+  +  nullable: false
+  +
+  +constraints:
+  +  FK_placed_orders_to_orders:
+  +    link to: orders
+  +    columns:
+  +      order_id: id
+sql: |-
+  CREATE TABLE placed_orders (
+    fulfillment_id SERIAL,
+    order_id integer NOT NULL,
+    when_placed timestamp CONSTRAINT DF_when_placed DEFAULT CURRENT_TIMESTAMP NOT NULL,
+    details jsonb NOT NULL,
+    CONSTRAINT PK_placed_orders PRIMARY KEY (fulfillment_id),
+    CONSTRAINT FK_placed_orders_to_orders FOREIGN KEY (order_id)
+      REFERENCES orders (id)
+  );
+description: Declarative creation of placed_orders
diff --git b/database/structure/declarative/placed_orders.yaml a/database/structure/declarative/placed_orders.yaml
new file mode 100644
index 0000000..0499a7d
--- /dev/null
+++ a/database/structure/declarative/placed_orders.yaml
@@ -0,0 +1,24 @@
+--- !table
+columns:
+- name: fulfillment_id
+  type: SERIAL
+  primary key: true
+
+- name: order_id
+  type: integer
+  nullable: false
+
+- name: when_placed
+  type: timestamp
+  nullable: false
+  default: CURRENT_TIMESTAMP
+
+- name: details
+  type: jsonb
+  nullable: false
+
+constraints:
+  FK_placed_orders_to_orders:
+    link to: orders
+    columns:
+      order_id: id
```

From this, Rachel and her team can see that version 2.1 requires a new table: `placed_orders`. It not only gives the SQL needed for the upgrade (although that will not necessarily be so for every case), it also gives the expected structure because Michael's team was good about keeping the declarative structure correct. This is how the table creation SQL in `structure/branch-upgrade.yaml` was obtained. If the history of `placed_orders` were more complicated, the [[`xmigra history` command|Tutorial: Reviewing Structural Change History]] could be helpful, though it might suggest a Byzantine sequence of SQL commands to create the proper table. Here's how that command looks in this case:

```console
$ git checkout v2.1
Note: checking out 'v2.1'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at 37df98a Merging version 1.2 changes
$ xmigra history placed_orders
-- 2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml
CREATE TABLE placed_orders (
  fulfillment_id SERIAL,
  order_id integer NOT NULL,
  when_placed timestamp CONSTRAINT DF_when_placed DEFAULT CURRENT_TIMESTAMP NOT NULL,
  details jsonb NOT NULL,
  CONSTRAINT PK_placed_orders PRIMARY KEY (fulfillment_id),
  CONSTRAINT FK_placed_orders_to_orders FOREIGN KEY (order_id)
    REFERENCES orders (id)
);
$ git checkout ver/1.x
Previous HEAD position was 37df98a Merging version 1.2 changes
Switched to branch 'ver/1.x'
```

The version 1.x team sees a tweak to the `starting from` in `structure/2019-08-16 orders-GZBN3U3UZJJO.decl.yaml`, but the real meat of the change is in `structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml`; that file contains the SQL Rachel's team needs to set up the new table; the contents can be more easily accessed with:

```console
$ git show "v2.1:./structure/2019-08-16 placed_orders-NHEJVAMRJKQC.decl.yaml" | cat
---
starting from: 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl
does: creation
of object: placed_orders
to realize: "+LyuYuNQdg3nPLMI5LMLEg=="
delta: |-
  +--- !table
  +columns:
  +- name: fulfillment_id
  +  type: SERIAL
  +  primary key: true
  +
  +- name: order_id
  +  type: integer
  +  nullable: false
  +
  +- name: when_placed
  +  type: timestamp
  +  nullable: false
  +  default: CURRENT_TIMESTAMP
  +
  +- name: details
  +  type: jsonb
  +  nullable: false
  +
  +constraints:
  +  FK_placed_orders_to_orders:
  +    link to: orders
  +    columns:
  +      order_id: id
sql: |-
  CREATE TABLE placed_orders (
    fulfillment_id SERIAL,
    order_id integer NOT NULL,
    when_placed timestamp CONSTRAINT DF_when_placed DEFAULT CURRENT_TIMESTAMP NOT NULL,
    details jsonb NOT NULL,
    CONSTRAINT PK_placed_orders PRIMARY KEY (fulfillment_id),
    CONSTRAINT FK_placed_orders_to_orders FOREIGN KEY (order_id)
      REFERENCES orders (id)
  );
description: Declarative creation of placed_orders
```

A possible improvement would be to ask Michael's team to dump the SQL for creating this table, which would be a much more concise creation script if the table had gone through several migrations by Michael's team.  Michael or a teammate can accomplish this (though the command here will fail if you've been following along) with:

```console
$ pg_dump xmigra-tutorial -t placed_orders --schema-only --no-owner --no-privileges
...
```

In our case, this creates significantly more complicated SQL than lifting the original definition from Michael's team's work, but that may not always be the case.

One big difference between the `sql` in `structure/branch-upgrade.yaml` and the ones found in migration files is time of execution: it is _not_ executed during the upgrade transaction, but instead during the upgrade transaction for a version 2.1 (or anything higher in the 2.x version branch) schema upgrade.  Until then, this SQL is stored in the database. This is why the version 1.x team doesn't need to worry about the new index Michael's team created for this table: the version 2.1+ upgrade script that carries out the branch upgrade will also establish that index.

Rachel's team will need to release this update as Version 1.3 (which may be billed by Precision Doodads as a preparatory release for upgrading to Version 2.1).

```console
$ git add structure/branch-upgrade.yaml
$ git commit -m "Prepare upgrade path to v2.1+"
[ver/1.x 86c4559] Prepare upgrade path to v2.1+
 1 file changed, 46 insertions(+)
 create mode 100644 database/structure/branch-upgrade.yaml
$ git tag v1.3
$ xmigra upgrade | psql xmigra-tutorial
...
COMMIT
```

To really see this in action, we'll have to insert some records into the version 1.3 database, then apply the upgrade to version 2.1.

```sql
-- Contacts
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Leora', 'Madoc-Jones', '151 Ilene Trail', 'Corona', 'CA', '92878', '951-595-4017', 'lmadocjones0@businessinsider.com');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Issi', 'Chasteau', '35983 Eagan Plaza', 'Austin', 'TX', '78759', '512-153-4351', 'ichasteau1@mashable.com');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Chaunce', 'Butler', '6847 Mallory Pass', 'Alexandria', 'LA', '71307', '318-133-3244', 'cbutler2@addthis.com');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Janetta', 'Bosnell', '0 Eliot Lane', 'Vienna', 'VA', '22184', '571-956-1672', 'jbosnell3@xing.com');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Dominica', 'Doorbar', '7 Bultman Alley', 'Jacksonville', 'FL', '32215', '904-687-6682', 'ddoorbar4@yellowpages.com');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Joanna', 'Cuthbert', '1 Clyde Gallagher Crossing', 'Torrance', 'CA', '90510', '818-937-1149', 'jcuthbert5@joomla.org');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Josephina', 'Penhale', '77837 Fordem Alley', 'Boston', 'MA', '02124', '617-661-3393', 'jpenhale6@ftc.gov');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Grete', 'Edghinn', '72353 Hudson Center', 'Seattle', 'WA', '98109', '425-299-9000', 'gedghinn7@noaa.gov');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Becky', 'McKendry', '58657 Shasta Avenue', 'Topeka', 'KS', '66667', '785-677-1479', 'bmckendry8@bbb.org');
insert into contacts (first_name, last_name, street, city, state, postal_code, phone, email)
  values ('Sarine', 'Hedworth', '79482 Hagan Place', 'Tacoma', 'WA', '98405', '253-685-9045', 'shedworth9@pinterest.com');

DO $$
DECLARE order_id integer;
BEGIN
  -- Orders
  insert into orders (contact_id, details, placed)
    values ((SELECT id FROM contacts WHERE first_name = 'Joanna'), '', '2019-08-17')
    returning id into order_id;

  -- Line Items
  insert into order_lines (order_id, description, quantity, unit_price)
    values (order_id, 'Snarfy globe', 1, '17.95');
  insert into order_lines (order_id, description, unit_price)
    values (order_id, 'Installation', '93.66');
END $$;
```

This time, when we run the upgrade script from version 2.1, it should succeed. Moreover, it should put a record into `placed_orders` corresponding to the records we created in `orders` and `order_lines` (and include data from one record of `contacts`).

```console
$ git checkout ver/2.x
$ xmigra upgrade | psql xmigra-tutorial
...
COMMIT
$ psql -c "SELECT * FROM placed_orders;" xmigra-tutorial | cut -c-130
 fulfillment_id | order_id |     when_placed     |
----------------+----------+---------------------+--------------------------------------------------------------------------------
              1 |        1 | 2019-08-17 00:00:00 | [{"contact": {"email": "jcuthbert5@joomla.org", "phone": "818-937-1149", "last_
(1 row)
```

Customers on version 1.2 would first need to upgrade to version 1.3, then they would be able to upgrade to version 2.1. Often, it will be possible to plan the transition onto the next version branch before the final release of a given version.

## Looking to the Future of the Obsolete

One final aspect of `structure/branch-upgrade.sql` I should mentioned is that it lives outside the migration chain and therefore does not share the constraint against changes enforced on migration files; this file is more like `structure/head.yaml` because it may change without breaking the continuity of the migration chain. As mentioned earlier, the `starting from` in this file, at the least, may need to be changed if there are further releases on the `ver/1.x` branch (as may the `sql` or other values).

If the `latest change` in `structure/head.yaml` doesn't match the `starting from` in `structure/branch-upgrade.yaml`, branch upgrade commands will not be stored in the database by the generated upgrade script, as the programmers have not indicated the state after the migration chain can be modified to the desired target with the given SQL. `xmigra upgrade` will generate warnings if this is the case.  `xmigra new` will rename `structure/branch-upgrade.yaml` if it exists because adding a new migration _always_ makes the branch upgrade obsolete.

## Moving On

We've now seen that XMigra's _branch upgrade_ facility solves the problem of divergent migration chains released to production. The situation described here is contrived, and the problem usually arises more in the vein of applying an urgent patch when multiple versions of the product are supported.  This is the end of the tutorial, but the [[Table of Contents|Tutorial]] is available if you would like to review any of the topics.
