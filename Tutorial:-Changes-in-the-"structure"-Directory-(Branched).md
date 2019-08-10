This step assumes you've been through the tutorial up through [[dealing with branched changes in the "access" directory|Tutorial: Changes in the "access" Directory (Branched)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

Because this topic concerns conflicts when merging changes between different developers/teams, it will be easiest to demonstrate through use of a version control tool.  Lately, Git seems to be most popular of the two version control systems supported by XMigra, so I will use it and note significant differences from Subversion as they occur.  I will also use the GitHub command line tool `hub` to demonstrate coordination between teams, assuming that the Git remote `origin` has been set to a GitHub repository (as it would be if the repository had been cloned from GitHub).


## A Contrived Mess

Rachel and Michael survived parallel changes to the same view, but now we will throw more trouble their way.  After a shake-up in management where someone deservedly got the boot, the company would now like the functionality of the `orders` table restored; Rachel's team has drawn that task (CM-19).  Meanwhile, Michael and his team will be constructing a many-many tagging system for contacts (CM-20).

In a real-world situation, these two tasks would probably simply be put in order, especially since CM-19 is a really quick issue to resolve.  But that would not provide us with a picture of how XMigra handles branched changes to the database structure, and thus I've contrived this silly little example.


## Restoring the Orders Table

Because the version control system remembers the declarative structure of the `orders` table, Rachel's team has an easy job.  After starting a new branch for their work, Rachel's team simply looks up the commit in which the declarative file for the `orders` table was deleted, checks it out from the previous commit, then builds an implementing migration:

```console
$ git fetch
$ git checkout -b feature/CM-19 origin/master
$ git checkout \
    $(git log -n1 --pretty=format:%H -- structure/declarative/orders.yaml)^ \
    -- structure/declarative/orders.yaml
$ EDITOR=cat xmigra impdecl structure/declarative/orders.yaml
---
starting from: 2019-08-07 create_security_roles
does: creation
of object: orders
to realize: AG3YKyEkasKdVbXawWN53Q==
delta: |-
  diff --git a/database/structure/declarative/orders.yaml b/database/structure/declarative/orders.yaml
  new file mode 100644
  index 0000000..ded4f51
  --- /dev/null
  +++ b/database/structure/declarative/orders.yaml
  @@ -0,0 +1,30 @@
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
  +- name: placed
  +  type: date
  +  nullable: false
  +
  +- name: shipping_address
  +  type: text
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
    placed date NOT NULL,
    shipping_address text,
    CONSTRAINT PK_orders PRIMARY KEY (id),
    CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
      REFERENCES contacts (id)
  );
implementation qualification: suggested command sequence
description: Declarative creation of orders
```

Of course, as usual, the implementing migration has an _implementation qualification_, so the team removes that and is ready to add, commit, and send a PR.

```console
$ patch -p1 "structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml" <<END_OF_PATCH
--- a/structure/2017-02-26 orders-WKSH47ZS63OH.decl.yaml
+++ b/structure/2017-02-26 orders-WKSH47ZS63OH.decl.yaml
@@ -52,5 +52,4 @@ sql: |-
     CONSTRAINT FK_orders_to_contacts FOREIGN KEY (contact_id)
       REFERENCES contacts (id)
   );
-implementation qualification: suggested command sequence
-description: Declarative creation of orders
+description: Declarative re-creation of orders
END_OF_PATCH
$ git add structure/head.yaml "structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml"
$ git commit -m "CM-19: Re-introduce the orders table"
$ git push -u origin HEAD
$ hub pull-request -m "[CM-19] Re-introduce the orders table" -b master
```


## Meanwhile, Back at the Farm...

Michael's team needs to add a new table.  Recalling how we [[create a table declaratively|Tutorial: Create a Table Declaratively]], his team effectively does:

