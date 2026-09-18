# CHANGELOG

We use this CHANGELOG to document breaking changes, new features, bug fixes,
and config value changes that may affect both the usage of the workflows and
the outputs of the workflows.

Changes for this project _do not_ currently follow the [Semantic Versioning rules](https://semver.org/spec/v2.0.0.html).
Instead, changes appear below grouped by the date they were added to the workflow.

## 2026

* TBD: phylogenetic - workflow configuration has been reworked for most rules to have build-specific sections with flexibility to the full set of options provided by the underlying command  (FIXME: list the config sections that have changed). **This is a breaking change**.
* 14 October 2026: phylogenetic - support use of cached remote inputs.
    * See https://github.com/nextstrain/shared/pull/87 for more details.
* 17 September 2026: phylogenetic - `export.<build>.metadata_columns` now expects a list of strings, instead of a single space-delimited string. **This is a breaking change.**
* 17 September 2026: phylogenetic - Added support for `export.<build>.color_by_metadata`.
* 6 August 2026: Phylogenetic workflow configuration schema validation no longer requires an internet connection.
* 5 August 2026: Phylogenetic workflow configuration schema is only validated when not using `custom_rules`.
* 30 July 2026: Phylogenetic workflow configuration is now validated against a strict schema. The workflow will error if your configuration has extraneous entries that were previously ignored.
* 30 July 2026: phylogenetic - Use `files.reference` as the root sequence for `augur ancestral` to support using builds as Nextclade datsets.
* 24 July 2026: Removed config `files.colors` from phylogenetic workflow defaults. The value has been unused since the update on 14 January 2026.
* 23 July 2026: In order to produce more relevant analyses for ongoing outbreaks, this workflow has shifted from producing only "N450" and "genome" builds to producing builds which specify their geographic resolution: "N450/global", "genome/global" and "genome/north-america". This extra versatility has required big changes to the config structure. **The following are breaking changes**:
  * The `refine` section now expects a single argument string for each `refine.<build>` in config. This provides a consistent and flexible pattern for passing **non-file** arguments to Augur.
  * The `traits` and `export` sections now expect per-build parameters under `<rule>.<build>`.
  * The `builds` section and each `<rule>.<build>` section now expects build names to have the format `{gene}/…`. This allows arbitrary user-defined builds.
* 23 July 2026: Added validation for key names under the sections `subsample`, `refine`, `traits`, `export`, and `nextclade`.
* 23 July 2026: Updated the workflow to use multi-threaded `nextclade` for alignment in all builds.
* 23 July 2026: Added a North America outbreak example to demonstrate proximal subsampling.
* 10 July 2026: [Divergence units](https://docs.nextstrain.org/projects/augur/en/stable/usage/cli/refine.html) can now be configured using `refine.<build>.divergence_units`.
* 17 April 2026: phylogenetic - backwards compatible changes to support build specific refine params. [#122][]
    - Build specific params can be defined as `refine.<build>.<param_name>`
    - Previous refine params for all builds (`refine.<param_name>`) still work as expected
    - Increase genome `clock_filter_iqd` to 8 to include more B3s
    - Resets N450 `clock_filter_iqd` to 4 to continue to filter out outliers
* 7 April 2026: phylogenetic - bump default `refine.clock_filter_iqd` to 6 to include
  more samples in build, i.e. to make sure B3 does not get dropped from genome builds. [#116][]
* 6 March 2026: Fixed support for workflow configurations that use a subset of builds. [#113][]
* 25 February 2026: Changes to files referenced in `subsample` config will trigger a re-run of the rule. [#90][]
* 25 February 2026: Changes to non-subsampling config will no longer trigger a re-run starting from subsampling. [#91][]
* 09 February 2026: *MAJOR CHANGES* Switched ingest outputs to separate OPEN vs RESTRICTED files.
  The phylogenetic workflow inputs have been updated to reflect this change.
  The default build has been updated to only include OPEN data.
  Please see phylogenetic/README.md for details on how to use the RESTRICTED data. [#108][]
* 09 February 2026: *MAJOR CHANGES* Added multiple input support to phylogenetic workflow,
  please see phylogenetic/README.md for more details. [#107][]
* 23 January 2026: Restored support for `nextstrain run`, which was broken when
  adding dynamic colors generation. [#105][]
* 22 January 2026: ingest: fixed the uploaded sequences file extension so the file at
  https://data.nextstrain.org/files/workflows/measles/sequences.fasta.zst is properly updated. [#103][]
* 21 January 2026: ingest: switched `strain` back to the original isolate names. [#98][]
* 15 January 2026: phylogenetic: Split subsampling into `early` and `late` sampling groups [530da56][]
* 14 January 2026: *MAJOR CHANGES* in phylogenetic workflow [1cf1299...0313508][]
    - increased number of sequences to include in genome build
    - added geographic trait reconstruction for genome build. **Requires new config params** `traits.columns` and `traits.sampling_bias_correction`
    - added dynamic colors generation
* 09 January 2026: *MAJOR CHANGES* - Switched to [Pathoplexus][] as the data source for
  the ingest and phylogenetic workflows. **Please consult the [Pathoplexus Data Use Terms][]**
  for details on how the data can be used. [#95][]

[#90]: https://github.com/nextstrain/measles/pull/90
[#91]: https://github.com/nextstrain/measles/pull/91
[#95]: https://github.com/nextstrain/measles/pull/95
[#98]: https://github.com/nextstrain/measles/pull/98
[#103]: https://github.com/nextstrain/measles/issues/103
[#105]: https://github.com/nextstrain/measles/pull/105
[#107]: https://github.com/nextstrain/measles/pull/107
[#108]: https://github.com/nextstrain/measles/pull/108
[#113]: https://github.com/nextstrain/measles/pull/113
[#116]: https://github.com/nextstrain/measles/pull/116
[#122]: https://github.com/nextstrain/measles/pull/122
[530da56]: https://github.com/nextstrain/measles/commit/530da568d8014c08e73f31065a8fa96e5c2d2f20
[1cf1299...0313508]: https://github.com/nextstrain/measles/compare/1cf1299e1658140d9317fc9063f1e06ef04a6ee1...03135085aed310f1cb0d3ecb2dca342e6ec8f51d
[Pathoplexus]: https://pathoplexus.org
[Pathoplexus Data Use Terms]: https://pathoplexus.org/about/terms-of-use/data-use-terms

## 2025
* 22 December 2025: Added workflow for creating the [genome Nextclade dataset][]. [#65][]
* 30 September 2025: The `'gene'` wildcard was renamed as `'build'`, and is now a config key rather than a declaration in the `phylogenetic` snakefile.
* 29 September 2025: Restored support for `nextstrain run`, which was broken in the switch the augur subsample. [#73][]
* 26 September 2025: Updated workflow compatibility declaration in `nextstrain-pathogen.yaml`.
  **This requires Nextstrain CLI >=10.3.0** to setup and update the pathogen without error messages.
  However, workflows will still run with Nextstrain CLI <10.3.0 [#69][]
* 24 September 2025: Implemented augur subsample, replacing augur filter steps for both genome and N450 workflows. **This is a breaking change**. [#70][]
    - Replaces `augur filter` calls with `augur subsample`.
    - Replaces `filter` and `filter_N450` with `subsample` section in the config.yaml.
* 24 September 2025: Configuration resolved at run time is now written to `results/run_config.yaml`. [#70][]
* 22 September 2025: Fixed a bug where `rule align` would fail when the reference sequence was present in the output of `rule filter` [#68][]
* 4 June 2025: Vendored [nextstrain/shared][] to parse config paths across workflows [#62][]
* 21 May 2025: ingest - Replace various scripts with new `augur curate` commands [#61][]
    - Replaces ncov-ingest geolocation rules with built-in `augur curate` geolocation rules
    - Requires a new `curate.genbank_location_field` config param.
    - The config param `curate.geolocation_rules_url` is no longer supported
* 28 March 2025: Added support for `nextstrain run` across all workflows [#55][]
* 20 March 2025: phylogenetic - Add `division` to geo-resolutions and coloring [#59][]

[#55]: https://github.com/nextstrain/measles/pull/55
[#59]: https://github.com/nextstrain/measles/pull/59
[#61]: https://github.com/nextstrain/measles/pull/61
[#62]: https://github.com/nextstrain/measles/pull/62
[#65]: https://github.com/nextstrain/measles/pull/65
[#68]: https://github.com/nextstrain/measles/pull/68
[#69]: https://github.com/nextstrain/measles/pull/69
[#70]: https://github.com/nextstrain/measles/pull/70
[#73]: https://github.com/nextstrain/measles/issues/73
[nextstrain/shared]: https://github.com/nextstrain/shared
[genome Nextclade dataset]: https://clades.nextstrain.org/?dataset-name=nextstrain/measles/genome/WHO-2012

## 2024

* 6 November 2024: phylogenetic - Fix "translate" and "export" rules to use references from config [#53][]
* 19 September 2024: ingest - config `nextclade.field_map` accepts key-value pairs [#52][]
* 3 July 2024: phylogenetic - Add frequencies panel for N450 build [#42][]
* 28 June 2024: phylogenetic - Add default description for builds [#41][]
* 7 June 2024: Assign genotypes using Nextclade dataset and visualize on tree [PR #36](https://github.com/nextstrain/measles/pull/36)
* 9 May 2024: Create a N450 tree that can be used as part of a Nextclade dataset to assign genotypes to measles samples based on criteria outlined by the WHO [PR #28](https://github.com/nextstrain/measles/pull/28)
* 25 April 2024: Add specific sequences and metadata to the measles trees, including WHO reference sequences, vaccine strains, and genotypes reported on NCBI [PR #26](https://github.com/nextstrain/measles/pull/26)
* 10 April 2024: Add a single GH Action workflow to automate the ingest and phylogenetic workflows [PR #22](https://github.com/nextstrain/measles/pull/22)
* 2 April 2024: Add nextstrain-automation build-configs for deploying the final Auspice dataset of the phylogenetic workflow [PR #21](https://github.com/nextstrain/measles/pull/21)
* 1 April 2024: Create a "N450" tree using the 450 nucleotides encoding the carboxyl-terminal 150 amino acids of the nucleoprotein, which is highly represented on NCBI for measles. [PR #20](https://github.com/nextstrain/measles/pull/20)
* 15 March 2024: Connect ingest and phylogenetic workflows to follow the pathogen-repo-guide by uploading ingest output to S3, downloading ingest output from S3 to phylogenetic directory, using "accession" column as the ID column, and using a color scheme that matches the new region name format. [PR #19](https://github.com/nextstrain/measles/pull/19)
* 1 March 2024: Add phylogenetic directory to follow the pathogen-repo-guide, and update the CI workflow to match the new file structure. [PR #18](https://github.com/nextstrain/measles/pull/18)
* 14 February 2024: Add ingest directory from pathogen-repo-guide and make measles-specific modifications. [PR #10](https://github.com/nextstrain/measles/pull/10)
* 11 January 2024: Use a config file to define hardcoded parameters and file paths, and add a change log. [PR #9](https://github.com/nextstrain/measles/pull/9)

[#41]: https://github.com/nextstrain/measles/pull/41
[#42]: https://github.com/nextstrain/measles/pull/42
[#52]: https://github.com/nextstrain/measles/pull/52
[#53]: https://github.com/nextstrain/measles/pull/53
