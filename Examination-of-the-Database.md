Here's the breakdown of the example DB:

```
# Construccion Table
       Column       |          Type          | Collation | Nullable |                 Default
--------------------+------------------------+-----------+----------+------------------------------------------
 id                 | integer                |           | not null | nextval('construccion_id_seq'::regclass)
 geom               | geometry(Polygon,4326) |           |          |
 OBJECTID           | integer                |           |          |
 CODIGO             | character varying      |           |          |
 TERRENO_CODIGO     | character varying      |           |          |
 TIPO_CONSTRUCCION  | character varying      |           |          |
 TIPO_DOMINIO       | character varying      |           |          |
 NUMERO_PISOS       | integer                |           |          |
 NUMERO_SOTANOS     | integer                |           |          |
 NUMERO_MEZANINES   | integer                |           |          |
 NUMERO_SEMISOTANOS | integer                |           |          |
 ETIQUETA           | character varying      |           |          |
 IDENTIFICADOR      | character varying      |           |          |
 CODIGO_EDIFICACION | character varying      |           |          |
 CODIGO_ANTERIOR    | character varying      |           |          |
 SHAPE.AREA         | double precision       |           |          |
 SHAPE.LEN          | double precision       |           |          |
 wkt                | text                   |           |          |
```

Terreno Table:

```
     Column      |          Type          | Collation | Nullable |               Default
-----------------+------------------------+-----------+----------+-------------------------------------
 id              | integer                |           | not null | nextval('terreno_id_seq'::regclass)
 geom            | geometry(Polygon,4326) |           |          |
 OBJECTID        | integer                |           |          |
 CODIGO          | character varying      |           |          |
 CODIGO_ANTERIOR | character varying      |           |          |
 SHAPE.AREA      | double precision       |           |          |
 SHAPE.LEN       | double precision       |           |          |
 wkt             | text                   |           |          |
```

Workshop Table:

```
 Column |           Type            | Collation | Nullable |                     Default
--------+---------------------------+-----------+----------+-------------------------------------------------
 id     | integer                   |           | not null | nextval('workshop_20170210_id_0_seq'::regclass)
 geom   | geometry(MultiPoint,4326) |           |          |
 codigo | character varying(20)     |           |          |
 fuente | character varying(50)     |           |          |
 wkt    | text                      |           |          |
```

Spacial Reference System:

```
                    Table "public.spatial_ref_sys"
  Column   |          Type           | Collation | Nullable | Default
-----------+-------------------------+-----------+----------+---------
 srid      | integer                 |           | not null |
 auth_name | character varying(256)  |           |          |
 auth_srid | integer                 |           |          |
 srtext    | character varying(2048) |           |          |
 proj4text | character varying(2048) |           |          |
```

Once you have the database set up, you can view this by doing...

```shell
$ postgres --username=<username>
<username>=# \c lasflores
lasflores=# \dt --list tables
lasflores=# \d construccion --list construccion table
```

Knowing the layout of the table helps us write the schema's for the data
import from SQL to Solr. Here's an example of a document we might
derive from the `construccion` table:

```xml
  <document name="construction">
    <entity name="construccion" query="select * from construccion">
      <field column="id" name="id" />
      <field column="geom" name="geometry" />
      <field column="OBJECTID" name="objectID" />
      <field column="TERRENO_CODIGO" name="terrenoCodigo" />
      <field column="TIPO_CONSTRUCCION" name="tipoConstruccion" />
      <field column="TIPO_DOMINIO" name="tipoDominio" />
      <field column="NUMERO_PISOS" name="numeroPisos" />
      <field column="NUMERO_SOTANOS" name="numeroSotanos" />
      <field column="NUMERO_MEZANINES" name="numeroMezanines" />
      <field column="NUMERO_SEMISOTANOS" name="numeroSemisotanos" />
      <field column="ETIQUETA" name="etiqueta" />
      <field column="IDENTIFICADOR" name="identificador" />
      <field column="CODIGO_EDIFICACION" name="codigoEdificacion" />
      <field column="CODIGO_ANTERIOR" name="codigoAnterior" />
      <field column="SHAPE.AREA" name="shapeArea" />
      <field column="SHAPE.LEN" name="shapeLen" />
      <field column="wkt" name="wellKnownText" />
    </entity>
  </document>
```