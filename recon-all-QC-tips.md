# Looking at cifit_vis_recon_all outputs

We will start with the outputs from "MNIfsaverage32k" qcmode. In these views, the surfaces have been transformed into MNI space using FSL fnirt.  

This is actually quite useful for visual QC because:
1. All subjects are oriented the same way - which makes outliers easier to spot.
2. Some errors in tissue classification will get exaggerated by the MNI transform - making them easier to spot here.  

## My QC workflow

If the qc pages are on your local system you can view them using your browser

```sh
firefox /path/to/hcp/data/qc_MNIfsaverage32k/index.html
```
My QC workflow is:
1. Scroll through the [CombineView Index Pages](#the-combined-qc-view)
   + if any image looks odd, click on that subject to view the [single subject view](#single-subject-view) and investigate further
2. Scroll through the [Sagittal Surface Outline View](#the-sagittal-surface-outline-view)
   + if any image looks odd, click on that subject to view the [single subject view](#single-subject-view) and investigate further

Throughout this process. Make notes about any poor scans in a separate document. 

## Single Subject View

The single subject views shows all snapshots taken from this subject in one page. The views are (from top to bottom). 

1. **aparc**: A surface reconstruction (medial and lateral views)
2. **SurfOutlineAxial**: Axial anatomical slices with the surfaces shown (white surface - blue, pial surface - lime green)
3. **SurfOutlineCoronal**: Coronal anatomical slices with the surfaces shown  (white surface - blue, pial surface - lime green)
4. **SurfOutlineSagittal**:  Sagittal anatomical slices with the surfaces shown (white surface - blue, pial surface - lime green)
5. **CombinedView**: the surface reconstruction on top of the anatomical. Lateral (L and R) and Dorsal and Vental views.
![singlesubjectview](https://github.com/edickie/docpics/blob/master/recon-all-qc/SingleSubject_demoview.png?raw=true)

## The combined QC view

This index page shows the surface reconstruction of the brain (labeled using the aparc atlas) with the T1w Image. You see the brain from the 1) Left Side, 2) Right Side 3) Top View 4) Bottom View

Every line is a separate subject. The freesurfer subject ID is printed below the image. To look at any subject in more detail - click on the image.

![CombineView](https://github.com/edickie/docpics/blob/master/recon-all-qc/CombinedView_demo.png)

In the image above all subjects pass visual QC.

### Examples of QC fails 

If recon-all did not finish. The surface files might not exist... so they are not plotted.  
![didnotfinish](https://github.com/edickie/docpics/blob/master/recon-all-qc/combineview_didnotfinish.png?raw=true)

A completely black image may be seen is recon-all failed very early in the pipeline..
![black](https://github.com/edickie/docpics/blob/master/recon-all-qc/aparc.png?raw=true)
For a very poor quality anatomical. The surface will look shrivelled up.
![really bad](https://github.com/edickie/docpics/blob/master/recon-all-qc/combined_kindask.png?raw=true)

Sometimes when brain masking fails during recon-all in a part of the brain, than area of the brain will be stretched strangely in the underlying image. (image to come)

If the gray matter is missing part of the occipital lobe, the back of the brain will look split apart on the bottom view (far right)
![bad occipital](https://github.com/edickie/docpics/blob/master/recon-all-qc/combined_backbad.png?raw=true)


## The Sagittal Surface Outline View

The is the second place to look. Like the Combined View - index page, here we see one line per subject, with the the Freesurfer subject id printed below. Also, like all index pages, you can go to the single subject view by clicking on any subject's image.
  
![SagView](https://github.com/edickie/docpics/blob/master/recon-all-qc/SagOutline_demoView.png?raw=true)

In the above image, all of the participants pass visual QC.

#### Examples of QC fails 

A key place to look are the two temporal poles. Surface reconstruction in these area can fail.
![temporalpole](https://github.com/edickie/docpics/blob/master/recon-all-qc/largetemporalpoleloss.png?raw=true)

![jaggedsaggitall](https://github.com/edickie/docpics/blob/master/recon-all-qc/temporalpole_orjaggedfrontal.png?raw=true)
For this participant, the surface reconstruction in the aparc view looks jagged (especially in the orbital frontal cortex)
![jaggedfrontal](https://github.com/edickie/docpics/blob/master/recon-all-qc/jagged_frontal_pole.png?raw=true)

#### Examples of QC - not ideal

The temporal pole is not ideal.

![righttemporalpole](https://github.com/edickie/docpics/blob/master/recon-all-qc/anothertemporalpole.png?raw=true)
![temporalpole](https://github.com/edickie/docpics/blob/master/recon-all-qc/maybe_temporal_pole_off.png?raw=true)
![sligthoff](https://github.com/edickie/docpics/blob/master/recon-all-qc/temporalpole_slightoff.png?raw=true)


