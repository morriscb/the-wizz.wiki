A [docker](http://www.docker.com/) image of the-wizz is available for easy distribution and compatibility across all platforms. This allows you to run the-wizz on any system without the need to compile STOMP yourself or have all the necessary python packages, they will all be provided for you within the Docker image.

To get started using the-wizz with Docker, head to [docker.com](http://www.docker.com/) and download the appropriate Docker version for your operating system. If you'd like to lear more about Docker at this point, check out the [documentation page](http://docs.docker.com/).

Now that you have Docker installed we can download and start using the-wizz. First you'll need to download the image to your machine. This can be done with the following command (assuming you have Docker running):

    docker pull morriscb/the-wizz

Now that we have the image installed, the next question is how do we use it to run the-wizz? The simplest way for some users will be interactively. For instance say you'd like to run through the demos from this wiki ([STOMP maps](https://github.com/morriscb/the-wizz/wiki/STOMP-Maps), [Running pair_maker.py](https://github.com/morriscb/the-wizz/wiki/Running-pair_maker.py), [Running pdf_maker.py](https://github.com/morriscb/the-wizz/wiki/pdf_maker.py-demo)) and have downloaded the data from those demos and put them some local directory. We can access that data within the Docker container and use The-wiZZ interactively using the following command:

    docker run -v [your local directory]:/home/data -it morriscb/the-wizz bash

The launches an interactive bash shell within the-wizz docker container. The -v option tells Docker to mount a directory on your local machine into the container at /home/data. -it tells docker to run the-wizz container interactively. bash is the command we would like to run. Using this one could run through the demos from start to finish without ever having to compile STOMP or check that you have the correct python packages installed.

One need not run any of the command interactively, however. If you would like to run the pair_maker.py from its [demo](https://github.com/morriscb/The-wiZZ/wiki/pdf_maker.py-demo) you could use:

    docker run -v [your local directory]:/data morriscb/the-wizz pair_maker.py --stomp_map=data/COSMOS30_X_zCOSMOS_BRIGHT.map --n_regions=8 --reference_sample_file=data/zCOSMOS_BRIGHT_v3.5_spec_FLAG34_FLAG134.fits --reference_ra_name=ra --reference_dec_name=dec --reference_redshift_name=z --unknown_sample_file=/data/COSMOS30_iband_2009_good_objects_stomp_masked_nregion8.fits --unknown_ra_name=ra --unknown_dec_name=dec --unknown_index_name=id --min_scale=3,30,100 --max_scale=30,300,600 --n_randoms=10 --output_pair_hdf5_file=/data/COSMOS30_iband_2009_the-wizz_nregion8.hdf5

The only difference from the command we used perviously is that we have appended data/ in front of all of the data we are loading. pdf_maker.py can be called in a similar way as can the programs within the directory utility_programs.

That's it. No more need to compile STOMP on your own or have intimate knowledge of Python to run the software.