```console
$ git fetch
...
$ git checkout -b feature/CM-20 origin/master
Switched to a new branch 'feature/CM-20'
$ cat <<END_OF_YAML >structure/declarative/contact_tags.yaml
--- !table
columns:
  - name: contact_id
    type: INTEGER
    nullable: false
  
  - name: tag
    type: VARCHAR(40)
    nullable: false

constraints:
  PK_contact_tags:
    columns: [contact_id, tag]
  
  FK_contact_tags_to_contacts:
    link to: contacts
    columns:
      contact_id: id
    on delete: cascade
    on update: cascade
END_OF_YAML
$ EDITOR=cat xmigra impdecl structure/declarative/contact_tags.yaml
---
starting from: 2019-08-07 create_security_roles
does: creation
of object: contact_tags
to realize: GT5RpN1MF4HFFDiygjrIYA==
delta: |-
  +--- !table
  +columns:
  +  - name: contact_id
  +    type: INTEGER
  +    nullable: false
  +
  +  - name: tag
  +    type: VARCHAR(40)
  +    nullable: false
  +
  +constraints:
  +  PK_contact_tags:
  +    columns: [contact_id, tag]
  +
  +  FK_contact_tags_to_contacts:
  +    link to: contacts
  +    columns:
  +      contact_id: id
  +    on delete: cascade
  +    on update: cascade
sql: |-
  CREATE TABLE contact_tags (
    contact_id INTEGER NOT NULL,
    tag VARCHAR(40) NOT NULL,
    CONSTRAINT PK_contact_tags PRIMARY KEY (contact_id, tag),
    CONSTRAINT FK_contact_tags_to_contacts FOREIGN KEY (contact_id)
      REFERENCES contacts (id)
      ON UPDATE CASCADE
      ON DELETE CASCADE
  );
implementation qualification: suggested command sequence
description: Declarative creation of contact_tags
$ patch -p1 "structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml" <<END_OF_PATCH
--- a/structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
+++ b/structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
@@ -34,5 +34,4 @@ sql: |-
       ON UPDATE CASCADE
       ON DELETE CASCADE
   );
-implementation qualification: suggested command sequence
 description: Declarative creation of contact_tags
END_OF_PATCH
$ git add structure/declarative/contact_tags.yaml \
  structure/head.yaml \
  "structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml"
$ git commit -m "CM-20: Add contact_tags table"
[feature/CM-20 3f0bb04] CM-20: Add contact_tags table
 3 files changed, 58 insertions(+), 1 deletion(-)
 create mode 100644 database/structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
 create mode 100644 database/structure/declarative/contact_tags.yaml
```

Michael also realizes the point of _having_ a `contact_tags` table is to look up contacts by a tag, but the primary key of this table is structured to allow the foreign key to operate efficiently on update or delete, so they'll need [[another index|Tutorial: Create an Index]] just on the `tag` column:

```console
$ EDITOR=cat xmigra new --index contact_tags_tags
---
sql: |
  CREATE INDEX [{filename}]
  ON <<<table>>> (<<<columns>>>);
$ patch -p1 <<END_OF_PATCH
--- a/indexes/contact_tags_tags.yaml
+++ b/indexes/contact_tags_tags.yaml
@@ -1,4 +1,4 @@
 ---
 sql: |
   CREATE INDEX contact_tags_tags
-  ON <<<table>>> (<<<columns>>>);
+  ON contact_tags (tag);END_OF_PATCH
$ git add indexes/contact_tags_tags.yaml
$ git commit -m "CM-20: Add index on tag value"
[feature/CM-20 da5cbb3] CM-20: Add index on tag value
 1 file changed, 4 insertions(+)
 create mode 100644 database/indexes/contact_tags_tags.yaml
```

Now Michael's team is ready to submit their pull request and move on to the next issue:

```console
$ git push -u origin HEAD
$ hub pull-request -m "[CM-20] Add contact_tags table" -b master
```


## Things Went South

Whether it escaped your notice that both teams checked in changes to `structure/head.yaml`, it certainly will not escape the notice of Git (or Subversion); that file contains only one meaningful line, and so any change will inevitably result in a conflict.  Let's see how this plays out for Rachel and Michael.

