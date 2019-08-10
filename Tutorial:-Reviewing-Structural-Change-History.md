This step assumes you've been following the tutorial up through [[dealing with branched changes in the "indexes" directory|Tutorial: Changes in the "indexes" Directory (Branched)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Our Breadcrumb Trail

XMigra's declarative structure system tends to be the clearest way to represent changes to _structure_ objects in the database, but sometimes you just need to see the SQL.  While XMigra's migration naming convention tends to list migrations in _roughly_ the chain order, digging through the files with tools like `grep` and then extracting the SQL can be...difficult.  Neither is there a guarantee the SQL will all end up in the same order as the migration chain.  To address this, XMigra provides the `history` subcommand, which constructs the full migration chain the same way as `xmigra upgrade`, then filters down to just the migrations matching the specified criteria and shows their SQL, along with SQL comments indicating the source migration file.

### A Quick Example

Let's look at the code for constructing the `contact_tags` table:

```console
$ xmigra history contact_tags
-- 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE contact_tags (
  contact_id INTEGER NOT NULL,
  tag VARCHAR(40) NOT NULL,
  CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
  CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
    ON UPDATE CASCADE
    ON DELETE CASCADE
);
```

Our migration chain includes only the `CREATE TABLE` statement for this table -- a very simple history.  This tool becomes most useful with more complicated cases.

## Searching for Tagged Changes

Let's try something a little more complicated:

```console
$ xmigra history orders
-- 2019-08-07 orders-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
-- 2019-08-07 orders-2HTFT2GFOQEF.decl.yaml
ALTER TABLE orders ADD COLUMN placed date NOT NULL;

-- 2019-08-07 add_shipping_address_to_orders.yaml
ALTER TABLE orders ADD COLUMN shipping_address text;

-- 2019-08-07 orders-TCDRLDRJ73EA.decl.yaml

-- 2019-08-07 orders-VKBY6Q764SLE.decl.yaml
DROP TABLE orders;
-- 2019-08-09 orders-66YACG5RTXDG.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  placed date NOT NULL,
  shipping_address text,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
```

Whew -- quite the history, including a `DROP TABLE` and re-creation.  Looking at file names like `2016-02-13 orders-ZYBZ4UGLGDJH.decl.yaml`, I can't easily tell what that's doing to the `orders` table, but the SQL of the migration makes it clear.

What if we only care about the `shipping_address` added to the `orders` table, and just want to see SQL affecting that column?  We could try any of these commands:

```console
$ xmigra history shipping_address
$ xmigra history orders.shipping_address
$ xmigra history public.orders.shipping_address
```

