# Running fs2hcp User guide

will convert any freeserfer output directory into an HCP (cifti space) output directory

```
Usage:
fs2hcp --FSpath=${SUBJECTS_DIR} --HCPpath=${HCP_DATA} --subject=<subid>`

Arguments:
  $SUBJECTS_DIR      The freesurfer subjects directory (usually set to the ${SUBJECTS_DIR} environment variable)
  $HCP_DATA          The hcp data directory (usually set to the ${HCP_DATA} environment variable)
  subid              The subject id to convert
```

## fs2hcp outputs

fs2hcp will result in an hcp folder structure of almost 200 files.  The folder structure has two top levels

* **T1w**: images and surfaces in "native" space
* **MNINonlinear**: images and surfaces that have been transformed to the MNI template using FSL's fnirt

 