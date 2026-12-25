# Test data for genomephylo

## Datasets for nf-core/genomephylo

genomephylo is not part of nf-core yet, so the samplesheets point at the `erikrikarddaniel/test-datasets` fork.

### Small test: _Drosophila_ genomes and a 20-marker lineage

`samplesheets/samplesheet_test.csv` lists seven genomes in `testdata/`:

| File               | Species            | NCBI assembly   | Quality                          | Complete / fragmented / missing |
| ------------------ | ------------------ | --------------- | -------------------------------- | ------------------------------- |
| `Dmel.fna.gz`      | _D. melanogaster_  | GCF_000001215.4 | good                             | 20 / 0 / 0                      |
| `Dyak.fna.gz`      | _D. yakuba_        | GCF_016746365.2 | good                             | 20 / 0 / 0                      |
| `Dana.fna.gz`      | _D. ananassae_     | GCF_017639315.1 | good                             | 20 / 0 / 0                      |
| `Dpse.fna.gz`      | _D. pseudoobscura_ | GCF_009870125.1 | good                             | 20 / 0 / 0                      |
| `Dvir.fna.gz`      | _D. virilis_       | GCF_030788295.1 | good, outgroup                   | 20 / 0 / 0                      |
| `Dsim_poor.fna.gz` | _D. simulans_      | GCA_000180975.1 | poor: partial, contig N50 1.6 kb | 10 / 5 / 5                      |
| `Dgre_poor.fna.gz` | _D. greeni_        | GCA_018874515.1 | poor: contig N50 2.2 kb          | 14 / 3 / 3                      |

The counts come from BUSCO 6.1.0 (genome mode, Miniprot) on these files with the lineage below.
The counts above are from Miniprot.
With MetaEuk, `Dsim_poor` gives 10 / 4 / 6 and `Dgre_poor` 13 / 1 / 6, and the good genomes are unchanged.
Duplicated markers count as complete here: one in `Dvir` and one in `Dsim_poor`.

The files are not whole genomes.
They hold the regions around the BUSCO hits for the 20 markers in `testdata/markers.txt`, with 2 kb on each side and overlaps merged.
Each record is named `<sequence>_<start>_<end>` after its position in the original assembly.

`testdata/insecta_odb12.tar.gz` is `insecta_odb12` (2026-05-22) cut down to the same 20 markers, without the `info` and `prfl` directories.
`number_of_BUSCOs` in `dataset.cfg` is set to 20.
The markers are a random sample of those that are complete, and span less than 5 kb, in the good genomes.
Run BUSCO with `-l <unpacked directory> --offline`.

`testdata/busco_mirror/` mimics the BUSCO download server: `file_versions.tsv` and the same tarball as `lineages/insecta_odb12.2026-05-22.tar.gz`.
`busco --download insecta_odb12 --download_base_url <url of that directory>` fetches the 20-marker lineage from it.

Expected topology from published _Drosophila_ phylogenies, not yet tested with this data:
`(((((Dmel,Dsim_poor),Dyak),Dgre_poor),Dana),Dpse),Dvir`.

### Full test: Brassicaceae genomes

`samplesheets/samplesheet_full.csv` lists 27 assemblies by their NCBI URL, about 2.8 GB gzipped.
No genome files are stored here.

- Outgroup: _Tarenaya hassleriana_ (Cleomaceae).
- Good: 22 Brassicaceae assemblies from several tribes, including _Aethionema saxatile_, sister to the rest of the family.
  Most are chromosome-level.
  _Camelina sativa_ is a hexaploid, so many markers are expected to be duplicated.
- Poor: four assemblies with the `_poor` suffix, from 2019, with a contig N50 of 0.8 to 1.9 kb.

BUSCO has not been run on these, so the quality groups rest on NCBI assembly statistics only.
Use `embryophyta_odb12` as the lineage.
For a reference tree, see Hendriks et al. 2023, _Current Biology_ 33:4052, <https://doi.org/10.1016/j.cub.2023.08.026>.
