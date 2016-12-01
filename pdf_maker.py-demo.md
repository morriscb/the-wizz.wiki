Now that we've created the a HDF5 data file with the pair_maker.py portion of The-wiZZ we can start thinking about creating clustering redshifts for sub-samples of this catalog. In this example we'll be creating clustering-z for a sample selected in photometric redshift with z=0.3-0.5. Included in the demo files is a Jupyter notebook to run the selection below, produce a clustering-z using The-wiZZ, and plotting the result. Again, you can find the files for this demo at the following web address:

    https://drive.google.com/open?id=0Bysu9CZjf24zRjd6VGJ1NjVIYnc

First off, we need to select this sub-sample from the fits file we used to create the HDF5 data file. That is

    COSMOS30_iband_2009_good_objects_stomp_masked_nregion8.fits

Using your favorite catalog manipulation tool, we cut a sample selection on the photometric redshift column as

    0.3 <= zp_best < 0.5

and save it to a file. I've chosen the name COSMOS30_iband_2009_good_objects_stomp_masked_nregion8_z0.3t0.5.fits. Now we have everything we need to create a clustering-z for this sample.

Using this sub-sample we run the pdf_maker portion of The-wiZZ with the following command:

    python pdf_maker.py --input_pair_hdf5_file=COSMOS30_iband_2009_The-wiZZ_nregion8.hdf5 --pair_scale_name=kpc30t300 --unknown_sample_file=COSMOS30_iband_2009_good_objects_stomp_masked_nregion8_z0.3t0.5.fits --unknown_index_name=id --unknown_stomp_region_name=stomp_region --output_pdf_file_name=COSMOS30_iband_2009_kpc30t300_z0.3t0.5.ascii --z_min=0.01 --z_max=1.5 --z_n_bins=25 --z_binning_type=logspace --use_inverse_weighting --n_processes=2

    