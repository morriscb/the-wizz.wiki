Now that we've created the a HDF5 data file with the pair_maker.py portion of The-wiZZ we can start thinking about creating clustering redshifts for sub-samples of this catalog. In this example we'll be creating clustering-z for a sample selected in photometric redshift with z=0.3-0.5.

First off, we need to select this sub-sample from the fits file we used to create the HDF5 data file. That is

    COSMOS_iband_2009_good_objects_stomp_masked_nregion8.fits

Using your favorite catalog manipulation tool, cut our a sample selection on the photometric redshift column as

    0.3 <= zp_best < 0.5

and save it to a file. I've chosen the name COSMOS_iband_2009_good_objects_stomp_masked_nregion8_z0.3t0.5.fits. Now we have everything we need to create a clustering-z for this sample.

Using this sub-sample we run the pdf_maker portion of The-wiZZ with the following command

    