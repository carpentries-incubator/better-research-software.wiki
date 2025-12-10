This document contains the steps for creating a release of the lesson on GitHub and publishing it to Zenodo. 

The DOI for all lesson versions: [https://doi.org/10.5281/zenodo.12666088](https://doi.org/10.5281/zenodo.12666088).

## Prepare the repository

- Ensure the materials are complete and ready for release.

## Create a GitHub release

- Commit all final changes and push to the main branch (or merge from the dev branch if in use).
- Go to the repository’s [Releases tab on GitHub](https://github.com/carpentries-incubator/better-research-software/releases).
- Click Draft a new release.
- Tag the release - normally we use the following notation for release labels "beta-MMMYYYY" (e.g. beta-Nov2024) 
- Write a very short description/release notes summarising key changes.
- Publish the release.

## Archiving the release on Zenodo

- GitHub–Zenodo integration is already set up, so Zenodo will automatically archive the release and assign a DOI.
- Check Zenodo to ensure the release appears as expected and that the metadata (title, authors, description, license) is correct.

## Citation information

- Update the [CITATION.cff](https://github.com/carpentries-incubator/better-research-software/blob/main/CITATION.cff) file - e.g. add missing authors, update the release version.
- Check that README.md includes the Zenodo DOI for all versions (and not the previous one)
- Update citation info in README.md as authors may have changed - copy the citation info for the latest version from Zenodo

## Communicate the release

- Share the DOI and GitHub release link as needed (e.g. in publications, presentations, or project websites).