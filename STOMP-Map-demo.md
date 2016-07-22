At the heart of doing any useful analysis with STOMP is the concept of a STOMP Map. A Map is an approximate pixelized representation of area on the sky. STOMP Maps allow for complex masking of galaxy surveys and have connivance methods for estimating the area contained in the full Map or subsections of the Map. They also allow for easy generation of random points over the area of a survey. A Map can be a simple binary mask (0-1 with 1 being observed, unmasked area) or a continuous value Map (where each pixel in the Map stores an arbitrary float value). This can be thought of as similar to a HealPIX map however STOMP stores it's map at variable pixel resolutions to save disk space and allow for faster searches for Map.Contains(object). A Map can be created from various definitions of geometries and from observed objects themselves. This demo will walk you through the creation of a map with various inputs.

**From data points**

Some surveys do not provide an observing or exclusion mask as part of their data release. Why they do this is a question left to the ages but we can at least try to intuit their mask from their object catalogs. The example data we will use here comes from the COSMOS survey and is their i-band detected, 30 band catalog, and the public portion of the zCOSMOS spectroscopic survey. You can find the 2 fits files we will use for creating this mask at the following link

    https://drive.google.com/open?id=0Bysu9CZjf24zbGJDQTl4cGNMZ0U

In this directory you'll find a photometric catalog and a spectroscopic named respectively

    COSMOS30_iband_2009.fits
    zCOSMOS_public_BRIGHT_Flag34_Flag134.fits

We'll be making three maps in total: one for the spectra, one for the unmasked photometric objects, and one for photometric masked objects. The way we will use these Maps is we will intersect the Map derived from the spectra with the unmasked photometric objects and then exclude the Map created by the photometric masked objects. In this way we will create an conservative, approximate mask of the survey area we can use for redshift recovery. We will start with the spectra.

The program we are going to use for this task is called stomp_adapt_map.py which is in the utility_programs directory of The-wiZZ. This code takes in a fits file of object locations, translates these locations into pixels at a fixed resolution and then combines those pixels into a STOMP Map. Our goal here is to chose a pixel size such that the Map has on average >=10 objects per pixel added into the mask. For the spectra file above our command to create this map is

    python ~/src/The-wiZZ/utility_programs/stomp_adapt_map.py --input_fits_file=zCOSMOS_public_BRIGHT_Flag34_Flag134.fits --output_stomp_map=zCOSMOS_public_BRIGHT_Flag34_Flag134_r256.map --ra_name=ALPHA_J2000 --dec_name=DELTA_J2000 --resolution=256
    
The resultant output is

    Creating bounding area...
	Max possible Area: 1.63273534 deg^2
    Creating STOMP map...
	Final Map Area: 1.44858855 deg ^2; Ratio vs bounding box: 0.88721577
	Objects per pixel 19.16975309

which is a pretty good map. 

**From a fits mask**

[TODO]

**From Mangle polygons**

[TODO]