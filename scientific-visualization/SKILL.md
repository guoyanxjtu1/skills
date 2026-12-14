---
name: scientific-visualization
description: "Create or refine reproducible scientific plots and multi-panel research figures for papers, posters, and presentations. Use when data fidelity, uncertainty, comparable panels, or publication export matters. Not for generic business dashboards or decorative illustrations."
---

# Scientific Visualization

Turn research data into figures whose visual claims can be traced to the source and regenerated from code. Preserve the user's analysis, plotting environment, and intended deliverable.

## Establish the figure contract

Use the supplied data, existing code, and surrounding manuscript to determine the scientific comparison, observation unit, variables and units, grouping or pairing, and destination. Ask only for missing information that changes scientific meaning; make reversible styling decisions directly.

For an existing figure, preserve its numerical content unless analysis changes are requested. If data are unavailable, explain what can be restyled or reconstructed from the image; label digitized values as approximate. Never invent observations, error bars, or significance annotations to complete a layout. Use synthetic data only for an explicitly identified demonstration.

Honor supplied journal dimensions, fonts, and file requirements. If compliance with a named venue is requested without its specifications, consult its current author guidance before claiming compliance. Otherwise choose a practical size for the destination and state it as an assumption, not a journal requirement.

## Protect the meaning of the data

- Inspect types, units, missing and nonfinite values, group counts, and identifiers before plotting. Distinguish independent experimental units from repeated measurements and technical replicates; repeated rows do not automatically increase independent sample size.
- Preserve raw inputs. Make filtering, exclusions, aggregation, normalization, transformations, and sorting explicit in the source. Do not silently discard outliers, impute missing values, or substitute a pseudocount to make a logarithmic scale work.
- Distinguish missing observations from zero. Show meaningful time gaps rather than connecting through them without explanation.
- Identify what uncertainty represents: SD, SEM, a confidence interval, a credible interval, or another supplied quantity. Retain asymmetric bounds and state the interval level where applicable. Do not infer error-bar meaning from appearance alone.
- Use statistical annotations only when supported by supplied results or a justified analysis within the request. Preserve paired or clustered structure in any resampling; record its seed. Identify the test, sample unit, and multiplicity adjustment when relevant. A styling request does not authorize changing the inferential analysis.

## Choose encodings for the scientific comparison

| Intended comparison | Useful starting point | Decision that matters |
| --- | --- | --- |
| Distributions between groups | Points with a summary, box plot, or ECDF | Show individual values when readable; density estimates can suggest unsupported structure in small samples. |
| Paired or repeated observations | Connected points or trajectories | Connect only observations sharing the verified subject or sample identifier. |
| Change over an ordered variable | Line with points and optional uncertainty band | Preserve numeric spacing and order; separate measured values from fits or interpolation. |
| Association | Scatter plot; density or hexbin for dense data | Declare aggregation or display sampling; a fitted curve does not establish causation. |
| Effect estimates | Points and intervals | Use the appropriate reference value, such as zero for differences or one for ratios. |
| Matrix or spatial field | Heatmap, image, or contours | State normalization, color units, and any clustering; distinguish absent values from low values. |

Use zero baselines for bars whose lengths encode magnitude. Point and line plots may use a narrower range when it clarifies variation; make limits and transformations apparent. Preserve an equal aspect ratio when geometry carries meaning. Avoid perspective and 3D unless the third dimension contributes necessary information.

Use sequential colors for ordered magnitudes, diverging colors around a meaningful center, and categorical colors for groups. Pair color with shape, line style, or direct labels when needed for accessibility. Across comparable panels, keep group colors, ordering, axis limits, and color normalization consistent; explicitly label justified differences. Include units and colorbars where the encoding needs them.

## Build a reproducible artifact

Work in the existing plotting stack. With no established preference, Python with Matplotlib is a practical starting point for static figures; use higher-level or interactive libraries when the task benefits. Do not migrate an existing R, MATLAB, or other workflow merely for stylistic convenience.

Keep data preparation separate from styling, and keep repeated figure settings in a small shared configuration or local style context. Use explicit category ordering, figure dimensions, input paths, and export paths. Record random seeds when jitter, sampling, or stochastic analysis affects the output. Preserve enough dependency information and an execution command to regenerate the figure without requiring a new environment lockfile for a small edit.

For multi-panel figures, arrange panels in the order of the scientific argument, align plotting areas, and use consistent typography and panel labels. Judge font sizes and stroke widths at the final physical size, not only in a zoomed preview. Distinguish conceptual schematic elements from measured or simulated results; generated artwork must not stand in for quantitative evidence.

## Export, inspect, and deliver

Honor the requested formats. For a static publication figure without a specified format, provide a vector PDF or SVG plus a PNG preview and the plotting source. Use a suitable raster format for image-heavy content; selectively rasterize dense layers when necessary while retaining vector labels. Choose raster resolution from the final physical size and destination requirements: increasing DPI does not restore missing source detail. Verify final dimensions because tight cropping can alter them.

Render and inspect the saved artifact at its intended size. Check clipped labels, missing glyphs, overlapping legends, panel alignment, contrast, and readable uncertainty bands. Reconcile plotted counts, category labels, ranges, and selected values with the source or intended summary. Check shared scales and transformations across panels. If rendering is unavailable, state that visual inspection remains incomplete.

Deliver the figure and regeneration source with a concise caption describing variables and units, sample sizes and their unit, summaries, uncertainty, and consequential transformations where relevant. Include the execution command and material assumptions or limitations. For a narrow edit, keep the handoff proportional to what changed.
