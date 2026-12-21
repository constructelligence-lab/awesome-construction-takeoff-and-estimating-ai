# Awesome construction takeoff and estimating AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Open source projects for **quantity takeoff, estimating and bills of quantities**, and for the AI that is now
being pointed at them: takeoff apps, drawing and floor plan models, BIM quantity tools, BOQ parsers, cost data,
and agent skills and MCP servers. Each one has an honest caveat, because most of this space is new, and
"works on the demo drawing" is not the same as "works on your bid."

Every project is checked against the GitHub API for its licence, language, last commit and archived status.
That matters here more than usual: a lot of takeoff software is under a year old, some of it is AGPL, and some
of it has no licence at all.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tools-map-dark.svg">
    <img src="assets/tools-map-light.svg" alt="Open source takeoff and estimating AI projects by category, with a breakdown of their licences" width="100%">
  </picture>
</p>

## How to read this list

- **Licence and activity are read from the API, not typed by hand.** "None declared" means all rights are
  reserved by default: you may read the code, but you may not assume you can reuse it. AGPL-3.0 reaches anyone
  who offers the software as a hosted service.
- **The caveat column is the point.** It says what catches people out, from a project's age to what it does not
  cover.
- **Stars measure attention, not accuracy.** Nothing here has been independently benchmarked for takeoff
  accuracy by us. Where a project publishes accuracy figures, they are the author's own.
- **Projects we maintain are labelled** "Maintained by us" in the caveat column. They are listed because they
  fit, and held to the same format.
- **Nothing here is a recommendation for a specific bid.** Quantities from any automated tool are a draft until
  an estimator has checked them.

<!-- begin:index -->
*44 projects checked against the GitHub API on 2026-12-21. Licence, language, last commit and archived status are read from the API, not typed by hand.*

### Takeoff and estimating platforms

