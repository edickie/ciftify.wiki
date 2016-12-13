
 ## A little fancier, running on a cluster using gnu-parallel

cifti-vis-recon-all is pretty input-output intensive. Which tends to make everything slower on a large cluster. (and cluster administrators very mad at you).  So this script uses "Ramdisk" on scinet to write a bunch of the files to RAM, which make scinet much happier.

```sh
#!/bin/bash
#PBS -l nodes=1:ppn=8,walltime=5:00:00
#PBS -j oe

## set the site variable here
SITE='Utah'

#load the epitome enviroment
module load gnu-parallel/20140622
source ${HOME}/myscripts/abide/ciftify_env_nodatapaths.sh
module load ImageMagick ## required by QC page generator

export SUBJECTS_DIR=${SCRATCH}/CORR/FSout/${SITE}
export HCP_DATA=${SCRATCH}/CORR/hcp/${SITE}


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

## get the subjects list from the HCP_DATA list
cd ${HCP_DATA}
subjects=`ls -1d 5????_*`

for qcmode in "native" "MNIfsaverage32k"; do
  ## run the QC - note it's a little faster because we are running the snaps generation in parallel across subjects
  qcdir="qc_${SITE}_${qcmode}"
  parallel -j 4 "cifti-vis-recon-all snaps ${qcmode} --qcdir ${tmpdir}/${qcdir} {}" ::: $subjects
  cifti-vis-recon-all snaps ${qcmode} --qcdir ${tmpdir}/${qcdir}

  ## move the data from the ramdisk back to HCP_DATA
  cd ${tmpdir}
  tar -cf ${HCP_DATA}/${qcdir}.tar ${qcdir}/
  rm -r ${tmpdir}/${qcdir}
  cd ${HCP_DATA}
done
```