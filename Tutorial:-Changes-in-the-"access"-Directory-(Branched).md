This step assumes you've been through the tutorial up through [[creating a modified clone of a view|Tutorial: Create a Modified Clone of a View]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

Because this topic concerns conflicts when merging changes between different developers/teams, it will be easiest to demonstrate through use of a version control tool.  Lately, Git seems to be most popular of the two version control systems supported by XMigra, so I will use it and note significant differences from Subversion as they occur.  I will also use the GitHub command line tool `hub` to demonstrate coordination between teams, assuming that the Git remote `origin` has been set to a GitHub repository (as it would be if the repository had been cloned from GitHub).


## Running Flat-Out Toward a Merge

Our little company has grown to the point we now have two development teams.  But you don't get two development teams without the workload to keep them busy.  As part of that, the company now wants the `company_contacts` view to have two additional features:

*   A count of conversation notes with each entry (CM-17)
*   The email address of each contact (CM-18)

(Alternatively, if the company is smaller and less organized, it could be a case of priorities shifting between these two goals.)

Let's watch Rachel's team start a feature branch for CM-17:

```console
$ git checkout -b feature/CM-17 master
Switched to a new branch 'feature/CM-17'
```

Then they modify the company_contacts file as if they had done:

```console
$ patch -p1 <<END_OF_PATCH
diff --git a/database/access/company_contacts.yaml b/database/access/company_contacts.yaml
index 0c35374..492cf3d 100644
--- a/access/company_contacts.yaml
+++ b/access/company_contacts.yaml
@@ -3,11 +3,15 @@ define: view
 sql: |
   CREATE VIEW [{filename}]
   AS SELECT
-    id,
-    company,
-    COALESCE(first_name || ' ', '') || last_name as full_name,
-    phone
-  FROM contacts
+    c.id,
+    c.company,
+    COALESCE(c.first_name || ' ', '') || c.last_name as full_name,
+    c.phone,
+    COUNT(n.*) AS note_count
+  FROM contacts c
+  JOIN conversation_notes n
+    ON c.id = n.contact_id
   WHERE company IS NOT NULL
   AND last_name IS NOT NULL
-  AND phone IS NOT NULL;
+  AND phone IS NOT NULL
+  GROUP BY c.id, c.company, full_name, c.phone;
END_OF_PATCH
```

They check their change in, publish it, and open a pull request for another developer to review the changes and merge them to `master`.

```console
$ git add access/company_contacts.yaml
$ git commit -m "CM-17: Add count of conversation notes to company_contacts"
[feature/CM-17 c8e9018] CM-17: Add count of conversation notes to company_contacts
 1 file changed, 10 insertions(+), 6 deletions(-)
$ git push -u origin HEAD
$ hub pull-request -m "[CM-17] Add count of conversation notes to company_contacts" -b master
```

Meanwhile, Michael and his team are tackling CM-18.  They also start their branch from `master`:

```console
$ git checkout -b feature/CM-18 master
Switched to a new branch 'feature/CM-18'
```

They take to `access/company_contacts.yaml` and make the changes like:

```console
$ patch -p1 <<END_OF_PATCH
diff --git a/database/access/company_contacts.yaml b/database/access/company_contacts.yaml
index 0c35374..fa1ac6b 100644
--- a/access/company_contacts.yaml
+++ b/access/company_contacts.yaml
@@ -6,7 +6,8 @@ sql: |
     id,
     company,
     COALESCE(first_name || ' ', '') || last_name as full_name,
-    phone
+    phone,
+    email
   FROM contacts
   WHERE company IS NOT NULL
   AND last_name IS NOT NULL
END_OF_PATCH
```

They check their change in, publish it, and open a pull request for another developer to review the changes and merge them to `master`:

```console
$ git add access/company_contacts.yaml
$ git commit -m "CM-18: Add email to company_contacts view"
[feature/CM-18 3bdf1b4] CM-18: Add email to company_contacts view
 1 file changed, 2 insertions(+), 1 deletion(-)
$ git push -u origin HEAD
$ hub pull-request -m "[CM-18] Add email address to company_contacts" -b master
```

## And the Winner Is...

We now have a race condition.  Which team finished their work first?  Being a hypothetical situation, we'll never really know.  But let's assume, because their change was smaller, Michael's team completed their work first and their pull request was reviewed and merged to `master`.  Since the current `master` is in the history of their `feature/CM-18` branch, they can merge without any conflicts.  The reviewer essentially executes:

```console
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff feature/CM-18 -m "Merge branch 'feature/CM-18'"
Merge made by the 'recursive' strategy.
 database/access/company_contacts.yaml | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
$ git push
```

