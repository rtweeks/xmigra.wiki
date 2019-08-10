This step assumes you've been following the tutorial up through [[dealing with branched changes in the "indexes" directory|Tutorial: Changes in the "indexes" Directory (Branched)]].

All commands run here are run in the `database` subdirectory of the Git working copy set up for this tutorial.

## Looking Under the Hood

Occasionally it will be necessary to work with the exact SQL XMigra would run for defining a view, user defined function, or stored procedure.  As mentioned in an earlier chapter, XMigra provides a command to accomplish this: `xmigra render`.

You can use `xmigra render` on any file in the `access` subdirectory, whether or not it uses the filename metavariable; the SQL will be written to STDOUT and can be redirected as desired.

```console
$ xmigra render access/company_contacts.yaml
CREATE VIEW company_contacts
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

Although this is a minor tool in the toolkit, it applies several aspects of the environment to the `.yaml` file: extracting the `sql` section, looking up the filename metavariable in the `database.yaml` (if defined), and substituting occurrences of the filename metavariable in the SQL.  While not all of these will be critical for every XMigra project, application of all of these (plus any modifications in the future, or any changes applied by plugins) makes any "plumbing" incorporating this functionality more reliable in the long run.

## Moving On

XMigra is not secretive about what SQL will be used to create the access artifacts defined in the `access` directory; `xmigra history` provides it exactly as the database will process it, modifications from plugins, substitution of filename metavariable, and all.  From here, you can go on to the topic of [[release branch upgrade scripts|Tutorial: Branch Upgrades]] or return to the [[Table of Contents|Tutorial]].
