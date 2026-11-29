# C1NC0

Our team built C1NC0 during a seven-week AI residency challenge. We wanted to give readers a starting point for investigating a news article. Readers draw their own conclusions.

## From URL to source check

Given a URL, the system retrieves the article and extracts features such as word count. The classifier evaluates those features using patterns learned from labeled news articles during training.

The panel highlights passages worth checking. When an article cites a figure, for example, the reader can look up the original publication, check who reported the number and see whether other sources corroborate it.

## How we chose the model

We agreed on a methodology, selected a news dataset and prepared it for supervised learning experiments. We also tested unsupervised models, explored the data and reviewed the project before delivery.

I developed the Naive Bayes classifier that the team selected for the final version. I also connected the React interface to the Python API and worked on the guided review of authorship, dates and links.

[Demo](https://c1nc0.vercel.app) · [Back to projects](../README.en.md#selected-projects)
