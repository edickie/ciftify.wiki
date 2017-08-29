## Prerequisites

Before building recon-all qc pages you will need to:

1. Run Freesurfer's recon-all on your dataset
2. Run fs2hcp.py on your dataset to convert your data to cifti format.

## Running cifti_vis_recon-all

cifti_vis_recon_all is run in two steps:
1. the *snaps* step is used to create qc images for one subject
   + this step needs to be repeated for each subject in your dataset
2. the *index* step is used to write summary html pages where all subjects from your dataset can be viewed together
   + this step is very fast, but requires the outputs of the first "snaps" step.

In addition, this process can/should be run in two *QCmodes* these represent two different transforms of your data.
1. *native*: your data in "native" space
2. *MNIfsaverage32k*: your data in MNItransformed space
    + **note**, even if you are not going to analyse data in this space I recommend looking this view for QC because
      1. All subjects will be oriented in the same way, which makes common failures easier to spot.
      2. Certain common failures (i.e. brain masking issues) be exaggerated by the MNI transform, also making them easier to identify.

## Generating snaps for one subject

Assuming your `HCP_DATA` folder contrains outputs of fs2hcp.py organised like this.

```
/path/to/my/HCP_DATA
├── subject_01
├── subject_02
...
└── subject_n
```
We would run generate QC outputs for `subject_01`, after setting the HCP_DATA environment variable using the following command.

```
export HCP_DATA=/path/to/my/HCP_DATA   ## set the HCP_DATA environment variable
cifti_vis_recon_all snaps MNIfsaverage32k subject_01
```

To run all subjects in the dataset and then build the index..

```
export HCP_DATA=/path/to/my/HCP_DATA   ## set the HCP_DATA environment variable

## make a subject list
subject_list=`cd ${HCP_DATA}; ls -1d subject*`

## make snaps for all subjects
for subject in ${subject_list}; 
  do
  cifti_vis_recon_all snaps MNIfsaverage32k ${subject}
done
 
## make the index pages
cifti_vis_recon_all index MNIfsaverage32k
```

## Optional Arguments

Alternatively, the `HCP_DATA` directory location can be specified as an optional argument

```
cifti_vis_recon_all snaps MNIfsaverage32k --hcp-data-dir /path/to/my/HCP_DATA subject_01
```

By default, the qc visualizations will be written to a folder called `qc_<QCmode>` inside the `HCP_DATA` directory. Alternatively, the location of qc outputs can be set using the `--qcdir` option

```
cifti_vis_recon_all snaps MNIfsaverage32k --qcdir /path/to/my/qc_outputs subject_01
```


## A little fancier, running on a cluster using gnu-parallel

cifti-vis-recon-all is pretty input-output intensive. Which tends to make everything slower on a large cluster. (and cluster administrators very mad at you).  So this script uses "Ramdisk" on scinet to write a bunch of the files to RAM, which make scinet much happier.

```sh
#!/bin/bash
#PBS -l nodes=1:ppn=8,walltime=5:00:00
#PBS -j oe

#load the epitome enviroment
module load gnu-parallel/20140622
source ${HOME}/myscripts/abide/ciftify_env_nodatapaths.sh
module load ImageMagick ## required by QC page generator

export SUBJECTS_DIR=${SCRATCH}/myproject/FSout/
export HCP_DATA=${SCRATCH}/myproject/hcp/

## get the subjects list from the HCP_DATA list
cd ${HCP_DATA}
subjects=`ls -1d 5????_*` ## EDIT THIS LINE with pattern for your subject ids

## Add a projectname to the output directory
projectname="myprojectname" ## EDIT THIS LINE with your projectname

###############
## this part is bash magik for creating a tmp directory that get's deleted if/when the job dies

tmpdir=$(mktemp --tmpdir=/dev/shm -d tmp.XXXXXX)

function cleanup_ramdisk {
    echo -n "Cleaning up ramdisk directory ${tmpdir} on "
    date
    rm -rf ${tmpdir}
    echo -n "done at "
    date
}

#trap the termination signal, and call the function 'trap_term' when
# that happens, so results may be saved.
trap cleanup_ramdisk EXIT

####################

# This part write all the QC snaps and html pages to tmp directory...than tars is all up and copies it to the file system

for qcmode in "native" "MNIfsaverage32k"; do
  ## run the QC - note it's a little faster because we are running the snaps generation in parallel across subjects
  qcdir="qc_${projectname}_${qcmode}"
  parallel -j 4 "cifti_vis_recon_all snaps ${qcmode} --qcdir ${tmpdir}/${qcdir} {}" ::: $subjects
  cifti_vis_recon_all index ${qcmode} --qcdir ${tmpdir}/${qcdir}

  ## move the data from the ramdisk back to HCP_DATA
  cd ${tmpdir}
  tar -cf ${HCP_DATA}/${qcdir}.tar ${qcdir}/
  rm -r ${tmpdir}/${qcdir}
  cd ${HCP_DATA}
done
```