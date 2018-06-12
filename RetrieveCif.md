# Retrieving CIF files
Retrieving the CIF files including any daily updates is performed by the [[cifretrieve]] utility

```shell
docker run -it --rm \
  -v /path/to/archive/directory:/archives \
  -e NRODUSER="emailaddress@example.com" \
  -e NRODPASS="yourpassword" \
  -u $(id -u) \
  area51/nrod-cif \
  cifretrieve \
  -d /archives \
  -o /archives/pending
```

here:
* NRODUSER & NRODPASS environment variables must contain your credentials in the NROD portal.
* The /archives volume must point to either a local directory or a docker volume that will keep an archive of cif files.
Be aware this will grow daily so archive them or just keep the last few weeks work.
* -u $(id -u) will ensure the files are owned by the user running the utility
* -d is the directory within the container where the archives are kept. This is usually the same volume defined above
* -o defines where a file is written containing the suggested CIF files to import

Running this will generate a file called pending which you can pass to [[cifimport|ImportCif]]

See [[cifimport]] for the available options to this command