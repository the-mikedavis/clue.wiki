First, download the [Postgres JDBC](https://jdbc.postgresql.org/download.html).
JDBCs interface databases and Java. Install Solr first too. Go to that directory.

```shell
$ bin/solr create_core -c lasflores
```

This will create a new Solr Core for named "lasflores." Cores have their own
indices and configuration files. It's an atomic project. The core is stored
in `/path/to/solr/downloadfolder/server/solr/lasflores`. Inside there there's
a `conf` directory and a `data directory. `data` holds the index, `conf` the
configurations. The main file to edit is the `solrconfig.xml` in `conf`.
First, though, go to `http://localhost:8983/solr/#/`. You'll notice under the
cores section that _lasflores_ is now a core.

Now open up the `solrconfig.xml` in a text editor. Add these two lines where
you see all the `<lib... />` tags:

```xml
<lib dir="${solr.install.dir:../../../..}/dist/" regex="solr-dataimporthandler-\d.*\.jar" />
<lib dir="${solr.install.dir:../../../..}/dist/" regex="postgresql-\d.*\.jar" />
```

The first retrieves the jar for the DataImportHandler. That allows imports from
sources like SQL databases, email servers and HTTP requests. The second is the
aforementioned JDBC. Proceed to put that into the right folder:

```shell
$ cd /path/to/solr/download/folder/server/solr/dist
$ mv ~/Downloads/postgresql-42.2.2.jar .
```

Now everything's in the right place. Refresh the Solr core (in the webpage) to
make sure it's still okay.

```xml
<requestHandler name="/dataimport"
  class="org.apache.solr.handler.dataimport.DataImportHandler">
  <lst name="defaults">
    <str name="config">db-data-config.xml</str>
  </lst>
</requestHandler>
```

This creates the `dataimport` API function. Notice the `db-data-config.xml`
file. It doesn't exist yet. Create it in the `conf` directory. Put this in
it:

```xml
<dataConfig>
  <dataSource driver="org.postgres.Driver"
    url="jdbc:postgresql://localhost:5432/lasflores"
    user="michael"
    password="postgres" />
  <document></document>
</dataConfig>
```

Fill it out with your credentials. The empty `document` section is for
SQL stuff. Since we haven't completely filled out the database yet, it's
hard to say exactly what'll go in here.

Refresh the core and make sure it hasn't fallen apart yet.