This step of the tutorial comes after [[we've added a columns to our contacts table|Tutorial: Add a Column]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Why Migrations Might Not Be Good Enough

The migration functionality you've seen so far from XMigra has substantial capabilities.  You have seen it create tables and add new columns to an existing table and the capability of a migration is pretty much limited only by what the database allows SQL to do.  What shortcoming is yet to be addressed?

In the previous step we added columns to an existing table.  Then, to look at the sequence of SQL statements that manipulate that table, we used the `xmigra history` command.  There are two problems with this approach: it depends on everyone adhering closely to the standards for `changes` tags in new migrations and the best information we can get on the structure of the table (or other object) still requires us to do mental gymnastics -- it doesn't tell us the current structure of the table so much as give us a set of directions to find out what it would be.

For a programmer, this situation is a bit challenging.  Usually the information most salient to a programmer is the set of current columns in a table, their types, and additional constraints imposed on the table.  While this information can be "built" from the output of the `xmigra history` command, it saves a lot of time if the information is just available in the first place.  (But XMigra doesn't want to get into the business of [[parsing SQL|Philosophy of XMigra#no-sql-parsing]].)  This is even more of a problem for someone creating a build toolchain that statically checks database access code against the expected database structure -- migrations just don't provide enough data on the expected structure to implement this cleanly.

XMigra's answer to this conundrum is _declarative structure_, also known as _structure/declarative_, since that is the subdirectory in which the structure files that will describe the current structure of a table (or other object) reside.

## Adding the Orders Table

Time to add another table to our database.  In a real-world application, an orders table would need line items, shipping information, taxes, the possibility of multiple contacts, etc. but for this tutorial we're taking leave of the real world and accepting that this small business just needs to have notes, an order total, date, and a contact reference in the order.

We'll need to create a file named `orders.yaml` in the `structure/declarative` subdirectory (which is not automatically created by XMigra):

```console
$ mkdir structure/declarative
$ touch structure/declarative/orders.yaml
```

(Alternatively, you can do this in your editor; XMigra doesn't care how the subdirectory or file is created.)

Now the question is, what do we put in this `orders.yaml` file?  Well, XMigra is willing to tell you many things about its capabilities, and one of those is about specially supported formats for `.yaml` files in `structure/declarative`.  Running `xmigra decldoc` with no parameters will list out the special YAML tags (a _very_ limited set at this time):

```console
$ xmigra decldoc

Supported structure/declarative tags:

    !table

```

And passing one of the listed tags to `xmigra decldoc` will give details on using that tag for the top-level object in a `structure/declarative` file (but watch out for shell special characters, like `!`):

```console
$ xmigra decldoc '!table'

The "!table" tag declares a table within the database using two standard top-
level keys: a required "columns" key and an optional "constraints" key.

The value of the "columns" key is a sequence of mappings, each giving "name"
and "type".  The value of the "type" key should be a type according to the
database system in use.  The "nullable" key (with a default value of true) can
map to false to indicate that the column should not accept null values.  The
key "primary key", whose value is interpreted as a Boolean, can be used to
indicate a primary key without using the more explicit "constraints" syntax.
Including a "default" key indicates a default constraint on the column, where
the value of the key is an expression to use for computing the default value
(which may be constrained by the database system in use).

The value of the "constraints" key is a mapping from constraint name to
constraint definition (itself a mapping).  The constraint type can either be
explicit through use of the "type" key in the constraint definition or
implicit through a prefix used to start the constraint name (and no explicit
constraint type).  The available constraint types are:

    Explicit type   Implicit prefix
    -------------   ---------------
    primary key     PK_
    unique          UQ_
    foreign key     FK_
    check           CK_
    default         DF_

Primary key and unique constraint definitions must have a "columns" key that
is a sequence of column names.  Only one primary key constraint may be
specified, whether through use of "primary key" keys in column mappings or
explicitly in the "constraints" section.  For foreign key constraint
definitions, the value of the "columns" key must be a mapping of referring
column name to referenced column name.  Check constraint definitions must have
a "verify" key whose value is an SQL expression to be checked for all records.
Default constraints (when given explicitly) must have a "value" key giving
the expression (with possible limitations imposed by the database system in
use) for the default value and an indication of the constrained column: either
a "column" key giving explicit reference to a column or, if the constraint
name starts with the implicit prefix, the part of the constraint name after
the prefix.

When specifying SQL expressions in YAML, make sure to use appropriate quoting.
For example, where apostrophes delimit string literals in SQL and it might be
tempting to write a default expression with only one set of apostrophes around
it, YAML also uses apostrophes (or "single quotes") to mark a scalar value
(a string unless otherwise tagged), and so the apostrophes are consumed when
the YAML is parsed.  Either use a triple-apostrophe (YAML consumes the first,
converts the pair of second and third into a single apostrophe, and does the
reverse sequence at the end of the scalar) or use a block scalar (literal or
folded), preferably chopped (i.e. "|-" or ">-").  The rule is: whatever YAML
parsing sees as the value of the scalar, that is the SQL expression to be
used.

Extended information may be added to any standard-structure mapping in the
declarative document by using any string key beginning with "X-" (the LATIN
CAPITAL LETTER X followed by a HYPHEN-MINUS).  All other keys are reserved for
future expansion and may cause an error when generating implementing SQL.

```

In this tutorial, we're not going through all of the capabilities (e.g. multi-field foreign keys) of the supported table declarative system, just the basics.

## Columns in the new table:

To get XMigra's support building our table, we need to start our file with

```yaml
--- !table
```

(The `!table` is that described by `xmigra decldoc` -- this is intentional.)

SQL generation support by XMigra requires a list of columns included in the table, so add to the file to make it look like:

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
```

We would like to require that the `contact_id` field reference the contacts table, so let's add a foreign key constraint to our YAML:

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

constraints:
  FK_orders_to_contacts:
    link to: contacts
    columns:
      contact_id: id
```

The only SQL here is the column types -- how does this get incorporated into the upgrade script?  Let's see if we can spot the new table in the script generated by XMigra:

```console
$ xmigra upgrade
Declaratives without migration implementing current state:
    orders
 (XMigra::DeclarativeMigration::MissingImplementationError)
The 'xmigra impdecl' command may help resolve this error.
```

Ahhhh, nuts.  Not quite magic, but it does suggest how to proceed: let's try `xmigra impdecl structure/declarative/orders.yaml` (and if `VISUAL` or `EDITOR` is set, the new file -- `strcuture/2019-08-07 orders-SP6JJ2CX7UTR.decl.yaml` when I run it -- will be opened in your specified editor):

```yaml
# strcuture/2019-08-07 orders-SP6JJ2CX7UTR.decl.yaml
---
starting from: 2019-08-07 add_phone_and_email_to_contacts
does: creation
of object: orders
to realize: gHcmSJfSPMPCAnuHNK0pug==
delta: |-
  +--- !table
  +columns:
  +- name: id
  +  type: SERIAL
  +  primary key: true
  +
  +- name: contact_id
  +  type: integer
  +  nullable: false
  +
  +- name: total
  +  type: decimal(16, 4)
  +
  +- name: details
  +  type: text
  +  nullable: false
  +  default: "''"
  +
  +constraints:
  +  FK_orders_to_contacts:
  +    link to: contacts
  +    columns:
  +      contact_id: id
sql: |-
  CREATE TABLE orders (
    id SERIAL,
    contact_id integer NOT NULL,
    total decimal(16, 4),
    details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
    CONSTRAINT PK_orders PRIMARY KEY (id),
    CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
      REFERENCES contacts (id)
  );
implementation qualification: suggested command sequence
description: Declarative creation of orders
```

Wow.  There is some dark magic going on here.  First, what's up with the file name?  That gobbledygook section is chosen to only conflict if the same user on the same day starting from the same migration tries to implement this declarative change, and the weird extension `.decl.yaml` tells XMigra that this migration implements a change to a structure/declarative file.  Then there's the `to realize` value -- what's that digital noise?  That value identifies the contents of the declarative file while neither the implementing migration nor the declarative changes are committed to version control; if the declarative file were changed after this implementing migration's generation, the `to realize` value would no longer match and an attempt to generate an upgrade script would fail with the same error as above.

We get a delta of the file (essentially just the contents, as it is a new file) and -- here's the real magic -- SQL generated by XMigra to implement this table we've described.  Woo-hoo!  Let's check it out in the upgrade script:

```console
$ xmigra upgrade
Implementing migrations with questionable SQL:
    /Users/richardt/xmtut/tutorial/database/structure/2016-02-11 orders-SP6JJ2CX7UTR.decl.yaml
 (XMigra::DeclarativeMigration::QuestionableImplementationError)
```

Oooph.  Why does it say the implementation is questionable?  The truth is that XMigra is not really heavily into the business of generating SQL because there are too many considerations and aspects that are DBMS-specific as well as specific to your particular implementation.  The generated file must be edited to, at the very least, remove the `implementation qualification: suggested command sequence` section.  If there is an `implementation qualification` key at the top level of the implementing migration for a declarative change, XMigra will not generate an upgrade script.  (And remember, XMigra doesn't currently allow any changes once the file is incorporated into the production migration chain, so _test before committing to your mainline_.)  Let's accept this SQL by removing the offending line and rerunning the command:

```sql
---------- SNIP ----------

  EXECUTE
'CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '''' NOT NULL,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);';

---------- SNIP ----------
```

There's the code from our implementing migration.

## So I Trade SQL DDL For an Obscure YAML Dialect -- What Does This Buy Me?

Eternal adoration from the developers who will maintain your project :-)

While XMigra does not directly use the `structure/declarative/orders.yaml` file to generate the upgrade script, that file will probably be kept up-to-date with the expected structure of the orders table.  Any programmer with the source tree can open that file and see that the orders table has:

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

constraints:
  FK_orders_to_contacts:
    link to: contacts
    columns:
      contact_id: id
```

This is practically a plain-English description of what we would find if we set up an empty database, ran the upgrade script, and asked the database for the structure of the orders table -- only nobody wasted the time but just opened a text file, and database tools often don't offer all of this information in one place.  Additionally, as a [[later tutorial step|Tutorial: Change a Declarative Table]] shows, changes to this file can be converted into suggested SQL commands in a migration (just as the initial creation of this file was), which supports keeping this file up-to-date in a fairly [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) way.  This system also supports static comparison between the expected database structure and the database access code.

## I'm a Special Flower -- Your YAML Dialect Isn't Obscure Enough for Me!

XMigra gives you extra help if you choose from among its limited set of supported declarative object types (as we listed above with `xmigra decldoc`).  But it you want to strike out into the wild, XMigra is fine with that, too.  You can use any YAML schema you like (as long as the tag on the top-level object is not one recognized by XMigra) and XMigra will still notify you when the file is created, changed, or deleted.  `xmigra impdecl` will generate a skeleton for the implementing migration including a text diff, but it won't even attempt to suggest any SQL -- the program won't have any idea how to interpret what you've put in that file.

It is possible to [[extend XMigra's type support|Extending Declarative SQL Generation]].  I'd recommend looking at [the implementation of the `!table` schema](https://github.com/rtweeks/xmigra/blob/develop/lib/xmigra/declarative_support/table.rb), espcially the `initialize`, `creation_sql`, `sql_to_effect_from`, and `destruction_sql` methods.  Probably the best way to trigger inclusion of your declarative schema would be with an `XMigra plugin` declaration (see "XMigra plugin" in `xmigra overview`) in `database.yaml` that doesn't actually activate a plugin.

## Doing It Right

Changing the declarative file after implementing a migration but before committing it is a _really bad_ idea.  The sequence that won't make you pull out your hair is:

* Create, edit, or delete the declarative file.
* _(optional)_ Commit the declarative change.
* Implement the declarative change with a migration via `xmigra impdecl`.
* Commit the declarative change, the new contents of `structure/head.yaml`, and the new contents of the declarative file (if they have not yet been committed).

## Doing It Wrong

Ok, so you (or I) made a mistake in the declarative file and the implementing migration doesn't contain any SQL to implement the change.  If you followed the rules for "Doing It Right", you'll be able to:

* Delete the implementing migration.
* Revert the `structure/head.yaml` file.
* Fix your declarative file.

The rule of XMigra's declarative support is, "If something goes wrong while trying to work out the suggested SQL, create the migration and include a comment on what went wrong but let the user figure it out."

When issue #21 is resolved, XMigra will offer a command line solution to remove the implementing migration and rever the `structure/head.yaml` file.

## Moving On

The structure/declarative system allows you (and your team) to keep the expected structure and constraints of database tables listed in text files.  Next you'll see how to [[take tables that weren't managed declaratively and get them under declarative management and vice-versa|Tutorial: Make an Existing Table Declarative]] or you can return the to [[Table of Contents|Tutorial]].
