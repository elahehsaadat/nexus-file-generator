# NeXus/HDF5 File Generator for Electron Microscopy

A Jupyter Notebook prototype for generating NeXus/HDF5 files from electron microscopy metadata using the NXem application definition.

## Overview

The notebook explores three related workflows:

- Parse an NXDL XML definition and create a corresponding HDF5 group and dataset hierarchy.
- Read Tescan Amber X microscopy images and instrument metadata from TIFF files or PNG images with companion HDR headers.
- Map selected instrument metadata into NeXus paths and generate a combined microscopy data file.

This project uses the scientific NeXus data format, not the unrelated NEXUS format used in phylogenetics.

## Repository layout

- [Nexus_file_Creation.ipynb](Nexus_file_Creation.ipynb): schema parsing, metadata mapping and file generation.
- [example_files/](example_files/): example microscopy image, header and generated NeXus output.

## Getting started

```bash
git clone https://github.com/elahehsaadat/nexus-file-generator.git
cd nexus-file-generator
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyter numpy h5py lxml tifffile imageio pillow nexusformat
jupyter notebook Nexus_file_Creation.ipynb
```

Obtain the appropriate `NXem.nxdl.xml` definition from the [NeXus definitions repository](https://github.com/nexusformat/definitions). Set the notebook's XML and image paths to the local files, for example `example_files/tescan_image.png`. Keep the companion HDR file beside the PNG image. Choose a separate output path to avoid overwriting the example output.

## Scope and limitations

This is an exploratory research prototype. It creates a NeXus-style hierarchy with placeholder values and applies instrument-specific metadata mappings. Full schema compliance and generalization to other instruments have not been established by this repository.

For a related interactive metadata-mapping workflow, see [FAIR NeXus GUI](https://github.com/elahehsaadat/fair-nexus-gui).

## License

See [LICENSE](LICENSE).
