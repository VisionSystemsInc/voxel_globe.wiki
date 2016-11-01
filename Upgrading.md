# Updating #

TODO: add more text

Updating can be a very complicated process, and can mean a variety of things

1. Updating from one version of Voxel Globe to a newer version
2. Updating the python packages
3. Updating javascript libraries
3. Updating the core infrastructure libraries

## Updating Voxel Globe ##

1. `git pull {remote} {branch}`, typically this is `git pull upstream sattel_integration`, but this varies depending on your setup
2. If you have edited a submodule, you need to commit the submodule, and merge it in. If you are **not** editing a submodule, then you need to update them with `git submodule update`.
3. `just sync`

## Updating python packages ##

1. `just update-python-requirements`
2. `just build`
3. `just push`

## Updating javascript libraries ##

Editing `lib_infos` in `voxel_globe/static_common/deploy.py` and adding files in same dir

## Updating infrastructure ##

Mostly editing `.Dockerfile`s
