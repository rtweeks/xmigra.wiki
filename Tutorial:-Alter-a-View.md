This step assumes you've been through the tutorial up through [[permission assignment|Tutorial: Assign Permissions]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.


## Ch-ch-ch-changes!

After a security debacle centering on release of sensitive data, we have a new mandate on database design from management: no query (including view definitions) may use `*` for column selection.  We need to update our `contact_fullnames` view.  It turns out we don't use mailing address information when we are querying this view, so we'll leave those fields out.

**Hint:** The diff below can be applied using `patch -p2`

```Diff
diff --git a/database/access/contact_fullnames.yaml b/database/access/contact_fullnames.yaml
index 8b4c7c3..2f43c98 100644
--- a/database/access/contact_fullnames.yaml
+++ b/database/access/contact_fullnames.yaml
@@ -3,7 +3,12 @@ define: view
 sql: |
   CREATE VIEW [{filename}]
   AS SELECT
-    *,
+    id,
+    first_name,
+    last_name,
+    company,
+    phone,
+    email,
     COALESCE(first_name || ' ', '') || last_name as full_name,
     COALESCE(last_name || first_name, last_name, company) as sort_key
   FROM contacts;
```

We apply those changes (and save the file, if you did it manually) and we're ready to generate a new development script.  `git add access/contact_fullnames.yaml && git commit && git push` and we're ready to generate a new production script.


## Let's Bask in the Awesomeness Here

All we had to do was change a file, and XMigra picks up that this view needs a new definition at the next rollout.  Also, because this change is to the same file in which the view was previously defined, to the version control system it looks like a code edit -- we'll see more about that when we look at [[merging changes to access artifacts (like views)|Tutorial: Changes in the "access" Directory (Branched)]] -- but for now it means we could get an easy change history on this view's definition.  And, since the file is under version control, it makes it easy to share our proposed changes with other developers for review, something that often does not happen for database access artifacts.


## Moving On

XMigra makes changing the definition of an access artifact trivially simple -- just edit it's SQL definition; the only commands to run are those to get the changes committed to version control, like any other file in the project.  Next we'll look at what is involved in [[cloning and modifying an access artifact|Tutorial: Create a Modified Clone of a View]], or you can go back to the [[Table of Contents|Tutorial]].
