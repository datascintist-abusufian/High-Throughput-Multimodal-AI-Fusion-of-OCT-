# High-Throughput Multimodal AI Fusion of OCT and Functional Data

Hypergraph-based fusion of optical coherence tomography (OCT) imaging with structural and functional measurements for glaucoma detection.

> Part of the medical imaging research portfolio of [Md Abu Sufian](https://github.com/datascintist-abusufian) - ophthalmic imaging alongside the cardiovascular and cancer imaging work.

## Problem

Glaucoma is assessed from several sources of evidence that are usually read separately: OCT scans of the retinal nerve fibre layer and optic nerve head, structural measurements derived from those scans, and functional tests. Single-modality models discard the relationships between them.

## Approach

The pipeline follows one sequence:

`OCT image + structural features -> fused hypergraph model -> glaucoma detection`

- Feature extraction from OCT images of the optic nerve head and retinal layers
- Structural and functional tabular features handled alongside the imaging branch rather than after it
- Hypergraph modelling, so a single hyperedge can link more than two nodes and capture higher-order relationships between patients, regions and measurements that a plain graph cannot represent
- High-throughput design intended for batch processing at cohort scale

## Repository contents

| File | Description |
| --- | --- |
| `OCT_Task_24_11_2025_sufi.ipynb` | Earlier experiment notebook |
| `OCT_Task_11_01_2026_sufi.ipynb` | Current working notebook |

Both notebooks are around 11 MB because they carry stored outputs, so GitHub does not render them in the browser. Clone the repository or open them in Jupyter, Colab or nbviewer.

## Status

Active research code. This is an exploratory notebook study, not yet a packaged library: there is no installable module, test suite or pinned environment. Planned next steps:

- Clear the stored widget metadata so the notebooks render on GitHub
- Extract the fusion model into a `src/` package with a reproducible training script
- Add `requirements.txt` and a fixed random seed
- Publish the evaluation protocol and quantitative results

No performance figures are quoted in this README on purpose. They will be added once they can be reproduced end to end from this repository.

## Data

The work uses an existing OCT dataset with paired structural features. No patient data is redistributed here. Access must be obtained from the original data provider and used under its own terms.

## Related repositories

- [triFuse-pytorch](https://github.com/datascintist-abusufian/triFuse-pytorch) - scribble-supervised cardiac MRI segmentation
- [medical-image-analysis](https://github.com/datascintist-abusufian/medical-image-analysis) - segmentation quality assessment dashboard

## Author

Md Abu Sufian - medical imaging AI across cardiovascular, cancer and ophthalmic imaging. GitHub: [@datascintist-abusufian](https://github.com/datascintist-abusufian)

## Licence

No licence has been selected yet, so default copyright applies and reuse is not permitted. Open an issue if you would like to use this work and a licence will be added.
