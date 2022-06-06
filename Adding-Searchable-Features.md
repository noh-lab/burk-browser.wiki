This page describes how to allow JBrowse to find and display user loaded features using its native search functionality. 

## Building Searchable Names From GFF Files

1. Navigate to `/home/bencap/jbrowse_track_building` and add any new data to the appropriate `raw/` directory.
2. Run the name generation script with a command similar to the one below:
```
python3 bin/build_gff_names.py --in /web/docs/bbqs_master/raw/PROKKA_06192020.gff --strain BBQS859
```
3. Verify the file `names.txt` was generated in your `./data/tracks/BBQS859/NZ_QPEQ01000001.1/` directory.
4. Copy the new name file to the appropriate data directory with a command like
```
cp ./data/tracks/BBQS859/NZ_QPEQ01000001.1/names.txt /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000001.1
cp ./data/tracks/BBQS859/NZ_QPEQ01000002.1/names.txt /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000002.1
```
5. Reload the browser.

## Building Searchable Names from BED Files

1. Navigate to `/home/bencap/jbrowse_track_building` and add any new data to the appropriate `raw/` directory.
2. Run the name generation script with a command similar to the one below. Note that you should first generate names for the GFF file, as this script appends names:
```
python3 bin/build_bed_names.py --in /web/docs/bbqs_master/raw/bbqs859_chr1.effectors_for_browser.bed --strain BBQS859
```
3. Run the above command for other chromosome.
4. 4. Copy the new name file to the appropriate data directory with a command like
```
cp ./data/tracks/BBQS859/NZ_QPEQ01000001.1/names.txt /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000001.1
cp ./data/tracks/BBQS859/NZ_QPEQ01000002.1/names.txt /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000002.1
```
5. Reload the browser.
