# Content Changes

This page describes how to make updates to track content on the browser. Throughout this guide, I will use the BBQS859 strain as an example, but replace that strain name with others for generalized commands.

## Adding Raw Data

Raw data for each track is stored in the `raw/` directory of each organism. For consistency, any additional raw data that we use to build tracks should go in this folder of the appropriate organism.

## Running Track Setup Scripts

To improve security on the server, track setup scripts are located in my home directory, `/home/bencap/jbrowse_track_building`. Navigate to this directory to run setup scripts, then copy data to the appropriate web directory for tracks to display correctly.

## Updating Gene Tracks

1. Navigate to `/home/bencap/jbrowse_track_building` and add any new raw data to the appropriate `raw/` directory in the web documents.
2. Build the gene tracks from the appropriate `.gff` file using a command similar to the one below:
```
flatfile-to-json.pl --gff path/to/my.gff --trackType CanvasFeatures --trackLabel BBQS859
```
3. This command will output a set of files to `data/tracks/BBQS859`. With regard to burkholderia genomes, you should see two directories - one for each chromosome.
4. We can then copy the new data to that same directory in the `/web/docs` tree - overwriting the old data
```
cp -r ./data/tracks/<name of track>/* /web/docs/bbqs_master/data/tracks/BBQS859
```
5. Reload the browser to ensure the files copied successfully.

## Updating Psuedogene Tracks

1. Navigate to `/home/bencap/jbrowse_track_building` and add any new raw data to the appropriate `raw/` directory in the web documents.
2. Build the pseudogene tracks from the appropriate `.bed` file using a command similar to the one below
```
python3 bin/bed_to_json.py --in /web/docs/bbqs_master/raw/bbqs859_chr1.pseudo_for_browser.bed --out trackData_pseudogenes.json --chunk pse --strain BBQS859
```
for pseudogenes, we have one file for each chromosome, so you will have to run the command again with the file containing data on the second chromosome:
```
python3 bin/bed_to_json.py --in /web/docs/bbqs_master/raw/bbqs859_chr2.pseudo_for_browser.bed --out trackData_pseudogenes.json --chunk pse --strain BBQS859
```
3. Verify the appropriate tracks `pse-0.json` and `trackData_pseudogenes.json` exist in the output data directory.
4. Copy these files to the production data directory with 
```
cp data/tracks/BBQS859/NZ_QPEQ01000001.1/pse-0.json /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000001.1
cp data/tracks/BBQS859/NZ_QPEQ01000001.1/trackData_pseudogenes.json /web/docs/bbqs_master/data/tracks/BBQS859/NZ_QPEQ01000001.1
```
5. Repeat the above for the chromosome 2 data.
6. Reload the browser.

## Updating Island Tracks


## Updating Horizontally Transferred Gene Tracks


## Updating Secretion System Tracks


## Generic Documentation for Adding New Tracks


## Common Issues:

```
FileNotFoundError: [Errno 2] No such file or directory: 'data/tracks/BBQS859/NZ_QPEQ01000001.1/trackData_pseudogenes.json'
```
This error indicates the python script could not find a viable output path for the data. Simply run
```
mkdir data/tracks/BBQS859/NZ_QPEQ01000001.1
```
and run the command again.

