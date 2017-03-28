fs2hcp.py will convert any freesurfer recon-all output folder into an HCP style folder structure.

This is adapted from sections of Human Connectome Projects Minimal Processing Pipeline described [in this article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3720813/) and [available in this github repo](https://github.com/Washington-University/Pipelines/releases). 

The Minimal Processing Pipeline scripts require that a minimum number of HCP standard acquisitions (i.e. T1w, High Resolution T2w, etc) are present. fs2hcp.py has been adapted from these scripts to convert ANY freesurfer output into an HCP like folder structure.  It also output less intermediate (unnecessary) files in the process and does standard logging to an fs2hcp.log file.

```
Usage:
  func2hcp.py [options] <Subject>

Arguments:
    <Subject>               The Subject ID in the HCP data folder

Options:
  --hcp-data-dir PATH         Path to the HCP_DATA directory (overides the HCP_DATA environment variable)
  --fs-subjects-dir PATH      Path to the freesurfer SUBJECTS_DIR directory (overides the SUBJECTS_DIR environment variable)
  --resample-LowRestoNative   Resample the 32k Meshes to Native Space (creates additional output files)
  -v,--verbose                Verbose logging
  --debug                     Debug logging in Erin's very verbose style
  -n,--dry-run                Dry run
  -h,--help                   Print help
```

## Required Inputs

Three arguments are required for fs2hcp.py to run:
+ The freesurfer `SUBJECTS_DIR` is the top directory structure holding all freesurfer outputs for a sample. It can be defined either by setting the `$SUBJECTS_DIR` environment variable or using optional `--fs-subjects-dir` argument
+ The `HCP_DATA` directory is top directory holding the HCP outputs. It can be defined either by setting the `$HCP_DATA` environment variable or using the optional `--hcp-data-dir` argument
+ The subject id of the participant to process. I needs to match the folder name for that subject within the freesurfer `SUBJECTS_DIR`. 

## Usage Examples

Run fs2hcp after defining environment variables

```sh
export SUBJECTS_DIR=/path/to/freesurfer/outputs
export HCP_DATA=/path/for/hcp/outputs            ## will be created by fs2hcp if is does not exist
fs2hcp.py Subject001
```

Running the same command without first defining environment variables
```sh
fs2hcp.py --fs-subjects-dir /path/to/freesurfer/outputs --hcp-data-dir /path/for/hcp/outputs Subject001
```
