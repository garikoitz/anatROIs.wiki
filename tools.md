# Available tools

We already packed several segmentation tools in anatROIs.
With these tools, it is possible to obtain several different ROIs out of the box.

## Existing tools for parcellation and segmentation
1. [Hippocampal segmentation](https://surfer.nmr.mgh.harvard.edu/fswiki/HippocampalSubfields)
2. [Thalamic segmentation]((https://freesurfer.net/fswiki/ThalamicNuclei))
3. [Brainstem segmentation](https://surfer.nmr.mgh.harvard.edu/fswiki/BrainstemSubstructures)
4. [Neuropythy](https://github.com/noahbenson/neuropythy): visual cortex parcellation
5. [aparc2009 parcellation](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation)

## Create your own parcellations
You can add new parcellation files as annotation files and anatROIs will obtain the individual subjects space volumetric gray-matter ROIs for you. They can be:
* Existing atlas in Freesurfer's fsaverage space you download
* Manual drawings you do in top of Freesurfer's inflated fsaverage brain
* ROIs you obtained from fMRI analyses
