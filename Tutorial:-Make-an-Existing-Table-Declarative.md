This step of the tutorial comes after [[we've created a table declaratively|Tutorial: Create a Table Declaratively]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## What About the Tables We've Already Created?

Those long-time users of XMigra are not getting left out in the cold for the tables they've been managing only with migrations; XMigra's declarative support has a provision for bringing those tables under declarative control without making any changes to the tables.

First, we'll need declarative files for each of our currently-nondeclarative tables:

```yaml
# structure/declarative/contacts.yaml
--- !table
columns:
- name: id
  type: SERIAL
  primary key: true

- name: first_name
  type: VARCHAR(50)

- name: last_name
  type: VARCHAR(50)

- name: street
  type: VARCHAR(80)

- name: street2
  type: VARCHAR(50)

- name: city
  type: VARCHAR(50)

- name: state
  type: VARCHAR(10)

- name: country
  type: VARCHAR(25)
  default: >-
    'USA'

- name: postal_code
  type: VARCHAR(15)

- name: company
  type: VARCHAR(80)

- name: phone
  type: VARCHAR(15)

- name: email
  type: VARCHAR(60)
```

```yaml
# structure/declarative/conversation_notes.yaml
--- !table
columns:
- name: id
  type: BIGSERIAL
  primary key: true

- name: contact_id
  type: INTEGER
  nullable: false

- name: timepoint
  type: timestamp with time zone
  nullable: false
  default: CURRENT_TIMESTAMP

- name: content
  type: text
  nullable: false

constraints:
  FK_conversation_notes_contact:
    link to: contacts
    columns:
      contact_id: id
    on delete: cascade
    on update: cascade
```

Now, if we try to generate an upgrade script, we get a similar error to last time:

```console
$ xmigra upgrade
Declaratives without migration implementing current state:
    contacts
    conversation_notes
 (XMigra::DeclarativeMigration::MissingImplementationError)
The 'xmigra impdecl' command may help resolve this error.
```

We don't want to add a migration with SQL to create these tables, so `xmigra impdecl structure/declarative/contacts.yaml` is not right.  What we want to do is _adopt_ the table built by previous migrations, so let's add the `--adopt` flag:

```console
$ xmigra impdecl --adopt structure/declarative/contacts.yaml
$ xmigra impdecl --adopt structure/declarative/conversation_notes.yaml
```

The generated migration files both indicate `does: adoption` instead of the `does: creation` we saw in the previously generated implementing migration (for the creation of the orders table).  Also, there is no SQL in these migrations; the migration files are simply placeholders for the declarative system so it remembers for the future that it has been told this table already exists as described in the file.

## Reversing the Flow

If you want to go the other way -- from a table managed declaratively to strictly managing it by raw migration -- XMigra supports that as well.  Deleting the declarative file and running `xmigra impdecl --renounce OLD_FILE_PATH` will create an implementing migration that `does: renunciation` without any SQL.

## Moving On

Tables or other database objects can move in and out of declarative management -- now on [[to see what can be done with objects that are managed declaratively|Tutorial: Change a Declarative Table]] or go back to the [[Table of Contents|Tutorial]].
