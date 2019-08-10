This step assumes you've been through the tutorial up through [[altering a view|Tutorial: Alter a View]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.


## Cloning Around

In an earlier topic, I briefly touched on [[the benefits of the filename metavariable|Tutorial: Create a View#renaming-the-access-artifact]].  This essentially explained the process for renaming a view (or other access artifact) but let's look at the functionality a little more deeply.

While a project with established access artifacts is unlikely to want to make wholesale naming changes, one scenario likely to occur is creating a copy of an existing artifact under a new name with some slight modifications.  Without XMigra, this process would involve (1) getting a copy of the original definition script, (2) saving it under a different name, (3) changing the name of the object created in the script, and (4) making the additional changes that were the reason for this process.  If the filename metavariable is used, XMigra removes two of those steps, leaving just (1) copy the `.yaml` file to a different name and (2) make the desired modifications to the object definition.

Because XMigra imposes the discipline of having each view, function, or stored procedure defined in its own file, version control systems have an easy time tracking this clone-and-modify operation (inherently with Git and easily with Subversion if `svn cp` is used to make the copy).  While looser systems often state that scripts _should_ only modify one artifact, maintenance of that rule often slips, which makes it difficult to track where a change to one of the related scripts ought to be propagated.

As a side note, the filename metavariable is also beneficial when initially creating the artifact: this is the point in the development process at which the name of the artifact and the file in which it is defined are most likely to decohere.  By putting the name in only one place, XMigra helps eliminate artifact definitions in files with unrelated names.


## Our Very Own Dolly-the-Sheep

Let's say we find a frequent need to look up all contacts at one company and we want to separate the implementation from the `contact_fullnames` view.  We can copy that view and make some modifications:

```console
$ cp access/contact_fullnames.yaml access/company_contacts.yaml
$ git add access/company_contacts.yaml
$ git commit -m "Copy contact_fullnames view as company_contacts"
$ patch -p2 <<END_OF_PATCH
--- a/database/access/company_contacts.yaml
+++ b/database/access/company_contacts.yaml
@@ -4,12 +4,10 @@ sql: |
   CREATE VIEW [{filename}]
   AS SELECT
     id,
-    first_name,
-    last_name,
     company,
-    phone,
-    email,
     COALESCE(first_name || ' ', '') || last_name as full_name,
-    COALESCE(last_name || first_name, last_name, company) as sort_key
-  FROM contacts;
-
+    phone
+  FROM contacts
+  WHERE company IS NOT NULL
+  AND last_name IS NOT NULL
+  AND phone IS NOT NULL;
END_OF_PATCH
$ git add access/company_contacts.yaml
$ git commit -m "Update the definition of company_contacts view"
```

or (if you use Subversion)

```console
$ svn cp access/contact_fullnames.yaml access/company_contacts.yaml
$ patch -p2 <<END_OF_PATCH
--- a/database/access/company_contacts.yaml
+++ b/database/access/company_contacts.yaml
@@ -4,12 +4,10 @@ sql: |
   CREATE VIEW [{filename}]
   AS SELECT
     id,
-    first_name,
-    last_name,
     company,
-    phone,
-    email,
     COALESCE(first_name || ' ', '') || last_name as full_name,
-    COALESCE(last_name || first_name, last_name, company) as sort_key
-  FROM contacts;
-
+    phone
+  FROM contacts
+  WHERE company IS NOT NULL
+  AND last_name IS NOT NULL
+  AND phone IS NOT NULL;
END_OF_PATCH
$ svn commit -m "Define company_contacts view"
```

We've created a file with some level of shared history -- which I've done here explicitly with Subversion and more circuitously with Git.  We can view the history with `git log --follow -C --name-status -- access/company_contacts.yaml` or `svn log access/company_contacts.yaml`, according to your choice of version control system.

## Moving On

This chapter concludes the basics of straight-line-history modifications to a database.  From here, we'll move on to looking at how multiple branches impact the source file structure and development process, first considering [[impacts of multiple branches on access artifacts|Tutorial: Changes in the "access" Directory (Branched)]] or you can head back to the [[Table of Contents|Tutorial]].
