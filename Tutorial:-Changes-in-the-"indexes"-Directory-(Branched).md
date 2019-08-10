This step assumes you've been following the tutorial up through [[dealing with branched changes in the "structure" directory|Tutorial: Changes in the "structure" Directory (Branched)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

Because this topic concerns conflicts when merging changes between different developers/teams, it will be easiest to demonstrate through use of a version control tool.  Lately, Git seems to be most popular of the two version control systems supported by XMigra, so I will use it and note significant differences from Subversion as they occur.  I will also use the GitHub command line tool `hub` to demonstrate coordination between teams, assuming that the Git remote `origin` has been set to a GitHub repository (as it would be if the repository had been cloned from GitHub).


## Really?!?!?!?!

This doesn't happen.  But if it did, the version control system would show the conflict, force it to be resolved before merging to master, and [[the change to the index file would trigger a rebuild of the index|Tutorial: Create an Index]].

Let's make believe, though...

## Rachel's Team's Change

Rachel's team discovers it is important to organize the `contact_tags_tags` index on the `contact_tags` table in reverse order (I know, I know...this is silly) as issue CM-21.  They change the index definition, effectively doing:

```console
$ git fetch
$ git checkout master
$ git pull
$ git checkout -b feature/CM-21
$ patch -p2 <<END_OF_PATCH
diff --git a/database/indexes/contact_tags_tags.yaml b/database/indexes/contact_tags_tags.yaml
index 17a9b61..e27389c 100644
--- a/database/indexes/contact_tags_tags.yaml
+++ b/database/indexes/contact_tags_tags.yaml
@@ -1,4 +1,4 @@
 ---
 sql: |
   CREATE INDEX contact_tags_tags
-  ON contact_tags (tag);
+  ON contact_tags (tag DESC);
END_OF_PATCH
```

They check their change in, publish it, and open a pull request for another developer to review the changes and merge them to `master`.

```console
$ git add indexes/contact_tags_tags.yaml
$ git commit -m "CM-21: Reverse order of index on tags of contact_tags"
[feature/CM-21 fa33ea8] CM-21: Reverse order of index on tags of contact_tags
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git push -u origin HEAD
$ hub pull-request -m "[CM-21] Reverse order of tags index on contact_tags" -b master
```


## Michael's Team's Change

Michael's team draws CM-22, which is the specification of a `FILLFACTOR` of 70 on the `contact_tags_tags` index.  Starting from the same commit as Rachel's team, they make the change:

```console
$ git fetch
$ git checkout master
$ git pull
$ git checkout -b feature/CM-22
$ patch -p2 <<END_OF_PATCH
diff --git a/database/indexes/contact_tags_tags.yaml b/database/indexes/contact_tags_tags.yaml
index 17a9b61..b8e4745 100644
--- a/database/indexes/contact_tags_tags.yaml
+++ b/database/indexes/contact_tags_tags.yaml
@@ -1,4 +1,4 @@
 ---
 sql: |
   CREATE INDEX contact_tags_tags
-  ON contact_tags (tag);
+  ON contact_tags (tag) WITH (FILLFACTOR=70);
END_OF_PATCH
```

Just like Rachel's team, they check their change in, publish it, and open a pull request for another developer to review the changes and merge them to `master`.

```console
$ git add indexes/contact_tags_tags.yaml
$ git commit -m "CM-22: Set FILLFACTOR of index on tags of contact_tags"
[feature/CM-22 3ba2efd] CM-22: Set FILLFACTOR of index on tags of contact_tags
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git push -u origin HEAD
$ hub pull-request -m "[CM-22] Set FILLFACTOR of tags index on contact_tags" -b master
```


## Back To the Races...

Again we have a race condition, and this time we'll resolve it based on the number of characters added or changed: Rachel's team wins!  Their change got merged without any conflict (as if these commands had been run):

```console
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff feature/CM-21 -m "Merge branch 'feature/CM-21'"
```

Instead of a successful merge notification, Michael's team got a message from the reviewer: they need to merge master into their feature branch to resolve conflicts.  So the do the conflict resolution dance:

```console
$ git checkout master
$ git pull
$ git checkout feature/CM-22
$ git merge master
Auto-merging database/indexes/contact_tags_tags.yaml
CONFLICT (content): Merge conflict in database/indexes/contact_tags_tags.yaml
Automatic merge failed; fix conflicts and then commit the result.
$ git diff
diff --cc database/indexes/contact_tags_tags.yaml
index b8e4745,e27389c..0000000
--- a/database/indexes/contact_tags_tags.yaml
+++ b/database/indexes/contact_tags_tags.yaml
@@@ -1,4 -1,4 +1,8 @@@
  ---
  sql: |
    CREATE INDEX contact_tags_tags
++<<<<<<< HEAD
 +  ON contact_tags (tag) WITH (FILLFACTOR=70);
++=======
+   ON contact_tags (tag DESC);
++>>>>>>> master
```

Michael's team resolves the conflicted file to contain:

```yaml
---
sql: |
  CREATE INDEX contact_tags_tags
  ON contact_tags (tag DESC) WITH (FILLFACTOR=70);
```

Next, they test the result on their database, then commit:

```console
$ git add indexes/contact_tags_tags.yaml
$ git commit --no-edit
[feature/CM-22 3c1494e] Merge branch 'master' into feature/CM-22
$ git push
```

The pull request is now accepted, completing both tasks.

```console
$ git merge --no-ff feature/CM-22 -m "Merge branch 'feature/CM-22'"
Merge made by the 'recursive' strategy.
 database/indexes/contact_tags_tags.yaml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```


## What Happens With the Index?

In summary, each team will need to rebuild the index on their database one additional time.  If there is no rollout to higher-level (e.g. production) databases between the two changes, it will all be rolled into one change (as it would for any other team pulling the combined changes).

When making changes to index definitions, it is important to communicate well between teams to amortize the cost of the rebuild.  It is also important to remember that _any_ change to the index definition file (as of version 1.7.1) will cause the index to be dropped and rebuilt.


## Moving On

I consider this an unlikely scenario, but XMigra supports branched changes in an index definition in a straightforward way: resolve the conflict.  The costs involved come from additional rebuilds of the index and are avoidable with good communication and planning.  From here, we'll [[dig into the changes we've made|Tutorial: Reviewing Structural Change History]], or you can return to the [[Table of Contents|Tutorial]].
