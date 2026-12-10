---
title: 'An hourly meteorological dataset from a high-density 40-station campus weather network in tropical Singapore'

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`),
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Joie Lim
- marcel
- Ruohan Xu
- Shanshan Tong
- Yijun Lu
- Erna Tan
- May Lwin Oo
- Xueyu Chen
- Lujia Zhu
- filip
- Clayton Miller
- Nyuk Hien Wong
- Lup Wai Chew
- Yu Qian Ang

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-12-10'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-10T04:58:00.000000Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*Scientific Data*'
publication_short: ''

doi: 10.1038/s41597-026-08916-3

abstract: 'We present an hourly meteorological dataset from 40 automatic weather stations across the 170-hectare main campus of the National University of Singapore, a density of 23.5 stations km⁻². To our knowledge, it is among the densest openly available, research-grade urban meteorological networks reported to date. Covering all 8,760 hours of 2025, the stations record air temperature, relative humidity, atmospheric pressure, global horizontal irradiance, wind speed, and wind direction, with station metadata (coordinates, elevation, and mounting type). Mean timestamp completeness is 99.77% (34 stations at 100%), while variable-level completeness after quality control averages 93.7%, varying by station and variable. A companion gap-filled dataset is produced separately for each variable, using linear interpolation for short gaps and anomaly-based XGBoost spatial regression for longer ones (about 5% of values filled), and every value carries a provenance flag. Cross-station validation gives mean absolute errors of 0.41 °C for air temperature, 1.6% for relative humidity and 0.07 hPa for pressure, whereas wind cannot be reliably reconstructed. Data, code, and a Python package are openly available.'

# Summary. An optional shortened abstract.
summary: ''

tags: []

# Display this page in a list of Featured pages?
featured: false

# Links
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

# Publication image
# Add an image named `featured.jpg/png` to your page's folder then add a caption below.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects: ['internal-project']` links to `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
---