Now Rachel's team has the dreaded situation: changes to the database on their branch conflict with master!  It's like a horror movie where we can see the monster creeping up on the campers but they are unaware.  Will Rachel's team find out about the conflict, or will they accidentally clobber the work done by Michael's team?

The reviewer tries to merge `feature/CM-17` to `master`, gets a conflict, aborts the merge, and sends a message to Rachel's team saying, "Please resolve the merge conflicts between your branch and master":

```console
$ git merge --no-ff feature/CM-17 -m "Merge branch 'feature/CM-17'"
Auto-merging database/access/company_contacts.yaml
CONFLICT (content): Merge conflict in database/access/company_contacts.yaml
Automatic merge failed; fix conflicts and then commit the result.
$ git merge --abort
```

XMigra has protected our heroes by leveraging the version control system's inherent merge-conflict detection.


## Straightening Things Out

Rachel's team (still on their `feature/CM-17` branch) now merges `master` into their branch and sees the conflict for themselves:

```console
$ git branch
* feature/CM-17
  master
$ git fetch
...
$ git merge origin/master
Auto-merging database/access/company_contacts.yaml
CONFLICT (content): Merge conflict in database/access/company_contacts.yaml
Automatic merge failed; fix conflicts and then commit the result.
$ git status
On branch feature/CM-17
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)

	both modified:   access/company_contacts.yaml

no changes added to commit (use "git add" and/or "git commit -a")
$ git diff access/company_contacts.yaml
diff --cc database/access/company_contacts.yaml
index d010c87,fa1ac6b..0000000
--- a/database/access/company_contacts.yaml
+++ b/database/access/company_contacts.yaml
@@@ -3,15 -3,12 +3,24 @@@ define: vie
  sql: |
    CREATE VIEW [{filename}]
    AS SELECT
++<<<<<<< HEAD
 +    c.id,
 +    c.company,
 +    COALESCE(c.first_name || ' ', '') || c.last_name as full_name,
 +    c.phone,
 +    COUNT(n.*) AS note_count
 +  FROM contacts c
 +  JOIN conversation_notes n
 +    ON c.id = n.contact_id
++=======
+     id,
+     company,
+     COALESCE(first_name || ' ', '') || last_name as full_name,
+     phone,
+     email
+   FROM contacts
++>>>>>>> master
    WHERE company IS NOT NULL
    AND last_name IS NOT NULL
 -  AND phone IS NOT NULL;
 +  AND phone IS NOT NULL
 +  GROUP BY c.id, c.company, full_name, c.phone;
```

Michael's team's addition (the `email` line and the comma on the line before it, now part of `master`) definitely conflict with Rachel's team's change.  Rachel's team had to add a table reference to at least some of the fields (and did it to all for consistency) because some field names are used in multiple tables.  Also, since Rachel's team added an aggregate function, the `SELECT` statement now needs a `GROUP BY` clause, and that must also contain the `email` field (although that won't impact the actual grouping, since the `contacts.id` field is unique to each record).  Rachel's team edits the conflicted file to contain:

```yaml
# access/company_contacts.yaml
---
define: view
sql: |
  CREATE VIEW [{filename}]
  AS SELECT
    c.id,
    c.company,
    COALESCE(c.first_name || ' ', '') || c.last_name as full_name,
    c.phone,
    c.email,
    COUNT(n.*) AS note_count
  FROM contacts c
  JOIN conversation_notes n
    ON c.id = n.contact_id
  WHERE company IS NOT NULL
  AND last_name IS NOT NULL
  AND phone IS NOT NULL
  GROUP BY c.id, c.company, full_name, c.phone, c.email;
```

NOTE: A really good three-way-merge tool would make the problem and solution here much more clear.

After resolving the conflict in the code, Rachel's team _tests the script_ (!), stages the file, and commits the merge -- automatically notifying the reviewer of the update:

```console
$ git add access/company_contacts.yaml
$ git commit --no-edit
[feature/CM-17 d5cb5ff] Merge branch 'master' into feature/CM-17
$ git push
```

The pull request is now accepted and both tasks are complete.

```console
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff feature/CM-17 -m "Merge branch 'feature/CM-17'"
Merge made by the 'recursive' strategy.
 database/access/company_contacts.yaml | 18 +++++++++++-------
 1 file changed, 11 insertions(+), 7 deletions(-)
$ git push
```


## Moving On

XMigra's organizational strategy leverages the version control system's innate merge conflict detection and all tools available for resolving it when it comes to files in the "access" directory.  Next, we turn to [[how parallel development plays out in the "structure" directory|Tutorial: Changes in the "structure" Directory (Branched)]] or you can return the to [[Table of Contents|Tutorial]].
