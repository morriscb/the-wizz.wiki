On this page we will create a masked catalog with our new STOMP Map from the [STOMP Map tutorial](https://github.com/morriscb/The-wiZZ/wiki/STOMP-Maps) and the catalogs provided at 

    https://drive.google.com/open?id=0Bysu9CZjf24zRjd6VGJ1NjVIYnc

First we need to mask the catalog with our new STOMP Map. We can do this with the utility_program stomp_mask_catalog.py. The command for our data looks like

    python ~/src/The-wiZZ/utility_programs/stomp_mask_catalog.py --stomp_map=COSMOS30_X_zCOSMOS_BRIGHT.map --n_regions=8 --input_fits_file=COSMOS30_iband_2009_good_objects.fits --output_fits_file=COSMOS30_iband_2009_good_objects_stomp_masked_nregion8.fits --ra_name=ra --dec_name=dec

This is the version of the catalog we will use from now on. Since it is masked by the data we can do fancy things with the redshift recovery. Note the command requesting the number of regions. This splits up the area of the STOMP Map automatically into square-ish, equal area subregions for the spatial bootstrapping that The-wiZZ preforms in order to compute its errors. This number should always be at minimum 8 and should either represent the number of unique pointings in the survey or number of regions should be taken such that each region is a given area TOTAL_AREA / n_regions ~ 1.0 deg^2 for instance. This number needs to be matched between this call to create a masked catalog and the number of regions produced in pair_maker.py

Now we can start up The-wiZZ, pair_maker.py as such

    python ~/src/The-wiZZ/pair_maker.py --stomp_map=COSMOS30_X_zCOSMOS_BRIGHT.map --n_regions=8 --target_sample_file=zCOSMOS_BRIGHT_v3.5_spec_FLAG34_FLAG134.fits --target_ra_name=ra --target_dec_name=dec --target_redshift_name=z --unknown_sample_file=COSMOS30_iband_2009_good_objects_stomp_masked_nregion8.fits --unknown_ra_name=ra --unknown_dec_name=dec --unknown_index_name=id --min_scale=3,30,100 --max_scale=30,300,600 --n_randoms=10 --output_pair_hdf5_file=COSMOS30_iband_2009_The-wiZZ_nregion8.hdf5

We now have everything we need to use pdf_maker.py and produce a recovery.

As an aside is should be pointed out that the Rahman et al. 2015 "cleaning step" can be preformed as a pre-processing step on the reference sample of spectra before before using pair_maker.py.