Applications that measure drawings and price the result. Most of this list's activity is here, and most of it is under a year old.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [OpenConstructionERP](https://github.com/datadrivenconstruction/OpenConstructionERP) | Self-hosted construction ERP with BOQ, PDF, CAD and BIM takeoff, AI cost matching, 4D scheduling and 5D cost | AGPL-3.0, so offering it as a hosted service carries obligations; created April 2026, and its size claims are the project's own, so test it on your own drawings | AGPL-3.0 | TypeScript | 2026-12-21 |
| [Bidwright](https://github.com/braedonsaunders/bidwright) | Estimating platform that covers bid intake, drawing and model takeoff, pricing, review and quotes, with an AI agent on top | AGPL-3.0, created March 2026 and moving fast; a full platform you host yourself, not a library | AGPL-3.0 | TypeScript | 2026-11-03 |
| [TakeoffCraft](https://github.com/getcadcraft/takeoffcraft) | Calibrated linear, area and count takeoff from PDF plans, with assemblies and cost columns that export | Created October 2026 and pre-1.0; the repository holds web and native app source, while the team also runs a hosted version | Apache-2.0 | JavaScript | 2026-12-18 |
| [BlueprintParser](https://github.com/goodmorningcoffee/BlueprintParser_OS) | Turns drawing sets into CSI-tagged data with OCR, YOLO detection, a viewer, takeoff tools and an LLM chat | Non-commercial licence: using it to power a commercial service needs the author's permission, and it is built around AWS services, so running it costs money | Non-commercial, source-available | TypeScript | 2026-11-06 |
| [pdf2takeoff](https://github.com/ajflow/pdf2takeoff) | Browser takeoff from PDFs, scans and DXF: set the scale, measure, auto-count symbols and export to Excel, with a CLI and an MCP server | Created October 2026; automatic symbol counts still need a human check against the drawing | Apache-2.0 | TypeScript | 2026-10-29 |
| [BinaaCost](https://github.com/Alfrahi/BinaaCost) | Estimating and financial modelling platform with parametric cost libraries, scenarios, versioning and an audit trail | The LICENSE file is a truncated copy of Apache-2.0 that stops mid-clause, so ask the author to confirm the terms; English and Arabic interface | Apache-2.0 text, truncated | TypeScript | 2026-12-21 |
| [Orama](https://github.com/oramaai/orama-core) | Blueprint to cost estimate with CSI codes, material takeoff and labour hours | The SDK example calls a hosted API with a key, and the full stack can be self-hosted with Docker (the README asks for 8 GB RAM); created and last pushed on the same day in February 2026 | MIT | Python | 2026-02-20 |
| [pdf-takeoff](https://github.com/elstruck/pdf-takeoff) *(no commits in 12+ months)* | Simple web tool for measuring distances and areas on PDF drawings, with scale calibration | No licence declared and no commits since December 2024; worth reading as a starting point, not for depending on | none declared | TypeScript | 2024-12-01 |
| [BidSheet](https://github.com/Person810/BidSheet) | Estimating for underground utility subcontractors: material catalog, crews, equipment and bid sections | GPL-3.0 and scoped to water, sewer and civil work, so it will not suit general building estimating | GPL-3.0 | TypeScript | 2026-09-23 |
| [Takeoff AI](https://github.com/talhashakil44/takeoff-ai) | Takeoff app for general contractors that stores drawings locally and lets you bring your own AI model | Created October 2026; its README says the inferred building model needs architectural review and is not coordinated BIM | MIT | TypeScript | 2026-12-15 |
| [TakeoffBeam](https://github.com/constructionlive/takeoffbeam) | Native desktop app for takeoff and PDF markup that runs AI models locally | Full Rust source with build instructions and an Apache-2.0 licence that requires keeping its NOTICE file; created October 2026, and the README calls the app Takeoff Desk | Apache-2.0 | Rust | 2026-12-06 |

### Drawing and floor plan AI

Models and datasets for reading plans: walls, rooms, symbols and connectivity. Mostly research code, mostly residential floor plans.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [CubiCasa5k](https://github.com/CubiCasa/CubiCasa5k) | Dataset of 5,000 annotated floor plans with a multi-task model for walls, rooms and icons | Residential floor plan images, not construction drawing sets; the licence is non-commercial, so it cannot go into a paid product | CC BY-NC 4.0 | Jupyter Notebook | 2026-11-08 |
| [Floor-Plan-Detection](https://github.com/rbg-research/Floor-Plan-Detection) | Research notebook on whether super-resolution improves wall, icon and room detection, built on the CubiCasa model | A research notebook, not a pipeline you can drop into a workflow | MIT | Jupyter Notebook | 2026-03-16 |
| [DeepFloor](https://github.com/whchien/deep-floor-plan-recognition) *(no commits in 12+ months)* | Floor plan recognition model with a Django demo, built to feed a fire risk model | GPL-3.0 and no commits since July 2024; built on a 2020 model for residential plans | GPL-3.0 | Python | 2024-07-08 |
| [ConstructDrawingAI](https://github.com/A-SHOJAEI/ConstructDrawingAI) | Reads 2D drawings into structured data: symbol detection, connectivity graphs, quantity takeoff, Q&A and RFI drafts across electrical, architectural and P&ID | Non-commercial licence; the benchmark figures are the author's own and there is a single push, so treat it as a research release | PolyForm Noncommercial 1.0.0 | Python | 2026-07-14 |
| [MitUNet](https://github.com/aliasstudio/mitunet) | Official code for a Mix-Transformer and U-Net model that segments walls in 2D floor plans | Wall segmentation only, and research code that expects you to bring your own data pipeline | MIT | Jupyter Notebook | 2026-12-04 |
| [FloorPlanParser](https://github.com/TINY-KE/FloorPlanParser) *(no commits in 12+ months)* | Vectorises floor plan images into wall, window and door coordinates | No licence declared and the last commit was in 2022 | none declared | unknown | 2022-04-08 |

### BIM and model quantities

Pulling quantities out of Revit, IFC and SketchUp models, where the model has already done the measuring.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [QuantityTakeoff-Python](https://github.com/datadrivenconstruction/QuantityTakeoff-Python) *(no commits in 12+ months)* | Groups elements from Revit and IFC exports with filters and sums the volumes | GPL-3.0 and no commits since December 2023; works on exported CSV rather than on the model itself | GPL-3.0 | Python | 2023-12-18 |
| [SketchUp MCP](https://github.com/2ez4gcx/sketchup-mcp) | Lets AI assistants work in an open SketchUp model, including takeoffs by tag or material | General SketchUp automation, so takeoff is one feature among many; the model has to be built with usable tags and materials | MIT | JavaScript | 2026-12-08 |
| [PyCostEstimates](https://github.com/SwanaWJ/pyrevit-CostEstimates.extension) | pyRevit extension that fills in item costs, generates a BOQ and totals it inside Revit | Needs Revit and pyRevit, and quantities are only as good as the model | MIT | Python | 2026-04-06 |
| [autoconst BOQ from IFC](https://github.com/hamzaabduljabbar/autoconst-claude-boq-from-ifc) | Turns an IFC model into a priced Excel BOQ with HIGH or LOW confidence flags, using your own rate library | Free for your own or your company's use, but you may not resell it or offer it as a paid service; no rates are included | Source-available, no resale | Python | 2026-08-02 |
| [BOQExporter](https://github.com/MahmoudAllamAEC/BOQExporter) | Revit add-in that exports a formatted bill of quantities from the model to Excel | No licence declared; you install a prebuilt release into Revit | none declared | C# | 2026-03-09 |
| [bim2data](https://github.com/constructelligence-lab/bim2data) | Quantity take-off from IFC models by MasterFormat, Uniformat II, class and storey, priced from your own unit-price book, to Excel and CSV | Maintained by us; quantities are only as good as the model, and the rates come from you | MIT | Python | 2026-12-18 |

### BOQ files, cost data and calculators

Bill of quantities formats, cost databases, formulas and checkers: the data an estimate stands on.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [DDC CWICR](https://github.com/datadrivenconstruction/OpenConstructionEstimate-DDC-CWICR) | Multilingual construction cost database with 55,000 work items and n8n pipelines for estimates from descriptions, photos and CAD | The cost data is non-commercial unless you buy a commercial licence from the author; prices are regional reference data, not a quote | CC BY-NC 4.0 (data), custom (code) | HTML | 2026-12-03 |
| [construction-calculators](https://github.com/buildvisionai/construction-calculators) | TypeScript and Python libraries for estimating quantities: concrete, gravel, roofing, lumber, paint and flooring | No licence declared, so reuse needs the owner's permission; published by a vendor of estimating software | none declared | Python | 2026-12-03 |
| [BC3](https://github.com/ogorhc/BC3) | Zero-dependency TypeScript parser for FIEBDC-3 (BC3) budget files from Presto, ARQUIMEDES and TCQ | Covers the Spanish-market budget format only | MIT | TypeScript | 2026-05-09 |
| [construction-data](https://github.com/constructelligence-lab/construction-data) | Cost codes, units, waste factors, scope pay units, trade sequence and metric formulas in plain CSV, plus a BLS price-series pipeline | Maintained by us; general reference data, not regional prices | CC-BY-4.0 | Python | 2026-12-09 |
| [MeasurePath formulas](https://github.com/baduanass-saas/measurepath-construction-formulas) | Documented takeoff formulas and spread rates that a CAD takeoff product uses | Reference material for the owner's own product, not the application | MIT | HTML | 2026-11-12 |
| [BOQ Lint](https://github.com/KanadeK/boq-lint) | Local Excel checker for bills of quantities: finds sheets and headers, runs explainable rules and exports an issue list | Built for Chinese cost workbooks (Chinese interface with an English summary), so its rules may not fit other BOQ conventions | custom | TypeScript | 2026-12-21 |
| [Precifica Obra Core](https://github.com/jonathancnn/precifica-obra-core) | TypeScript toolkit that reads user-supplied SINAPI spreadsheets and produces reproducible cost calculations | Brazil only, and it does not include SINAPI data: you download that from the official source | MIT | TypeScript | 2026-10-18 |

### Agents, MCP and skills

Skills, MCP servers and prompts that let an AI assistant do takeoff and estimating work, with the human still checking.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [construction-agent-skills](https://github.com/constructelligence-lab/construction-agent-skills) | 46 installable skills for Claude Code and other SKILL.md agents, including estimating and quantity work | Maintained by us; skills produce drafts for review, not final quantities | CC-BY-4.0 | Python | 2026-12-18 |
| [Construction takeoff skill](https://github.com/hamzaabduljabbar/claude-construction-takeoff-skill) | Claude skill that counts elements, works out concrete, formwork and reinforcement quantities and exports to Excel | You may not resell it or offer it as a paid service; needs the author's separate drawing-analyzer skill to run first | Source-available, no resale | unknown | 2026-08-02 |
| [autoconst 2D PDF to BOQ](https://github.com/hamzaabduljabbar/autoconst-claude-2d-pdf-to-priced-boq) | Claude Code skill that turns a 2D PDF or DXF drawing into a priced BOQ, cross-checking the schedule against the plans with confidence per line | By its own description it uses no vision or OCR, so scanned drawings are out of scope; you supply the rates | MIT | Python | 2026-08-07 |
| [DWG quantity takeoff skill](https://github.com/CJletsgetoutthere/dwg-quantity-takeoff-public) | AI skill and scripts that count blocks in DWG drawings using geometry fingerprints and rendered legend comparison | Chinese-language, no licence declared, and the README forbids commercial use without the author's permission | none declared | Python | 2026-11-23 |
| [construction-prompts](https://github.com/constructelligence-lab/construction-prompts) | Prompts for ChatGPT, Claude and Gemini written for construction work, including estimating | Maintained by us; prompts give drafts that need your own context and checking | CC-BY-4.0 | Python | 2026-12-09 |
| [TakeoffLens](https://github.com/anekhirun/Takeoff-Lens-Plugin) | MCP server and skill for traceable takeoff from engineering PDFs, with vector and layer analysis and symbol detection | Electrical and ELV are the only active disciplines so far | MIT | Python | 2026-08-14 |
| [construction-mcp](https://github.com/constructelligence-lab/construction-mcp) | Offline MCP server with cost codes, critical path, pay applications, change orders, earned value and quantity calculators | Maintained by us; planning values, and it does not read drawings | MIT | Python | 2026-12-18 |
| [civil-qto-mcp](https://github.com/LacziAS/civil-qto-mcp) | Deterministic MCP server for civil, road, paving and utility takeoff from DXF, DWG and PDF, plus BOQ workbook auditing | Created November 2026, so very new | MIT | Python | 2026-11-24 |
| [Construction RAG Doc Copilot](https://github.com/CarloCogni/construction-rag-doc-copilot) *(no commits in 12+ months)* | Local RAG tool that summarises contracts, specs and RFIs and answers questions with Ollama and LangChain | A Streamlit prototype with no commits since December 2025 | MIT | Python | 2025-12-03 |

### Counting from photos

Detecting and counting items such as rebar from site photos.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [Rebar_Detection](https://github.com/cristianoc20/Rebar_Detection) *(no commits in 12+ months)* | YOLOv3 baseline from a Chinese rebar-counting competition | Trained on 250 competition images, Chinese README and no commits since 2023 | MIT | Python | 2023-03-24 |
| [RebarCounter-YOLOV9](https://github.com/xinyaoict/RebarCounter-YOLOV9) *(no commits in 12+ months)* | Notebook that trains YOLOv9 to detect and count rebar | A tutorial notebook with no licence declared, using a public dataset | none declared | Jupyter Notebook | 2024-06-03 |
| [RebarCountDataset](https://github.com/linghugoogle/RebarCountDataset) *(no commits in 12+ months)* | 250 site images of rebar with YOLO annotations for detection and counting | A small dataset with no licence declared | none declared | unknown | 2025-10-01 |

### Benchmarks and practice

Ways to test a takeoff tool or model against known answers.

| Project | What it does in a construction workflow | Caveat | Licence | Language | Last commit |
| --- | --- | --- | --- | --- | --- |
| [Takeoff practice plans](https://github.com/krflol/takeoff-field-tools-practice-plans) | Five synthetic plan sets with 42 answer checks, an instructor guide and an Excel worksheet for practising takeoff | Synthetic practice sets, not full commercial drawing sets; also useful for checking a tool against known answers | CC-BY-4.0 | Python | 2026-10-27 |
| [ConstructBench](https://github.com/constructelligence-lab/constructbench) | Open benchmark of AI models on construction work, with generated task families, strict grading and error bars | Maintained by us; estimating is one of 17 domains, so read the per-domain results | MIT | Python | 2026-12-15 |

### Standards, schemas and public data

Not software, but takeoff and estimating tools lean on them.

| Resource | What it is | Caveat |
| --- | --- | --- |
| [buildingSMART IFC](https://technical.buildingsmart.org/standards/ifc/) | The open model format whose quantity sets many BIM takeoff tools read | A schema, not software; quantities in an IFC file are only as good as the exporter that wrote them |
| [GAEB](https://www.gaeb.de/en/) | German exchange standard for tender documents, bills of quantities and cost data | German-market formats, and the full specifications are on its own site |
| [CSI MasterFormat](https://www.csiresources.org/standards/masterformat) | The North American numbering system most estimates and specifications are organised by | Licensed by CSI; the full numbering is not reproduced in open datasets |
| [OmniClass](https://www.csiresources.org/standards/omniclass) | Classification tables used for BIM objects, products and work results | Check which tables your tools expect; the standard is not a price list |
| [BLS producer price indexes](https://www.bls.gov/ppi/) | US public price indexes for construction inputs, the usual basis for escalation | National indexes, not local prices; US government data in the public domain |
<!-- end:index -->

## Before you trust a takeoff tool

A short test that works for any of the above, open source or not:

1. **Use a drawing set you have already priced.** Compare quantities line by line, not just the total. Two
   errors in opposite directions can hide inside a correct total.
2. **Check the scale first.** Wrong scale calibration scales every number. Confirm a known dimension on every
   sheet, especially on PDFs printed from larger sheets.
3. **Look at what it counts and what it skips.** Symbol counting tends to miss anything drawn differently from
   the legend, anything hidden behind other linework, and anything described only in the specifications.
4. **Ask where each number came from.** A quantity you can trace back to a measurement or a schedule row is
   reviewable. A quantity from a model with no source is not.
5. **Test a scan and a messy export.** Many tools are demonstrated on clean vector PDFs. Your drawings may be
   scans, revisions, or CAD exports with odd layers.
6. **Keep your own rates and assumptions separate.** Price libraries, productivity and markups belong to your
   company. Be wary of any tool that blends them in a way you cannot inspect.
7. **Check the data path.** Some tools run locally, some call a hosted AI model with your drawings. Know which
   before you upload a client's plans.

[Takeoff practice plans](https://github.com/krflol/takeoff-field-tools-practice-plans) offers synthetic plan
sets with answer checks, which makes step 1 possible when you do not want to use a live bid.

## What is not here, and why

- **Commercial takeoff and estimating products.** They are not verifiable through an API, and their claims
  change quickly. They may get a separate section with sources.
- **Repositories that exist to sell downloads.** A number of repositories use product names and "download for
  Windows" in their titles and contain no source code. They are not listed.
- **Unfinished experiments with no commits.** Small projects are listed when they teach something; an empty
  repository with a tagline is not.

## How this list is built

`sources/tools.csv` holds the editorial part: name, URL, category, a plain description and a caveat. The script
`scripts/refresh.py` reads each GitHub repository through the API, writes `index/tools.json` and regenerates the
table between the markers above. A weekly GitHub Action does this automatically and a validation workflow fails
if the README has been edited by hand. Hand-edited licences and dates would drift, so they are not allowed.

## Related lists

- [Open source construction tools](https://github.com/constructelligence-lab/open-source-construction-tools):
  the broader list across BIM, scheduling, GIS, structural and more, with the same caveats.
- [Construction agent skills](https://github.com/constructelligence-lab/construction-agent-skills) and
  [construction MCP](https://github.com/constructelligence-lab/construction-mcp): the AI tools we maintain.
- [ConstructBench](https://github.com/constructelligence-lab/constructbench): an open benchmark of AI models on
  construction work.

## Contributing

Suggest a project with the [new entry form](../../issues/new?template=suggest_tool.md) or send a pull request that
adds one row to `sources/tools.csv`. Give a plain description and an honest caveat, and say if you work on it.
See [CONTRIBUTING.md](CONTRIBUTING.md).

## Cite

See [CITATION.cff](CITATION.cff). The list is by [Constructelligence](https://constructelligence.co), a
construction intelligence company.

## Licence

The list is [CC BY 4.0](LICENSE). Every listed project keeps its own licence and belongs to its authors; see
[NOTICE.md](NOTICE.md).
