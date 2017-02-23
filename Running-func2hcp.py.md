**func2hcp**
  + Will project a nifti functional scan to a cifti .dtseries.nii in that subjects hcp analysis directory
  + The subject's hcp analysis directory is created by runnning fs2hcp on that participants freesurfer output
  + will do fancy outlier removal to optimize the mapping in the process and then smooth the data in cifti space

## Some examples

Running fs2hcp.py when you have after defining an `HCP_DATA` environment variable

Inputs:
 + **func.nii.gz**: the input (4D) preprossed fMRI data file (in nifti format)
 + **subject**: the subject id (in the hcp folder) 
   + corresponds to the name of folder inside the `HCP_DATA` directory for that subject
   + *Note: The HCP folder for this subject should have already been created using fs2hcp.py!!*
 + **NameOffMRI**: an output prefix for the fMRI data in the HCP folder
 + **SmoothingFWHM**: the FWHM for the smoothing kernel

Outputs (default settings):
The main output is a cifti dtseries.nii file ending with the following naming, in the following location within the HCP folder directory

```
<HCP_DATA>
└── <subject>
    └── MNINonLinear
        └── Results
            ├── <NameOffMRI>
                ├── <NameOffMRI>_Atlas_s<SmoothingFWHM>.dtseries.nii
                ├── <NameOffMRI>.nii.gz
                ├── func2hcp.log
                └── native
                    ├── mat_EPI_to_T1.mat
                    └── mat_EPI_to_TAL.mat
```
```sh
export HCP_DATA=/path/to/top/hcp/directory/
func2hcp.py <func.nii.gz> <Subject> <NameOffMRI> <SmoothingFWHM>
```