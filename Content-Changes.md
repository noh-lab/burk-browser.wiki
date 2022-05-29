# Content Changes

This page describes how to make updates to track content on the browser

## Adding Raw Data

Raw data for each track is stored in the `raw/` directory of each organism. For consistency, any additional raw data that we use to build tracks should go in this folder of the appropriate organism.

## Running Track Setup Scripts

To improve security on the server, track setup scripts are located in my home directory, `/home/bencap/jbrowse_track_building`. Navigate to this directory to run setup scripts, then copy data to the appropriate web directory for tracks to display correctly.

## Updating Gene Tracks

1. Navigate to `/home/bencap/jbrowse_track_building` and add any new raw data to the appropriate `raw/` directory in the web documents.
2. Build the gene tracks from the appropriate `.gff` file using a command similar to the one below:
```
flatfile-to-json.pl --gff path/to/my.gff --trackType CanvasFeatures --trackLabel <name of track>
```
3. This command will output a set of files to `data/tracks/<name of track>`. With regard to burkholderia genomes, you should see two files - one for each chromosome.
4. Remove the existing gene files that exist in the strain you are replacing. For instance if we are working with the `BBQS859` strain, we might run
```
rm -r `/web/docs/bbqs_master/data/tracks/BBQS859/*`
```
5. After the old data is cleared out, copy the new data to that same directory with
```
cp -r ./data/tracks/<name of track>/* /web/docs/bbqs_master/data/tracks/BBQS859
```
6. Reload the browser to ensure the files copied successfully.

## Updating Psuedogene Tracks


## Updating Island Tracks


## Updating Horizontally Transferred Gene Tracks


## Updating Secretion System Tracks


## Generic Documentation for Adding New Tracks