We once again have a race condition: only one of the two branches can be merged cleanly to master.  For this instance, since her team had the least work to do, let's assume Rachel's team's pull request is merged first.  The reviewer merges their changes as if by these commands:

```console
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff feature/CM-19 -m "Merge branch 'feature/CM-19'"
Merge made by the 'recursive' strategy.
 database/structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml | 55 +++++++++++++++++++++++++++++++++++++++++++++++++
 database/structure/declarative/orders.yaml                  | 30 +++++++++++++++++++++++++++
 database/structure/head.yaml                                |  2 +-
 3 files changed, 86 insertions(+), 1 deletion(-)
 create mode 100644 database/structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml
 create mode 100644 database/structure/declarative/orders.yaml
$ git push
```

Now, when the reviewer tries to merge Michael's team's branch, the following happens:

```console
$ git merge --no-ff feature/CM-20 -m "Merge branch 'feature/CM-20'"
Auto-merging database/structure/head.yaml
CONFLICT (content): Merge conflict in database/structure/head.yaml
Automatic merge failed; fix conflicts and then commit the result.
```

Once again, the reviewer will back out the merge and send the branch back to the team working on it to provide a clean merge:

```console
$ git merge --abort
```

Now Michael's team needs to merge `master` (from `origin`) into their branch, resolve the conflicts, and commit to get their pull request back in order.  Their first step is to update their own `master` branch:

```console
$ git checkout master
Switched to branch 'master'
$ git pull
...
```

Next, the team needs to check out their feature branch and merge master into it:

```console
$ git checkout feature/CM-20
Switched to branch 'feature/CM-20'
$ git merge master
Auto-merging database/structure/head.yaml
CONFLICT (content): Merge conflict in database/structure/head.yaml
Automatic merge failed; fix conflicts and then commit the result.
```

No one likes merge conflicts, and a merge conflict in database manipulation sounds like an extra dose of pain.  It also sounds bitterly cruel that XMigra _intended_ this situation to result in a merge conflict.  But appearance can be deceiving, especially where conflicts on `structure/head.yaml` are concerned; XMigra was designed to create this conflict but also provides a tool to resolve it:

```console
$ git status
On branch feature/CM-20
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:

	new file:   structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml
	new file:   structure/declarative/orders.yaml

Unmerged paths:
  (use "git add <file>..." to mark resolution)

	both modified:   structure/head.yaml

$ xmigra unbranch
$ git status
On branch feature/CM-20
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:

	new file:   structure/2019-08-09 orders-66YACG5RTXDG.decl.yaml
	new file:   structure/declarative/orders.yaml

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml

$ git add structure/2019-08-09\ contact_tags-SP6JJ2CX7UTR.decl.yaml
$ git commit -m "CM-20: Accepted upstream database changes"
[feature/CM-20 971a72a] CM-20: Accepted upstream database changes
$ git push
```

The pushed commit on the branch in the CM-20 pull request should automatically notify the reviewer that the changes have been made (or Michael can notify the reviewer directly).  The reviewer tries the merge again:

```console
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff feature/CM-20 -m "Merge branch 'feature/CM-20'"
Merge made by the 'recursive' strategy.
 database/indexes/contact_tags_tags.yaml                           |  4 ++++
 database/structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml | 37 +++++++++++++++++++++++++++++++++++++
 database/structure/declarative/contact_tags.yaml                  | 20 ++++++++++++++++++++
 database/structure/head.yaml                                      |  2 +-
 4 files changed, 62 insertions(+), 1 deletion(-)
 create mode 100644 database/indexes/contact_tags_tags.yaml
 create mode 100644 database/structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml
 create mode 100644 database/structure/declarative/contact_tags.yaml$ git push
```

Success!  Both changes to the database schema have been merged together and resolved into fully-ordered chain.


## The Magic Happening Behind the Curtain (Git)

