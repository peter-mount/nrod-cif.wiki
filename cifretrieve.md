# cifretrieve

A utility for retrieving CIF files from NROD and maintaining an archive of the retrieved files

# Command Line Arguments

Argument | Description | Required
-------- | ----------- | --------
-d | The archive directory | Yes
-o | Filename to write the suggested CIF files to import | Optional
-user | The NROD username if the NRODUSER environment variable is unset | Yes
-password | The NROD password if the NRODPASS environment variable is unset | Yes
-full | Enable/Disable retrieval of the weekly full CIF file | Optional
-update | Enable/Disable retrieval of the daily update CIF files | Optional

# -d path
The archive directory. This directory will contain the retrieved CIF files in a directory structure consisting of the year / month / cif files. For example:
```
2018/06/06-update.cif.gz
2018/06/07-update.cif.gz
2018/06/08-full.cif.gz
2018/06/08-update.cif.gz
2018/06/09-update.cif.gz
2018/06/10-update.cif.gz
2018/06/11-update.cif.gz
```

# -o filename
This is optional & if set will write to the given filename the suggested list of CIF files to perform an import.
```
/archives/2018/06/08-full.cif.gz
/archives/2018/06/08-update.cif.gz
/archives/2018/06/09-update.cif.gz
/archives/2018/06/10-update.cif.gz
/archives/2018/06/11-update.cif.gz
```
Note: If this file contains a full import it will always be the first one in the list.

# -full
This enables/disables retrieval of the weekly full CIF file. By default it's enabled so to disable it you need to provide it as `-full=false`

# -update
This enables/disables retrieval of the daily update CIF files. By default it's enabled so to disable it you need to provide it as `-update=false`
