## func2hcp

  + Will project a nifti functional scan to a cifti .dtseries.nii in that subjects hcp analysis directory
  + The subject's hcp analysis directory is created by runnning fs2hcp on that participants freesurfer output
  + will do fancy outlier removal to optimize the mapping in the process and then smooth the data in cifti space


## Inputs

 + **func.nii.gz**: the input (4D) preprossed fMRI data file (in nifti format)
 + **subject**: the subject id (in the hcp folder) 
   + corresponds to the name of folder inside the `HCP_DATA` directory for that subject
   + *Note: The HCP folder for this subject should have already been created using fs2hcp.py!!*
 + **NameOffMRI**: an output prefix for the fMRI data in the HCP folder
 + **SmoothingFWHM**: the FWHM for the smoothing kernel

### Outputs (default settings):

The main output is a cifti dtseries.nii file ending with the following naming, in the following location within the HCP folder directory

```
<HCP_DATA>
└── <subject>
    └── MNINonLinear
        └── Results
            ├── <NameOffMRI>
                ├── <NameOffMRI>_Atlas_s<SmoothingFWHM>.dtseries.nii  # the cifti output!
                ├── <NameOffMRI>.nii.gz                               # the MNI transformed func.nii.gz
                ├── func2hcp.log                                      # a useful log 
                └── native
                    ├── mat_EPI_to_T1.mat                # the linear transform to the native T1w image
                    └── mat_EPI_to_TAL.mat               # the linear transform to the MNI template
```

## Some examples

#### 1. the default

Running fs2hcp.py when you have after defining an `HCP_DATA` environment variable

```sh
export HCP_DATA=/path/to/top/hcp/directory/
func2hcp.py <func.nii.gz> <Subject> <NameOffMRI> <SmoothingFWHM>
```
#### 2. Without an HCP_DATA environment variable

```sh
func2hcp.py --hcp-data-dir /path/to/top/hcp/directory/ <func.nii.gz> <Subject> <NameOffMRI> <SmoothingFWHM>
``` 

## Specifying settings for the transform to MNI space

fs2hcp.py (by default) takes an input in "native" space. It uses FSL's FLIRT to register the image to the "native" space anatomical, and concatenates these transforms registrations already in the hcp folder (created by fs2hcp.py). The concatenated transforms are applied to the functional data and data is resampled to 2x2x2mm before projection for the HCP surfaces.

You can use the following options to adjust the registration settings.

#### 1. If your functional data is already in MNI space
  