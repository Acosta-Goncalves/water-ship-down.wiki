# How to change the bathymetry: adding sea grid-cells

## 1. Changing MOM's topography .nc file
To change the bathymetry on the ACCESS-OM2 model, you'll need to change the `topog.nc` input file, which contains the topography (or bathymetry in this case) of the model.

To obtain the original `topog.nc` file, look into the `config.yaml` file of your project. For example,  the _1 degree model_ file can be found at:
`/g/data/ik11/inputs/access-om2/input_236a3011/mom_1deg`.
Similar folders exist for the _0.25 & 0.1 resolutions_ within the `input_236a3011` folder.

The `topog.nc` file does not contain any **lon-lat coordinates**, only depth data on a 360x300 grid. If you need lon-lat coordinates to know where to change the topography, they can be "imported" from any `ocean_grid.nc` output file. For example, it can be found at:
`/g/data/hh5/tmp/cosima/access-om2/1deg_jra55_ryf9091_kds50_july_bkd/output001/ocean`.
The .nc file contains the `xt_ocean` (lon) & `yt_ocean` (lat) coordinates that can be copied into the `topog.nc` file for accurate topographic changes. For example, using xArrays on python you could code something like:
```
ds_ocean_grid = xr.open_mfdataset('ocean_grid.nc')
ds_topog = xr.open_dataset('topog.nc')

ds_topog = ds_topog.assign_coords({'xt_ocean':ds_ocean_grid.coords['xt_ocean']})
ds_topog = ds_topog.assign_coords({'yt_ocean':ds_ocean_grid.coords['yt_ocean']})
```
It's worth looking at the OM2 model description paper by [Kiss et al. 2019](https://doi.org/10.5194/gmd-2019-106) for details on the grid (tripolar over 65°N, increased resolution to 1/3° within 10 degrees of the Equator, and 1° Mercator elsewhere).

At this point, you should **make the necessary bathymetry changes** within `topog.nc`, submerging land under water as necessary.

## 2. Changing the associated land–sea masks
Since the input `topog.nc` file has been changed, MOM's & CICE's land-sea masks will also need to be changed to match the new topography, so both models can exchange data over the new sea grids. The **topog2mask** script will create the corresponding CICE mask file (`kmt.nc`) and MOM mask file (`ocean_grid.nc`).

