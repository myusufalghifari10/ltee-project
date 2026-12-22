# containers

Recipes for container images of this project's environment:

- `Dockerfile`: builds an image whose software comes from `pixi.lock`
  (lesson 08), so the container and your laptop cannot drift apart.
- `apptainer.def`: optional conversion from the local Docker image to a SIF file.
  It does not require a published registry image. This recipe is untested.

## Lesson 08 local verification

The pipeline image used the lock file at commit `198583b2e8cce5cc82c8c9bc35ef488806aec435`. Its local image ID
was `sha256:d337fe15d26eef4154c9c016d85d4dacbe4a4481266ffc98eea84ff2ba82b99f`. This is not a registry digest.
All variant records for the three samples matched the local Pixi run.
The comparison excludes VCF headers, which contain run dates and paths.

This historical test used the lesson 08 checkout. In a current checkout,
use a separate output directory to avoid overwriting Snakemake results:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" -v "$PWD":/work -w /work ltee-project:local bash scripts/run_variant_calling.sh 2 results/docker
```