Errrmmm...none of these commands return any SQL, but there's a simple explanation: when defaults are accepted, `xmigra history` looks in the `changes` specified in the migration for an exact match for the subject of the search.  None of the strings listed above were listed in any migration's `changes` section, so no SQL is returned.  Read on for strategies to find SQL that has not been tagged (but have patience -- it's not the next section).

The truth is that we didn't list `orders` in a `changes` section for those migrations whose SQL showed up from our earlier query -- the set of changes for a declarative migration is automatically set to contain only the name (as derived from the file name) of the declarative object -- though [this issue](https://github.com/rtweeks/xmigra/issues/28) includes explicit `changes`, too.  But migrations that are not declarative are limited only to what they specify.

## Searching for Multiple Targets

We could have simplified the three `xmigra history` commands listed above because, when multiple arguments are given, `xmigra history` shows the SQL for the union of all migrations matching any one of the targets.  So we could have run:

```console
$ xmigra history shipping_address \
    orders.shipping_address \
    public.orders.shipping_address
```

This does not, of course, produce any output -- there still aren't any migrations tagged with those strings.  Let's try a multi-target search that does return SQL for both:

```console
$ xmigra history contacts contact_tags
-- 2019-08-06 create_contacts_table.yaml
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

-- 2019-08-07 add_phone_and_email_to_contacts.yaml
ALTER TABLE contacts
  ADD phone VARCHAR(15),
  ADD email VARCHAR(60);

-- 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE contact_tags (
  contact_id INTEGER NOT NULL,
  tag VARCHAR(40) NOT NULL,
  CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
  CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
    ON UPDATE CASCADE
    ON DELETE CASCADE
);
```

One convenient aspect of this is how we can see that `contact_tags` is created _after_ `contacts` -- which is necessary, since in it's creation we defined `FK_contact_tags_to_contacts` using a reference to the `contacts` table.

## Searching for a Substring

`xmigra history` is _not_ limited to searching only for exact matches; the `--by` argument is our key to searching other than by exact match.  Let's say we want anything related to _contact_ in the migration chain:

```console
$ xmigra history --by=substring contact
-- 2019-08-06 create_contacts_table.yaml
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

-- 2019-08-07 add_phone_and_email_to_contacts.yaml
ALTER TABLE contacts
  ADD phone VARCHAR(15),
  ADD email VARCHAR(60);

-- 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE contact_tags (
  contact_id INTEGER NOT NULL,
  tag VARCHAR(40) NOT NULL,
  CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
  CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
    ON UPDATE CASCADE
    ON DELETE CASCADE
);
```

Well, well, well...we got SQL for things _named_ contact.  What about our `orders` table?  It has a `contact_id` -- why didn't it get included?  Simple answer: `--by=substring` changes how we match, but not what we match against, so we are still matching against the `changes`.

## Searching the SQL

If we _really_ want to see everything related to the string _contact_, we'll need to search the SQL, not the listed or inferred change targets.  If the search term is generic (e.g. "id"), this search could be incredibly noisy.  But in this small database, we can easily search for "contact" in all migration SQL:

```console
$ xmigra history --by=substring --match=sql contact
-- 2019-08-06 create_contacts_table.yaml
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

-- 2019-08-07 create_conversation_notes_table.yaml
CREATE TABLE conversation_notes (
  id BIGSERIAL PRIMARY KEY,
  contact_id INTEGER NOT NULL
    CONSTRAINT FK_conversation_notes_contact REFERENCES contacts (id)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  timepoint timestamp with time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  content text NOT NULL
);

-- 2019-08-07 add_phone_and_email_to_contacts.yaml
ALTER TABLE contacts
  ADD phone VARCHAR(15),
  ADD email VARCHAR(60);

-- 2019-08-07 orders-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
-- 2019-08-09 orders-66YACG5RTXDG.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  placed date NOT NULL,
  shipping_address text,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
-- 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE contact_tags (
  contact_id INTEGER NOT NULL,
  tag VARCHAR(40) NOT NULL,
  CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
  CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
    ON UPDATE CASCADE
    ON DELETE CASCADE
);
```

Hmmm...we `CREATE TABLE orders` twice without a `DROP TABLE orders` in between.  I don't think this will actually run in PostgreSQL, but we see some interesting information.

## Searching with a Regular Expression

Why limit ourselves to exact match or substring?  What if we have complicated patterns we want to use as a filter?  Regular expressions to the rescue!  `xmigra history --by=regexp` causes each target to be interpreted as a [Ruby regular expression](https://ruby-doc.org/core-2.6.3/Regexp.html#class-Regexp-label-Metacharacters+and+Escapes).  This can be especially useful for searching with case insensitivity, since SQL tends to be case insensitive.  We've been consistent in prefixing our foreign key constraints with `FK_`, so let's look up all migration SQL referencing our foreign key constraints:

```console
$ xmigra history --match=sql --by=regexp '(?i)fk_\w+'
-- 2019-08-07 create_conversation_notes_table.yaml
CREATE TABLE conversation_notes (
  id BIGSERIAL PRIMARY KEY,
  contact_id INTEGER NOT NULL
    CONSTRAINT FK_conversation_notes_contact REFERENCES contacts (id)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  timepoint timestamp with time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
  content text NOT NULL
);

-- 2019-08-07 orders-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
-- 2019-08-09 orders-66YACG5RTXDG.decl.yaml
CREATE TABLE orders (
  id SERIAL,
  contact_id integer NOT NULL,
  total decimal(16, 4),
  details text CONSTRAINT DF_details DEFAULT '' NOT NULL,
  placed date NOT NULL,
  shipping_address text,
  CONSTRAINT PK_orders PRIMARY KEY (id),
  CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
);
-- 2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
CREATE TABLE contact_tags (
  contact_id INTEGER NOT NULL,
  tag VARCHAR(40) NOT NULL,
  CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
  CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
    REFERENCES contacts (id)
    ON UPDATE CASCADE
    ON DELETE CASCADE
);
```

## Moving On

Standard Unix tools do not serve well to work with the migration chain, but XMigra provides the `xmigra history` command to dig through it.  Next, we'll look at [[the XMigra tool for resolving the filename metavariable in a view|Tutorial: Rendering a View]] or you can return to the [[Table of Contents|Tutorial]].