Download _topogtools_ via:
```{bash}
git clone https://github.com/COSIMA/topogtools.git
```
This [repository](https://github.com/COSIMA/topogtools) contains a simple python script (`topog2mask.py`) that will create the matching land–sea masks through the command:
`./topog2mask.py topog.nc kmt.nc ocean_mask.nc`

Note that the above  are the **new mask files** that will be replacing the old versions with the old bathymetry (i.e. the syntax of the command is:
`./topog2mask.py input-new-topography-file output-new-cice-mask-file output-new-mom-mask-file`)

## 3. Place the new .nc files in a local directory
Make a copy in your working directory of the `cice_1deg` & `mom_1deg` input folders specified in your `config.yaml` file. For example, they can be located in `/g/data/ik11/inputs/access-om2/input_236a3011`.
Replace the 3 original .nc files (`topog.nc`, `ocean_mask.nc` for MOM, and `kmt.nc` for CICE) with your new versions.

Then, specify in `config.yaml` the location of the new `cice_1deg`& `mom_1deg` folders. For example:

`input: /g/data/e14/ag9076/om2/mom_1deg_new`

## 4. Change OASIS's remappings
The OASIS coupler is in charge of feeding CICE with the correct atmospheric forcings. To do this, OASIS remaps the atmosphere grid into the corresponding CICE grid, which by default masks out the atmospheric forcings over land. Thus, OASIS will feed the model 0's over every land point, which can result on a **division-by-zero** runtime error:
```
forrtl: error (73): floating divide by zero
Image              PC                Routine               Line     Source            
cice_auscom_360x3  0000000000946921  Unknown               Unknown  Unknown 
cice_auscom_360x3  0000000000944A5B  Unknown               Unknown  Unknown 
cice_auscom_360x3  00000000008F2874  Unknown               Unknown  Unknown 
cice_auscom_360x3  00000000008F2686  Unknown               Unknown  Unknown 
cice_auscom_360x3  0000000000870CB9  Unknown               Unknown  Unknown 
cice_auscom_360x3  000000000087B669  Unknown               Unknown  Unknown
libpthread-2.12.s  00002B46BBEF07E0  Unknown               Unknown  Unknown 
cice_auscom_360x3  0000000000455BD7  ice_atmo_mp_atmo_         352  ice_atmo.f90 
cice_auscom_360x3  00000000006001A8  ice_step_mod_mp_s         395  ice_step_mod.f90 
cice_auscom_360x3  000000000040FD4E  cice_runmod_mp_ci         348  CICE_RunMod.f90 
cice_auscom_360x3  000000000040C887  MAIN__                     60  CICE.f90 
cice_auscom_360x3  000000000040C81E  Unknown               Unknown  Unknown
libc-2.12.so       00002B46BC320D20  __libc_start_main     Unknown  Unknown 
cice_auscom_360x3  000000000040C729  Unknown               Unknown  Unknown
```
This error signals that the `namcoupler` configuration file has the **incorrect remapping weight file**, masking the new sea. You'll need to include a new `patch.nc` file that has already unmasked all land.

OASIS uses the remapping weight files `rmp_jra55_cice_conserve.nc` & `rmp_jra55_cice_smooth.nc` as specified for each field in the ATMOSPHERE --->>> ICE section of `namcouple`. You'll need to re-create them with the script `make_remap_weights.sh`, which can be found in the `access-om2/tools` directory. (If you cannot find this folder, you'll need to download the access-om2 source code from github via `git clone --recursive https://github.com/COSIMA/access-om2.git`)

The script needs to be run from a path where `./mom_1deg` folder contains MOM's input files `ocean_hgrid.nc` & `ocean_mask.nc` (with the new mask). You'll also need access to the `JRA55-do` data directories, and the `yatm_1deg` directory (which you can reference, or copy from `/g/data4/ik11/inputs/access-om2/input_236a3011/yatm_1deg` into this same path). 

For 1 degree resolution, the script can be run as a batch job. Update the .sh file to point to your local folders, for example: 

`../access-om2/tools/make_remap_weights.py ./ /g/data/ua8/JRA55-do/RYF/v1-3/ ./yatm_1deg/ --atm JRA55 --ocean MOM1 --npes 16`

Then execute it with:
`./make_remap_weights.sh`

For resolutions higher than 1 degree, instead of running the script as a batch job it'll need to be sent to the queue (it uses many more resources & memory). This can be done simply with:

`qsub make_remap_weights.sh`

The script produces the `JRA55_MOM1_conserve.nc` & `JRA55_MOM1_patch.nc` remapping weights files that must be copied into a `/commmon_1deg_jra55` input directory, and then referenced in `config.yaml`. For example:
```
# Model configuration
name: common
model: access-om2
input: /g/data/e14/ag9076/om2/common_1deg_jra55
```
In the `namcoupler` file of your control directory, replace every occurrence of the **smooth** file (`rmp_jra55_cice_smooth.nc`) for the **patched** file (`JRA55_MOM1_patch.nc`), and the same for the `_conserve.nc` file references. For example:
`../INPUT/rmp_jra55_cice_smooth.nc dst` to `../INPUT/JRA55_MOM1_patch.nc dst`. 
(There should be 9 replacements in total).

## 5. The End
The configuration should now be ready to run without a hitch. Run a `payu setup` to check that all input folders' paths are correct, and follow it with a `payu sweep` to prepare the run. Fingers crossed!

If the model runs unstable & crashes within 5 minutes (temperature, salinity, or velocities out of range, for example), some additional tweaking of the model configuration will be required:

`/ocean/input.nml` — the `min_thickness` of the `ocean_topog_nml` must be changed from 1.0e-3 to 1.0

`/ice/cice_in.nml` — `ndtd` in `setup_nml` must be changed from 5 to 1
