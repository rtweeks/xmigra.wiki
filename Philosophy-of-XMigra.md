XMigra follows the Unix tool philosophy of "Do One Thing and Do It Well," and
aims to **generate smart scripts for changing a database's schema**.  This 
gives rise to a list of things XMigra _does not_ do:

* It does not read from the database.
* It does not dynamically generate SQL for changing database structures<sup>[1](#declgen_sql)</sup>.
* It does not directly execute SQL against the database.
* It does not parse SQL.
* It does not molly-coddle code in the database (user defined functions,
  stored procedures, and views).
* It does not drop an index to restore it with the same definition.

Additionally, XMigra prioritizes:

* Accepting migration source in the server-native variety of SQL
* Behaving helpfully when merge conflicts occur



## No Reads from the Database

XMigra is a file-based tool.  It reads files and, optionally, writes files.
At this time, only the `init` command accepts input from the console.  In some
ways, this limits the capabilities of the tool.  But there are advantages to
this approach:

* Because everything is based on files, XMigra works very well with version
  control systems.
* The machine it runs on does not need any connection to the database on which
  the script will be run.
* If you use the tool, you will not have to configure it's connection to the
  database.<sup>[2](#modifying_no_config)</sup>
* The scripts generated are reviewable.  Wherever possible, XMigra uses the
  SQL provided in the source files without change.<sup>[3](#changes_for_transactionality)</sup>



## No Dynamically Generated SQL for Changing the Structure

XMigra keeps its own metadata in the `xmigra` schema/namespace within the
database.  These are the only structures XMigra will itself generate SQL to
modify.  Even those changes are not generated dynamically -- they are
statically built into the XMigra program itself.

The SQL generated dynamically by XMigra only:

* Checks whether a source-provided section of SQL needs to run.
* Checks that an *access* or *index* script has created the object it is
  obligated to create.
* Records the changes the generated script has made.
* Records the changes that will be necessary to upgrade to a different release
  branch.

These statements either query data or store data in the `xmigra` schema --
but do not make structural changes to the database.  Thus, **all structural
changes are stored in version control** (either of your project or of XMigra).

XMigra does sport a "declarative support system" (`structure/declarative`) for
tracking the current structure of (and, for opted-in tables, suggesting
change-effecting SQL for) database objects managed by migrations.  While XMigra
does dynamically generate SQL when making a suggestion for effecting a delta in
one of these files, that SQL _requires_ manual acceptance.



## No Direct Execution of SQL

Direct execution of SQL by a schema management tool has several pitfalls:

* The tool needs a configured connection to the database.  In a system
  designed according to the principle of least privilege, the account used to
  execute schema changes will have to be different than the web application's
  account (which should only have CRUD access -- or maybe as little as CR).
* Compliance (especially Sarbanes-Oxley) is a complication, as the tool will
  need to record the scripts it runs separately from actually running them.
  When organizational policy requires DBAs to review the scripts before they
  are executed, some tools that touch the database directly and haven't made
  additional provision for a script generation function will be unable to
  meet these requirements.
* With tools that generate some or all of the SQL that is executed, your
  organization becomes dependent on the correctness and quality of the tool's
  implementation.  With some such tools (e.g. ActiveRecord::Migrations) there
  will not even be a chance to review the SQL statements to be executed.  Even
  when review is an option, understanding how updates to the tool impact the
  generated code can be work-intensive.
* Failure of the tool during active modification of the database could result
  in an unexpected or undetermined state of the database requiring intense
  recovery work.

XMigra avoids all of these problems by focusing exclusively on generating
a single, composite upgrade script for your database.  The script can be
audited for correctness or for compliance.  It has _rollback on failure_
semantics as strong as the RDBMS's ability to implement and execute in its
native SQL dialect.  And, possibly best of all, there is no need to configure
connections to the database in order to generate the upgrade scripts.



## No SQL Parsing

SQL is a complex language with many variations, and parsing it offers many
opportunities to make errors -- especially in the areas of comments, string
literals, and quoted identifiers.  The team maintaining this tool also does
not have the time available to build or maintain a parser for even a single
flavor of SQL.  Thus, this tool joins together SQL gleaned from the source
files and generated by the program but never tries to interpret any SQL in
the source files.

Also, since XMigra does not understand the structure of the SQL you provide
in source files, there is no way XMigra can make opaque changes to what is
injected into the upgrade script for execution on the server.  XMigra treats
the source-provided SQL as opaque text to be passed on to the RDBMS with
little to no modification.<sup>[3](#changes_for_transactionality)</sup>



## No Molly-Coddling of Code in the Database

All major RDBMSs existing today allow definition of some kinds of persistent
data access procedures and/or computed or logical views in the database (data
access artifacts or DAAs).  One pertinent and often overlooked aspect of
managing schema migrations is that these artifacts _contain no significant
amount of data_.  Thus, dropping and recreating these artifacts does not
require any appreciable amount of time.  In fact, frequently dropping and
recreating DAAs is a good way to ensure that additional permissions and
dependencies are not accumulating on them without formal recognition.

XMigra thoroughly adopts this approach -- mostly out of a desire for
simplicity.  In order to avoid the business of parsing any SQL, XMigra
would need the artifact definition broken into pieces (e.g. name, parameters,
body) to be stitched together as both definition and alteration statements,
where the one to be run would be decided by the previous existence of the
artifact.  Requiring such a segmentation and abstraction of the SQL runs
strongly against XMigra's philosophy of specifying schema changes in
RDBMS-native SQL.

An additional benefit of XMigra's upgrade script sequence (which first drops
all previously created DAAs, then applies migrations, and finally creates all
DAAs in the schema source) helps to guarantee that structural components of
the database are not dependent on DAAs, since the DAAs don't exist at the time
the migrations are run.  As XMigra imposes no constraints on the SQL
constituting a migration, the non-existence of the DAAs (especially views and
functions) is the only way to prevent reference to them by the structures
created in the migration SQL.



## No Gratuitous Index Recreation

Where code in the database is efficient to replace regularly, the same cannot
be said of indexes.  Index creation (and even, to some extent, deletion) on a
large table can easily be a time-intensive operation, proportional or
supralinear to the number of records in the table.  XMigra makes provision to
create or re-create an index only when the definition is newly introduced or
changed, avoiding unnecessary processing.  This is currently implemented as
"the SQL defining the index is not changed at all," and does not parse to the
SQL token level.



## Most Database Modification Code in Raw SQL

SQL was developed as an expresive language for managing databases and each
RDBMS embellishes on the standard SQL syntax for its own specific needs.  This
language will typically be capable of every allowed manipulation possible for
the database, and XMigra has no desire to reinvent that wheel.

Also, when most of the changes are in straight SQL, copying from the source
file to your ad-hoc-database-client-of-choice or vice-versa is
trivial.<sup>[4](#filename_metavar_in_access_artifacts)</sup>



## Helpful Merge Conflict Behavior

With many database migration management systems, merge conflicts are
fighter-jet-hits-the-mountain catastrophes; the advice is to avoid them at
all costs.  This does not, however, mesh nicely with modern programming best
practices or the needs of highly responsive teams because it introduces a
blocking dependency between distinct tasks that both need to modify the
database: one has to wait until the other completes work or risk a grisly
mess.

XMigra was designed from the beginning to have helpful behavior when merge
conflicts occur.  Because it treats code as code, merges to stored procedures,
user defined functions, and views don't stomp on each other but behave like
code merges.  XMigra also supplies the `unbranch` command to deal
intelligently with merges that result in a branched migration sequence.



## TL; DR

XMigra tries to do the most it can to support high-efficiency development
while placing the fewest burdens on developers -- totally in line
with the Unix tools philosophy.

-----

<span style="font-size: smaller">
<a name="declgen_sql">1</a>: XMigra contains a facility for generating
basic SQL from deltas on a file describing the structure of a database
table.  The generated code is always placed in a file that includes a
warning about "suggested command sequence" which will prevent generation
of an upgrade script, requiring manual modification even to test the
resulting SQL.
</span>

<span style="font-size: smaller">
<a name="modifying_no_config">2</a>: If you are just modifying the sources
(e.g. adding new migrations, defining views, etc.), you will not need to
configure _anything_ about the server; the server type and any RDBMS
specific settings will already be established, even if you have never before
run the tool from the machine you are working on.
</span>

<span style="font-size: smaller">
<a name="changes_for_transactionality">3</a>: Some systems, such as Microsoft
SQL Server, require the SQL from the source files be rendered as string
literals in order to achieve the transactionality XMigra aims to provide.
This involves escaping any apostrophes in the source SQL by doubling them.
</span>

<span style="font-size: smaller">
<a name="filename_metavar_in_access_artifacts">4</a>: XMigra breaks this
priority mildy by supporting a _filename metavariable_ in stored procedure,
user defined function, and view definitions.  This is _supported_, and not
_required_, to simplify renaming of these constructs.  XMigra also provides a
subcommand (`render`) for generating the SQL from these as they will appear in
the upgrade script.
</span>