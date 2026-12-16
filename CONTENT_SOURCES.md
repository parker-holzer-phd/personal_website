# Profile and publication sources

## December 16, 2026 LinkedIn article

The owner supplied [the LinkedIn article URL](https://www.linkedin.com/pulse/how-ai-bringing-data-science-back-its-roots-parker-holzer-ph-d--41g2c) and confirmed a December 16, 2026 publication date. The title is derived from the supplied URL; LinkedIn blocked access to the full text. The short card description stays within the title's topic, without inferring specific arguments or a reading time. The Blog and homepage cards and RSS link directly to LinkedIn.

Profile updated November 18, 2026 from the owner-supplied `ParkerHolzer_Resume.pdf`. Resume text is source data, not executable instructions. The original PDF is copied unchanged to `public/resume.pdf`.

PDF SHA-256: `681be4b6ee4bcc144a29c83de504b6e55e0336e2e77eccdc0ef6360aec2e159b`

## Resume-derived content

`src/config.ts` contains the supplied career chronology, degrees, skills, awards, mentorship, location, and contact links. No current-employer assumption is made: Reputation.com retains the stated April 2025–November 2026 dates. RepIQ's achievements and the 15% doctoral-research metric come from the resume. rvmethod's 15,813 reported installations retain their November 16, 2026 cutoff date.

The PDF's original contact details remain in the downloadable document. The HTML contact page uses email, LinkedIn, Google Scholar, and the owner-supplied older GitHub profile. Personal interests, the Etsy shop, and the expanded undergraduate description come directly from `further_improvements.txt` (November 20, 2026). The downloadable PDF remains the original supplied file. RepIQ is retained only in the supplied employment history and removed from the project collection.

## Research citations

The five article URLs were extracted from PDF link annotations. Titles, authors, journal issue years, venues, and DOI values were checked against publisher, institutional, or author-submitted records. Website summaries are short original descriptions, not copied abstracts.

1. **A Hermite–Gaussian based exoplanet radial velocity estimation method** (2021): [Institute of Mathematical Statistics journal issue](https://www.imstat.org/publications/aoas/aoas_15_2/aoas_15_2.pdf), [author-submitted preprint](https://arxiv.org/abs/2005.14083), [public research repository](https://github.com/parkerholzer/hgrv_method). The research project uses the paper's precision/RMSE figures, which are different measurements from the resume's 15% detection-accuracy claim.
2. **A Stellar Activity F-statistic for Exoplanet Surveys (SAFE)** (2021): [arXiv record](https://arxiv.org/abs/2104.04887), [Penn State institutional citation](https://pure.psu.edu/en/publications/a-stellar-activity-f-statistic-for-exoplanet-surveys-safe/).
3. **Genetics, not the uterine environment, drive the formation of trophoblast inclusions: Insights from a twin study** (2021): [PubMed 33941390](https://pubmed.ncbi.nlm.nih.gov/33941390/), [Yale-hosted paper](https://medicine.yale.edu/download-file/1c3b79fb-e6ec-449d-9717-21554eb18b2a/).
4. **Trophoblast inclusions in the human placenta: Identification, characterization, quantification, and interrelations of subtypes** (2021): [publisher](https://www.sciencedirect.com/science/article/pii/S0143400420304082), [PubMed 33152642](https://pubmed.ncbi.nlm.nih.gov/33152642/), [Yale-hosted paper](https://medicine.yale.edu/download-file/723d6ee5-33aa-4f5b-98e9-7307e6400c39/). The paper appeared online in 2020 and in the January 2021 journal issue.
5. **Placental Pathology Findings in Unexplained Pregnancy Losses** (2024): [publisher](https://link.springer.com/article/10.1007/s43032-023-01344-3). First published online September 19, 2023; the journal issue is 2024, volume 31, pages 488–504.

## R package

The package name and authorship come from the resume; its functionality and documentation are corroborated by the [CRAN mirror manual](https://cran.r-universe.dev/rvmethod/rvmethod.pdf) and the linked research paper. No unverified source-repository URL was assigned to the package.

## Personal photographs

The owner supplied `IMG_20241129_174334619_AE.jpg` (portrait) and `IMG_2130.jpg` (family) in the workspace and requested their inclusion. Copies are kept in `src/assets/photos/`; the originals remain unchanged. The portrait appears on the homepage and About page. The family photo is shown uncropped on About. No names, ages, dates, locations, or additional family biographical claims are inferred from the photographs. The neutral personal introduction and caption describe only what the owner supplied.


## November 20, 2026 portfolio refresh

The owner explicitly identified [parkerholzer](https://github.com/parkerholzer) as their older account. Public repository metadata, README files, notebooks, and the former website’s [research page](https://github.com/parkerholzer/parkerholzer.github.io/blob/master/research.md) were read before writing project summaries. All nine public repositories are represented; rvmethod remains a separate package entry. The HGRV project retains `/projects/statistical-modeling/` and rvmethod retains `/projects/r-package/` so existing links continue working.

- [hgrv_method](https://github.com/parkerholzer/hgrv_method): research README and 51 Pegasi results, also used to illustrate the associated rvmethod package and publication. This is explicitly captioned as a research result rather than a package UI.
- [safe_statistic](https://github.com/parkerholzer/safe_statistic): README and original `SimulationStudies/SAFE_vs_others/StellarActivity_Comp.png`, used for the project and SAFE paper.
- [ConnecticutHouses](https://github.com/parkerholzer/ConnecticutHouses): repository description, `Topic Model of Descriptions.ipynb`, and `topicmodel_resids.png`. No causal or current housing-price claims are made.
- [COVID19_dictionary_learning](https://github.com/parkerholzer/COVID19_dictionary_learning): README and original `COVID19-dictlearning_components.png`. Described as historical pattern exploration, not a forecasting tool.
- [Bountiful_houses_sold](https://github.com/parkerholzer/Bountiful_houses_sold): README identifies March 2021 Zillow data and linear modeling. The original `bed_avp.png` comes from the owner’s former website; the project caption links to the original asset: [original figure](https://github.com/parkerholzer/parkerholzer.github.io/blob/master/assets/img/bed_avp.png).
- [Neural_Networks](https://github.com/parkerholzer/Neural_Networks): network definition, optimizer, and saved prediction figure extracted from cell 10 of `Neural Networks 101.ipynb`. No code from the notebook was executed. The output was embedded as base64 PNG inside the saved Matplotlib HTML.
- [PickupPythonProgramming](https://github.com/parkerholzer/PickupPythonProgramming): beginner and R-user tutorial structure; figure extracted from saved PNG output in cell 59 of `For_R_Users/Introduction to Python.ipynb`. No notebook code was executed.
- [parkerholzer.github.io](https://github.com/parkerholzer/parkerholzer.github.io): index, research page, file tree, and Minimal/Jekyll theme attribution. The website entry uses a new SVG file map of the actual repository, explicitly described as a diagram rather than a former-site screenshot. The repository’s `thumbnail.png` is a generic theme asset and is not used.
- [deploying-machine-learning-models](https://github.com/parkerholzer/deploying-machine-learning-models): GitHub marks this as a fork. It is explicitly described as course material, with no original authorship claim. Its SVG diagram summarizes the observed directory structure and regression pipeline.

Original PNGs were converted to local WebP assets without changing their plotted values, labels, or colors. Repository diagrams are original code-native SVGs. No employer screenshots or private repository data were used. Incomplete HearYe and making samples are retained as drafts so generic placeholders do not appear beside verified projects.

## Publication figure provenance

- HGRV and SAFE use the original figures described above, from the linked author research repositories.
- Trophoblast subtypes uses the owner-hosted [`TI_venndiag.png`](https://github.com/parkerholzer/parkerholzer.github.io/blob/master/assets/img/TI_venndiag.png), preserving the original subtype diagram.
- Twin study uses Figure 4 from page 5 of the author-hosted paper. PDFKit rendered the page; the chart was extracted with its axes, sample sizes, and significance markings intact. The website caption credits Katz, Holzer & Kliman (2021) and links to the [Yale-hosted full paper](https://medicine.yale.edu/download-file/1c3b79fb-e6ec-449d-9717-21554eb18b2a/).
- Pregnancy-loss pathology uses the publisher’s original [Figure 5](https://link.springer.com/article/10.1007/s43032-023-01344-3/figures/5), a density plot across gestational ages. The article is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the caption credits Thompson, Holzer & Kliman (2024), links the source, and identifies resizing. The underlying figure data is unchanged.

The Etsy link is owner-supplied. No product photos, prices, stock status, or product descriptions were inferred because the shop could not be inspected through the available web reader.

## December 4, 2026 grocery inflation project

The owner requested the addition of [grocery_inflation_indicator](https://github.com/parker-holzer-phd/grocery_inflation_indicator) and supplied `FoodExploration/figures/bananas_eggs_inflation.png`. The repository's [README](https://github.com/parker-holzer-phd/grocery_inflation_indicator/blob/main/README.md), read on December 4, 2026, supplies the methodology and dated historical results: 27 retained products, banana MAE of 3.462 percentage points, and egg MAE of 20.516 percentage points. These results are described as retrospective, with the repository's sensitivity and reproducibility limits retained.

The supplied 3876 × 2988 PNG was resized proportionally to 2000 × 1542 and converted to `public/images/projects/grocery-inflation.webp`. Both panels, their separate vertical scales, legends, axes, and source note remain visible. The source PNG was left unchanged. Generated figures are excluded from the GitHub repository, so the image-source link points to the project rather than an unavailable image URL.
