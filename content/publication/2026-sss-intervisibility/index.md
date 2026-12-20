---
title: 'Utilising street view imagery to capture the inter-visibility in urban environments: A case study of Singapore and Kuala Lumpur'

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`),
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- zicheng
- filip

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-12-20'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-20T04:10:00Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- paper-conference

# Publication name and optional abbreviated publication name.
publication: '*Proceedings of the 15th International Space Syntax Symposium (SSS15)*'
publication_short: ''

doi: ''

abstract: 'Traditional visibility analysis and Visibility Graph Analysis (VGA) often rely on a single, geometry-centred data source (e.g., simplified 2D/3D building models), which can under-represent the visual complexity of the lived urban environment. This study proposes an image-centred visibility analysis method using Street View Imagery (SVI) to capture inter-visibility relationships among street scenes and distant visual objects in dense urban environments. We first build an image-based vector database from direction-sliced SVI. Image embeddings are extracted per patch and indexed for efficient similarity search. Inter-visibility between nearby SVI locations is then proxied by cross-image patch similarity, capturing how much visual content overlaps between adjacent viewpoints. In parallel, with specific query images as inputs, the method also detects target landmarks across city-level SVI views. Successful detection indicates that the landmark is visible at the corresponding street location. We demonstrate the workflow by detecting inter-visibility among street locations in Kuala Lumpur and Singapore, and by measuring the visual accessibility of multiple high-rise landmarks in their complex urban environment. It is revealed that inter-visibility is negatively correlated with the distance between locations and the density of street activities. Additionally, Singapore and Kuala Lumpur exhibit distinct patterns of organising visibility around their designated urban landmarks. The approach provides an effective way to assess the visual effects of new urban constructions, opening novel research perspectives for urban planning, heritage conservation, and computational social science.'

# Summary. An optional shortened abstract.
summary: ''

tags: []

# Display this page in a list of Featured pages?
featured: false

# Links
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: 'poster.pdf'
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Custom links (uncomment lines below)
links:
- name: Proceedings
  url: https://sss15malaysia.utm.my/proceedings/sss15-proceedings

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