`xmigra unbranch` made short work of the merge conflict, but what exactly did it do?  In this case, the command looked at the commit chain being merged in and saw that these commits were already in [[the master branch|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]].  Because of this (or had the changes come from the current branch's upstream), `xmigra unbranch` knows that the changes on the current branch should come _after_ the changes being merged in -- "theirs then ours."  For an unrelated branch, `xmigra unbranch` will use an "ours then theirs" strategy.

The actual changes in the working tree and index effected by `xmigra unbranch` are:

1. `structure/head.yaml` is reverted to the contents in `HEAD` (that is, the conflict is resolved by removing the changes from the merge on this file).
1. The `starting from` value in `structure/2019-08-09 contact_tags-SP6JJ2CX7UTR.decl.yaml` is revised to reference the latest change merged in (the value from the merged in `structure/head.yaml` that conflicted with the one on the current branch).


## The Magic Happening Behind the Curtain (Subversion)

Because branches in Subversion have a more rigid concept of history than in Git and because XMigra uses this history on [[production branches|Tutorial: Production Upgrades (the Master Branch or Production Pattern)]] to make sure the history of the production database is permanently recorded, the assumption is that merging of migration chain changes is always done to accept upstream changes into a feature branch, leading to a "theirs then ours" strategy for merging the migration chain.

In the scenario given here, the merge of Michael's team's changes would have caused a conflict and the reviewer/merger would have sent a message back to Michael's team that they needed to synchronize with the trunk before their work could be merged.  When the team merged the trunk into their branch, it would have resulted in a conflict (just as outlined with Git), and they would have run `xmigra unbranch`.  The tool would make the same changes as seen in the Git version (`structure/head.yaml` resolved with the content from the current branch and the migration on the current branch edited to come after the latest migration already on the trunk).

One big difference from Git is that `xmigra unbranch` will not run in a production branch.  Git's concept of branches doesn't encompass committing _to_ a branch in any permanent way; yes, commits are done on a branch in Git, but the commit and the branch have a somewhat tenuous relationship (which may be broken with a `git rebase` or a `git reset`).  In Subversion, every commit is inextricably and permanently bound to one particular branch.  Once a migration file is committed to a branch, committing any modifications to it will prevent generating any more production scripts from that branch; this would be a bad situation for a production branch, so XMigra will not apply unbranch operations on a production branch.  Because the merge operation in Subversion that introduces migrations from a feature branch to a production branch introduces new files into the target branch of the commit, this modification on the _feature_ branch does not break the ability of the _production_ branch to generate production scripts.  (Modifying a migration that is already in a production branch on a feature branch and then merging those changes back to the production branch _does_ violate the restriction -- only adding new files via merge gets around it.)  If XMigra is uncertain, the operation will be aborted with a message explaining the ambiguity, in which case a command line option (`--dev-branch`) can be used to assert that the current branch is for development.

After Michael and team merge and `xmigra unbranch`, they can commit their changes and notify their reviewer/merger to re-examine their request.  At this point, everything would merge cleanly, and the two tasks are both merged into the trunk, version, release, or whatever the project's nomenclature calls it.


## On Parallel Modification of Declaratives

In this case, we saw what happens when migration changes from two declarative files and their implementing migrations are merged into the master migration chain.  If the merge was of two different changes to the same declarative, the version status of the declarative file and the latest implementing migration will "decohere," since the merge (no matter which side merges to which) requires writing a change to the declarative file but not to an implementing migration.  In this case, `xmigra unbranch` will write a `pre-unbranch` key at the top level of the latest implementing migration to make sure its latest change is in no later commit than the change to the declarative it implements.  The value associated with this key is the commit identifier for the previous revision of the implementing migration.


## Moving On

XMigra has an intentional and thoroughly designed strategy for dealing with parallel development of database migrations.  It is based on the "copy, edit, merge" paradigm of version control and provides the associated benefits and incentives.  You can now read about [[parallel changes in the "index" directory|Tutorial: Changes in the "indexes" Directory (Branched)]] or head back to the [[Table of Contents|Tutorial]].
