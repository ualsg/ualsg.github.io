---
title: 'What makes Paris look like Paris from the Sky: Urban Explainability Analysis for Assessing Street-based Graph Neural Networks'

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`),
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Stephen Law
- Tao Yang
- Xuhui Lin
- filip
- zicheng
- sijie
- cai-wu
- Minwei Zhao
- Fei Qu
- Kelin Yue
- Alan Penn

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-12-20'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-20T04:11:00Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- paper-conference

# Publication name and optional abbreviated publication name.
publication: '*Proceedings of the 15th International Space Syntax Symposium (SSS15)*'
publication_short: ''

doi: ''

abstract: 'Graph neural networks (GNNs) are increasingly used to analyse urban street networks across the disciplines of geography, public health, urban planning and transportation, yet explanation methods for their predictions rarely incorporate urban domain knowledge. To address this gap, we first visualise the class-prediction probabilities from the trained classifier and second propose a novel counterfactual explanation approach for graph classification. We apply our approach to the task of geo-continent classification, using street networks of London, Paris, Chicago, New York, Hong Kong, and Kyoto retrieved from OpenStreetMap. Representing each city street network as a primal graph and using node centrality as its attribute, we trained a set of GNN architectures to classify a street network subgraph by its geographical continent, achieving an 80% accuracy. To interpret the GNN classifier, we first visualise the predicted probabilities of each continent for each city, thereby showing neighbourhoods that are most representative of each continent. For example, identifying which parts of the Paris street network appears more Asian or North American for the model. Second, we cast the explanation problem as a sequential decision process (SDP) in which a policy proposes local edge rewiring. We train this policy with REINFORCE, a popular reinforcement learning algorithm, to iteratively modify the graph in order to reduce the model’s predictive confidence from the original class. The action space is restricted to possible rewires that preserve connectivity and forbid new edges that would geometrically cross existing streets in maintaining planarity, ensuring that counterfactuals remain urban morphologically plausible. Results show the probability maps reveal intuitive patterns. For example, New York and Chicago, characterized by regular gridded layouts, produce uniformly high predictive probabilities for North America across the city. By contrast, Kyoto is more collage-like, with regularly gridded areas (e.g., Nakagyō) inferred as more North American and less regular, organic areas (e.g., Higashiyama) inferred as more East Asian or European. Second our method, StreetReinforce, which alters only a small fraction of edges, is able to highlight specific links that influence the classifier’s predictions. Beyond identifying which edges most strongly influence the classifier’s decision, our method highlights the sequences of edits for a classifier change. Comparing perturbation curves across cities, we observe that its Area Under the Probability Curve (AUPC), shows significant differences between cities and is substantially higher for North American cities such as New York and Chicago, indicating greater robustness of the learned predictions to local rewiring than cities such as London or Paris. This information is useful as it provides an addition layer of information about model predictive robustness.'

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

