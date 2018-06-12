# Importing CIF files

CIF files are imported into the database using the cifimport utility

```shell
docker run -it --rm \
  -v /path/to/archive/directory:/archives \
  -e POSTGRESDB="postgres://dbuser:dbpassword@dbhost/dbname?sslmode=disable&connect_timeout=3" \
  area51/nrod-cif \
  cifretrieve \
  -files /archives/pending
```

where:
* The /archives volume must point to either a local directory or a docker volume that keeps the archive of cif files populated by the [[cifretrieve|RetrieveCif]] utility. Alternatively this could be a directory containing CIF files that have been manually downloaded
* The POSTGRESDB environment variable contains the [connection string](https://godoc.org/github.com/lib/pq#hdr-Connection_String_Parameters) for the PostgreSQL database
* -files sets the filename containing the names of the CIF files to import. Alternatively you can provide these individually on the command line.

The first time you run this will take some time, more so when importing the weekly full CIF. Don't worry if you see "CIF too old" in the output, this simply means you have already imported that CIF file.