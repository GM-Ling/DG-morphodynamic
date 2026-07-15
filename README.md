# DG_morphodynamic_WWR
# Inputs and Results for the DG Morphodynamic Model

This archive, `Inputs_and_Results_DG_morphodynamic_model_WWR.zip`, contains the input files and representative numerical results used for the numerical examples of the discontinuous Galerkin shallow-water Exner morphodynamic model.

The archive is organized into five example folders:

```text
Inputs_and_Results_DG_morphodynamic_model_WWR/
├── examples.1_Hydrodynamic/
├── examples.2_Morphodynamic/
├── examples.3_Kinoshita1974/
├── examples.4_Sine-generated/
└── examples.5_Niyodo/
```

## Folder description

### `examples.1_Hydrodynamic`

This folder contains the input files and results for the hydrodynamic benchmark case.
The case is used to examine the shallow-water flow solver and the treatment of slip-wall boundary conditions.

### `examples.2_Morphodynamic`

This folder contains the input files and results for the morphodynamic benchmark case.
The case is used to evaluate the coupled shallow-water and Exner equations and the resulting bed-elevation changes.

### `examples.3_Kinoshita1974`

This folder contains the input files and results for the meandering-channel benchmark based on the Kinoshita-type experimental configuration.
The case is used to investigate bar migration, bar stabilization, and the influence of channel planform geometry on morphodynamic evolution.

### `examples.4_Sine-generated`

This folder contains the input files and results for the sine-generated channel case.
The case is used to examine the model behavior in an idealized meandering channel with a prescribed sinusoidal planform.

### `examples.5_Niyodo`

This folder contains the input files and results for the field-scale Niyodo River application.
The case is used to demonstrate the applicability of the model to a real river geometry and to assess the predicted bed-elevation changes under field-scale conditions.

## Contents

Depending on the example, each folder may include:

* computational mesh files;
* model input files;
* parameter and boundary-condition files;
* numerical output files;
* post-processing data;
* representative visualization files or figures.

The files are provided to support reproducibility of the numerical examples and to facilitate comparison with the results reported in the associated manuscript.

## Notes

The archive is intended for research and academic use.
Some result files may be large because they contain time-dependent numerical output.
The exact file names and formats may differ among examples depending on the corresponding computational setup.

## Citation
The archived version of this repository is available on Zenodo:
https://doi.org/10.5281/zenodo.21381350

When using these data, please cite the associated manuscript:

```text
[Guoming Ling et al.], [A depth-averaged discontinuous Galerkin morphodynamic model with orthogonal bubble function-based boundary treatment], [Journal], [Year].
```

If a DOI is assigned to this archive, please also cite the corresponding dataset DOI.

## Contact

For questions regarding the dataset or numerical examples, please contact:

```text
Guoming Ling
Kyushu University
Email: gling@doc.kyushu-u.ac.jp
```

