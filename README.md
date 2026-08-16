# Gemcitabine Adsorption on Fe/Cu-Doped Chitosan-Functionalized Carbon Nanotube

Computational study of the adsorption of the anticancer drug **gemcitabine** on a carbon nanotube surface functionalized with chitosan and doped with iron and copper.

## Computational Environment

- Software: Gaussian 16
- VM: 32 CPU cores
- RAM: 128 GB
- Operating system: Ubuntu
- Primary computational method: Gaussian quantum-chemical calculations

## Project Structure

The project is organized by calculation type. Each calculation has its own input and output directory.

```text
gemcitabine-cnt-chitosan/
│
├── inputs_counterpoise/
│   ├── chitosan/
│   │   ├── counterpoise_cu_chitosan.gjf
│   │   └── counterpoise_fe_chitosan.gjf
│   └── drug/
│       ├── counterpoise_cu_drug.gjf
│       └── counterpoise_fe_drug.gjf
│
├── outputs_counterpoise/
│   ├── chitosan/
│   └── drug/
│
├── inputs_scan/
│   └── ...
│
├── outputs_scan/
│   └── ...
│
├── .gitignore
└── README.md
