Welcome to the Brain_3DPrint wiki!

Extract the brain 🧠 surface from T1-weighted images using Freesurfer and print it with a 3D printer.

1. Format conversion.  
The raw data from the MRI scanner is in DICOM format. We would like to convert to the NIfTI format which is more flexible and sampler for manipulation. One of the most commonly used tools is [dcm2niix](https://github.com/rordenlab/dcm2niix)

`dcm2niix -o ~/3Dprint/S01 -f T1w.nii.gz  ~/data/raw/S01`
