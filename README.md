# physics-commons-data

Data files that accompany my submissions to [Physics Commons](https://github.com/OpenRSI-Foundation/physics-commons) and are too large for the materials folder of a submission (limit 5 MB per file).

- The files are published as **release assets**, not in the git tree. Each release belongs to one submission: the tag is the problem number, with the revision number for files added in a revision (for example `PC-011530-rev2`).
- Each release has a `SHA256SUMS.txt` that lists the SHA-256 checksum of every file together with its path inside the submission folder.
- The submission on the Physics Commons issue tracker links to its release and explains how the files are used. Its materials folder contains `data-files/fetch_data.sh`, which downloads the files to the paths the code expects and checks the checksums.

## License

Each file is covered by the license stated in the submission it belongs to. Files derived from public datasets (for example climate-model output or observational records) keep the terms of those datasets; the submission describes the sources and how the files were produced from them.
