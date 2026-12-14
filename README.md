# taxodist website

Documentation website for [`taxodist`](https://taxodist.github.io/), an open-source project for taxonomic hierarchy distances and lineage analysis in R, Python, and Julia.

The current coordinated release is **1.2.0**, which adds ten taxonomic sources (thirteen in total), tools for dirty and misspelled names, faster matrices, and fewer dependencies.

The site documents how `taxodist` retrieves ordered lineages from [The Taxonomicon](http://taxonomicon.taxonomy.nl) (or the Open Tree Taxonomy, the NCBI Taxonomy, GBIF, the Catalogue of Life and other ChecklistBank checklists, WoRMS, ITIS, iNaturalist, the Paleobiology Database, GTDB, IRMNG, BOLD, and Wikidata), compares taxa through the depth of their most recent common ancestor, and integrates the resulting distance objects with multivariate analysis workflows.

> `taxodist` measures separation within a recorded taxonomic classification. Its values are not evolutionary time, genetic distance, morphological divergence, or phylogenetic branch length.

## Documentation

The website includes:

- installation and introductory workflows for R, Python, and Julia;
- the definition, properties, assumptions, and limitations of the distance measure and of the alternative path-length, Wu–Palmer, and rank-based metrics;
- lineage node ranks and the taxonomic diversity and distinctness indices of Clarke and Warwick;
- statistical applications using clustering, ordination, taxonomic distinctness, Mantel tests, and PERMANOVA;
- the thirteen taxonomic sources (The Taxonomicon, Open Tree Taxonomy, NCBI Taxonomy, GBIF, Catalogue of Life, WoRMS, ITIS, iNaturalist, Paleobiology Database, GTDB, IRMNG, BOLD, and Wikidata) and the comparison of analyses across them;
- cleaning and approximate matching of dirty and misspelled names;
- community analyses: taxonomic dissimilarity between samples (Γ+, Θ+) and standardized effect sizes (NRI, NTI);
- a cross-language compatibility guide;
- auditable name-resolution and fully offline lineage workflows;
- classification trees built directly from lineages and distances between two sets of taxa;
- portable JSON analysis bundles shared by R, Python, and Julia, and their comparison across repeated analyses;
- a complete function reference and changelog;
- citation, data-source, and reproducibility guidance.

Visit the published site at:

**https://taxodist.github.io/**

## Related projects

- [R package](https://cran.r-project.org/package=taxodist) — [source code](https://github.com/rodrigosqrt3/taxodist)
- [Python package](https://pypi.org/project/taxodist/) — [source code](https://github.com/rodrigosqrt3/taxodist-py)
- [Julia package](https://platform.juliahub.com/ui/Packages/General/Taxodist/) — [source code](https://github.com/rodrigosqrt3/Taxodist.jl)
- [Interactive web application](https://3w6g1b-rodrigo-villa.shinyapps.io/taxodist_app/)

## Local preview

The website is built with [Quarto](https://quarto.org/). From this directory, run:

```bash
quarto preview
```

To render the complete static site:

```bash
quarto render
```

Rendered files are written to `_site/`.

## Data source

By default, lineage data retrieved by `taxodist` originate from **The Taxonomicon**, based on *Systema Naturae 2000* by S. J. Brands; the Open Tree Taxonomy (Rees & Cranston 2017) and the NCBI Taxonomy (Schoch et al. 2020) are optional sources, as are GBIF, the Catalogue of Life, WoRMS, ITIS, iNaturalist, the Paleobiology Database, GTDB, IRMNG, BOLD, and Wikidata (see `taxo_sources()` for licences and citations). Published analyses should cite both the software and the underlying classification source.

## License

The `taxodist` software is distributed under the GNU General Public License version 3 or later.
