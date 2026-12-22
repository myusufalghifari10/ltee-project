# LTEE variant calling

[![Reproduce](https://github.com/myusufalghifari10/ltee-project/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/myusufalghifari10/ltee-project/actions/workflows/reproduce.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25524909.svg)](https://doi.org/10.5281/zenodo.25524909)

How many differences from the reference genome are visible in three *E. coli*
clones from the Ara-3 population of the Long-Term Evolution Experiment (LTEE)?
At the default minimum read depth, this subset gives **10, 25 and 775** filtered
variants. Stricter filters reduce the counts but preserve their ordering.
These are calls relative to REL606, not a census of every mutation.

Course project by Muhammad Yusuf Al Ghifari ([ORCID](https://orcid.org/0009-0006-8450-1284)).

## Reproduce the results

Install [Pixi](https://pixi.prefix.dev/latest/) and Git. Use Linux x86-64,
macOS (Intel or Apple silicon) or WSL2 on Windows. The full pipeline is not
available on native Windows. An internet connection is needed on first use.

```bash
git clone https://github.com/myusufalghifari10/ltee-project.git
cd ltee-project
pixi install --locked
pixi run reproduce
```

Open `reports/ltee-report.html`. The command verifies the raw data, runs
[Snakemake](workflow/Snakefile) and renders the [Quarto report](reports/ltee-report.qmd).
GitHub Actions runs the same task on pushes and pull requests.

| Command | Purpose |
| --- | --- |
| `pixi run download` | Fetch missing inputs and verify all seven checksums. |
| `pixi run compare-to-shell` | Compare the Snakemake and shell results. |
| `pixi run compare-workflows` | Run Nextflow and compare its results to Snakemake. |
| `pixi run quarto render reports/ltee-report.qmd --to typst` | Render the PDF after `reproduce`. |
| `pixi task list` | Show all tasks. |

Comparisons check every variant record in order, excluding headers with
run-specific dates and paths. See [project structure](docs/structure.md),
[workflow graph](docs/rulegraph.svg), [settings](config/config.yaml) and
[decision log](docs/decisions.md).

## Outputs

| Sample | Generation | Depth 2 | Depth 5 | Depth 10 | Depth 15 |
| --- | ---: | ---: | ---: | ---: | ---: |
| SRR2589044 | 5,000 | 10 | 8 | 5 | 1 |
| SRR2584863 | 15,000 | 25 | 22 | 16 | 4 |
| SRR2584866 | 50,000 | 775 | 723 | 415 | 123 |

- `reports/ltee-report.html`: read quality, results, sensitivity figure and software versions.
- `results/qc/multiqc/multiqc_report.html`: quality summary across all six files.
- `results/vcf/`, `results/stats/`, `results/sensitivity/`: filtered calls, statistics and per-threshold results.
- `results/shell-script/` and `results/nextflow/`: independent outputs from the comparison commands.

## Hardware and software

Measured on Linux x86-64 with a Ryzen 7 5700X and 32 GB RAM. The forced
Snakemake rebuild took about 30 seconds using four cores, excluding software
installation, downloads and rendering. The two Pixi environments occupied
about 5.5 GiB combined and the raw files 333 MiB. Results including comparisons
took about 1.1 GiB, plus 846 MiB for the Nextflow work directory. Allow extra
space for package caches, temporary files and optional Docker images.

[Software versions](docs/software-versions.txt) list the pipeline dependencies.
Use `pixi.lock` for exact builds. [Conda exports](envs/) are provided for
collaborators. To build an environment image from the current lock file:

```bash
docker build --platform linux/amd64 -f containers/Dockerfile --build-arg ENV_NAME=pipeline -t ltee-project:local .
```

[Container notes](containers/README.md) record the earlier lesson 08 image,
which predates the addition of Snakemake and Nextflow.

## Data availability and publication

The original runs are in NCBI BioProject [PRJNA295606](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA295606).
The Data Carpentry [figshare subset](https://doi.org/10.6084/m9.figshare.7726454.v3)
(`sub.tar.gz`, CC0) contains 175,000 read pairs per sample. The reference is
*E. coli* B str. REL606, GenBank [CP000819.1](https://www.ncbi.nlm.nih.gov/nuccore/CP000819.1).
[Metadata](metadata/) records the sample sheet, sources and checksums. Raw
files are read-only and excluded from Git. `pixi run reproduce` regenerates
the report and analysis outputs from these public inputs.

This teaching project has no separate publication. The source study is
[Tenaillon et al. (2016), *Nature* 536, 165–170](https://doi.org/10.1038/nature18959).

## Cite, license and credits

Use [CITATION.cff](CITATION.cff) to cite this implementation (release v1.0.0 DOI:
[10.5281/zenodo.25524909](https://doi.org/10.5281/zenodo.25524909); concept DOI:
[10.5281/zenodo.25524908](https://doi.org/10.5281/zenodo.25524908)). Code is licensed
under [MIT](LICENSE); report text and figures are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Third-party materials retain their original terms.

Adapted from [CBIO7501 Reproducible and Open Science](https://github.com/khan-lab/cbio7501-f26/tree/904a3535162e9de9e4b0bb17a438baf2adb21ee6)
by Aziz Khan and contributors (MIT code, CC BY 4.0 text) and Data Carpentry's
[Wrangling Genomics](https://datacarpentry.github.io/wrangling-genomics/) (CC BY 4.0).
Changes include the local verification records, sample category handling,
comparison checks and Docker builder compatibility.

## Contact

[Open an issue](https://github.com/myusufalghifari10/ltee-project/issues) for
questions or problems. See [contributing](CONTRIBUTING.md) and the
[code of conduct](CODE_OF_CONDUCT.md).
