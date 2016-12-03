In the previous demo for pdf_maker we showed how to use the code to produce a clustering-z in it's simplest form. On this page we discuss some of the additional outputs can be used in post-processing the data, estimating covariances, and combining results from different surveys/survey patches into one clustering redshift estimate.

**bootstrap_samples and output_bootstrap_file**

These two flags are very important for estimating covariances both for the reference redshift bins of a single clustering-z and the covariance between different clustering-z from the same survey.

output_bootstraps_file writes the individual spatial-bootstrap realizations computed inside pdf_maker to a file for later use. This array of bootstrap realizations can be used to create a statistical covariance estimate of the clustering-z. Keep in mind that this is only a statistical estimate of the covariance and will suffer from the biases associated with such estimates. This is especially true for small surveys where it is only possible to use a small number of spatial regions.

One may also want to use these bootstraps to estimate the covariance between different clustering-z estimates from the same survey. This requires forcing different bootstrap realizations to be the same between different runs of pdf_maker. This can be done by specifying a file in the bootstrap_samples flag that contains ids for the regions to use in each bootstrap realization. For example in 8 regions this file will look like:

    0 1 2 3 4 5 6 7
    3 7 1 6 1 5 2 4
    ...
    ...
    7 7 7 4 2 1 5 5

and so on. By using the same file for different runs of pdf_maker the bootstrap realizations will be consistent for each run and thus comparable for the purpose of estimating covariances.

**output_region_pickle_file**

The Python pickle file output by this flag contains intermediate products for computing the over-density in region for each reference redshift bin. This is essentially the data that is bootstrapped over when running the code. These outputs can be used by the utility program [combine_region_pickes.py](https://github.com/morriscb/The-wiZZ/blob/master/utility_programs/combine_region_pickles.py) which runs a spatial bootstrapping using the input pickle files. This is useful for separating large area surveys into smaller batches for computation and combining them later into a the full survey. It also can be used to combine different surveys and areas in a given survey that are covered by different spectra. For instance, a photometric survey may be completely covered by one spectroscopic survey but may have smaller areas within that have deeper spectra. Such sub-data should be run separately and combined later. 