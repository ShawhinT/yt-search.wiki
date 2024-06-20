Authored by: Shaw Talebi

# Summary
This project implements a proof-of-concept semantic search application for my [YouTube channel](https://www.youtube.com/@ShawhinTalebi). The goal is to enhance the user experience by allowing users to search for videos using natural language queries, returning relevant video content based on the semantic meaning of the query rather than just keyword matching.

Additionally, this work is meant to serve as an instructive example of how to implement a data science project end-to-end. Toward this end, a video and blog series walking through key project stages are available on [YouTube](https://youtube.com/playlist?list=PLz-ep5RbHosWmAt-AMK0MBgh3GeSvbCmL&si=ae164n1AFlhGhbqB) and [Medium](https://shawhin.medium.com/list/full-stack-data-science-f0910c75d006), respectively.

# Background
Traditional search systems rely on keyword matching. While this greatly solves the search problem, it can often lead to irrelevant results if the exact keywords are not used. In the context of my educational YouTube channel, this presents challenges for learners navigating new concepts since they often lack familiarity with technical jargon and their relations to one another.

Recent innovations in large language models (LLMs) have enabled a fundamentally new way to solve this problem using semantic search. This new approach can improve the accuracy of search results by understanding the context and intent behind user queries rather than just the specific keywords used. The crux of semantic search are so-called [text embeddings](https://youtu.be/sNa_uiqSlJo?si=RWrdmLOrqa9iB40v), which are semantically meaningful numerical representations of text. Text embeddings allow queries and video content (i.e. title and transcripts) to be represented in a shared concept space, enabling search through similarity measures between query and content representations.

# Data Engineering
## Data Sources & Acquisition
The data for this project are primarily sourced from my YouTube channel. The [YouTube Data API](https://developers.google.com/youtube/v3) is used to fetch video IDs, date/time posted, and titles programmatically for every video (and short) on my YouTube channel.

Video transcripts were then obtained using the [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) Python library, which extracts captions from a YouTube video given its video ID.

## Data Preparation
Once the data were extracted, minimal pre-processing was applied to the text. This consisted of the following two steps.
1. Special character strings including: `['&#39;', '&amp;,' 'sha ']` were replaced with natural language versions, i.e. `["'", "&", "Shaw "]`.
2. Text data were stored in a structured format using the [polars](https://pola.rs/) Python library and saved to a parquet file. The data schema is given below.

#### Structured Text Data Schema
| Field Name | Data Type  | Description                                         | Example                           |
|------------|------------|-----------------------------------------------------|-----------------------------------|
| video_id   | string     | A unique identifier for each video on YouTube.      | 03x2oYg9oME                       |
| datetime   | datetime   | The date and time when the video was published.     | 2024-04-25 15:16:00               |
| title      | string     | The title of the YouTube video.                     | How to Manage Data Science Projects |
| transcript | string     | Transcript of the YouTube video.                    | this video is part of a larger s... |

#### Data Engineering Links
- [Video Walkthrough](https://youtu.be/OnIQrDiTtRM)
- [Blog](https://towardsdatascience.com/how-to-build-data-pipelines-for-machine-learning-b97bbef050a5)
- [Example code](https://github.com/ShawhinT/YouTube-Blog/tree/main/full-stack-data-science/data-engineering)

# Development
## Experiments
Machine learning (ML) projects use data to program computers. While this allows us to develop software that wouldn't be possible otherwise, it does not come for free. Namely, ML projects require significant experimentation to find which choice of system architecture and hyperparameters yield the best results.

Toward that end, in this project, I compared the performance of different system configurations. Specifically, every possible combination of the following design choices was evaluated.
- **Embedding Model**: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2), [multi-qa-distilbert-cos-v1](https://huggingface.co/sentence-transformers/multi-qa-distilbert-cos-v1), [multi-qa-mpnet-base-dot-v1](https://huggingface.co/sentence-transformers/multi-qa-mpnet-base-dot-v1)
- **Text used in search**: video title, video transcript, or both
- **Distance/similarity metrics**: ([sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.DistanceMetric.html)) euclidean, manhattan, chebyshev | (sentence-transformers) [cos_sim](https://www.sbert.net/docs/package_reference/util.html#sentence_transformers.util.cos_sim), [dot_score](https://www.sbert.net/docs/package_reference/util.html#sentence_transformers.util.dot_score)

This resulted in (3 models x 3 texts x 5 metrics =) 45 different system configurations.

## Evaluation Dataset
An evaluation dataset was developed to assess the performance of different design choices. This consisted of 65 "ground truth" query-video ID pairs. Records for this dataset were generated manually using video key words or commonly asked question from video comments.

The full dataset is available [here](https://github.com/ShawhinT/YouTube-Blog/blob/main/full-stack-data-science/data-science/data/eval-raw.csv).

## Evaluation Metrics
To compare the performance of different design choices, 3 evaluation metrics were used.

1. **Mean Ranking of Ground Truth**: the mean ranking of the ground truth across all 65 evaluation dataset records.
2. **Number of times Ground Truth was the Top 1 Result**: the total number of times the ground truth video ID was returned across all evaluation records.
3. **Number of times Ground Truth Appeared in the Top 3**: the total number of times the ground truth video ID appeared in the top 3 search results across all evaluation records.

Since no design choice dominated all others, i.e., Design A beat Design B in terms of metric 1, but Design B beat Design A in terms of metric 2, the final decision was a judgment call synthesizing all 3 evaluation metrics and taking into consideration computational complexity (i.e., model size).

#### Development Links
- [Video Walkthrough](https://youtu.be/6qCrvlHRhcM?si=KniTxMu4AuVNCL3l)
- [Example code](https://github.com/ShawhinT/YouTube-Blog/tree/main/full-stack-data-science/data-science)

# Implementation
## Data Pipeline Automation
After making a final choice for the text embedding model, a production data pipeline was implemented using Python and GitHub Actions. The pipeline consists of four key steps.

1. **Extract Video IDs**: Unique video IDs are extracted from my YouTube channel for every video (and short). Saved to app/data/video-ids.parquet
2. **Extract Transcriptions**: Video transcripts are extracted using the [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) Python library. Saved to app/data/video-transcripts.parquet
3. **Transform Data**: special strings are replaced, and proper datatypes are set. Overwrites app/data/video-transcripts.parquet file
4. **Generate Text Embeddings**: Video titles and transcripts are passed into the [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) text embedding model.  Saved to app/data/video-index.parquet

The embedding model converts arbitrary text into a 384-dimensional vector. Each element of this vector is stored as an additional column in the structured dataset described [above](#Structured-Text-Data-Schema). In other words, 768 columns are added to the dataset corresponding to the video title and transcript embeddings. This resulting dataset is called the Video Index.

### GitHub Actions
Since I am actively uploading new videos to YouTube, it is important for the Video Index to update dynamically as new videos are posted. This process was implemented using GitHub Actions.

GitHub Actions (GA) is a CI/CD (continuous integration, continuous delivery) platform, which is a fancy way of saying it helps you automate software testing and updating. The biggest upside of using GA is GitHub provides free computing to run actions for public repositories, which is great for poor developers (like me) and simple proof-of-concept projects.

#### Data Pipeline Links
- [GA workflow script](https://github.com/ShawhinT/yt-search/blob/main/.github/workflows/data-pipeline.yml)
- [Data pipeline Python Code](https://github.com/ShawhinT/yt-search/tree/main/data_pipeline)
- [Video Walkthrough](https://youtu.be/wJ794jLP2Tw?si=xIAcl0yHF5rLa_V3)
- [Blog](https://towardsdatascience.com/automating-data-pipelines-with-python-github-actions-c19e2ef9ca90)

## Search API
The semantic search function works by computing a distance metric between the embedding of the user's query and the embeddings for all video titles and transcripts in the Video Index. For this project, the Manhattan distance was used in the following way.

$dist = Mannhattan(t_{query}, T_{title}) + Mannhattan(t_{query}, T_{transcript})$

where, $Mannhattan(x,y)$ denotes the pairwise Mannhattan distance between 2 vectors $x$ and $y$. t_{query} is the embedding vector for the user's query. T_{title} is a matrix of embedding vectors for every title in the Video Index, and similarly, T_{trascript} is a matrix of embedding vectors for every transcript in the Video Index.

Since user queries must be embedded on the fly, an API was created to convert user queries into search results, which can be passed back to the user interface. Creating the API consisted of 3 key steps.

1. Inference API creation using FastAPI
2. Containerizing API using Docker
3. Deploying container on Google Cloud Platform (GCP) via the Cloud Run service. Container is continuously deployed from this [GitHub repo](https://github.com/ShawhinT/yt-search).

This process is described in detail in this [blog post](https://medium.com/towards-data-science/how-to-deploy-ml-solutions-with-fastapi-docker-and-gcp-de1bb8bfc59a).

#### Search API Links
- [Blog post](https://medium.com/towards-data-science/how-to-deploy-ml-solutions-with-fastapi-docker-and-gcp-de1bb8bfc59a)
- [Video Walkthrough (with AWS)](https://youtu.be/pJ_nCklQ65w?si=cSSFhIdBuz3bxC6_)
- [Example Code](https://github.com/ShawhinT/deploy-api-example)

## User Interface
The search API is connected to a simple search [user interface (UI)](https://huggingface.co/spaces/shawhin/yt-search-ui) built with Gradio and hosted on Hugging Face Spaces. 

Here is what the final product looks like 👇

![Semantic search UI hosted on HF Spaces](https://miro.medium.com/v2/resize:fit:640/format:webp/1*St0OCAxBpqORc95WDpq4Pg.gif)

#### Search UI Links
- [User interface](https://huggingface.co/spaces/shawhin/yt-search-ui)
- [Code](https://huggingface.co/spaces/shawhin/yt-search-ui/tree/main)
- [Video Walkthrough](https://youtu.be/6qCrvlHRhcM?si=4yMfdFC296TWM_7T)

## Limitations & Future Works

While this proof of concept demonstrates the potential of a semantic search application, there are several opportunities for improvement.

- **OpenAI Embeddings**: While open-source models provide a low-cost way to generate text embeddings, they may perform worse than larger models. This motivates experimenting with larger models, such as OpenAI's embedding models, which may result in better search performance.

- **Dimensionality Reduction**: The embedding model used represents text in a high-dimensional concept space. Since my YouTube videos cover only a tiny niche of topics (compared to all topics on the internet), far fewer dimensions may be sufficient to implement this search tool effectively. This would result in gains in terms of computational efficiency when computing pairwise distances and storing video embeddings.

- **Indicator for Shorts**: The current data pipeline extracts information for both YouTube videos and shorts without a clear way to discern the two. Some users may prefer to search over full-length videos only, so future work should develop an algorithm to label content as video vs. short reliably.

- **Transcript Summarization**: Full video transcripts may include content irrelevant to the key ideas of a particular video. Therefore, transcript summaries may provide an efficient distillation of video content, which could improve embedding representation and, thus, search.

- **Sorting and Weighting by Recency and Popularity**: Relevance of video content to a user's query is not the only metric important for search. Other dimensions, such as video recency and popularity, also contribute to user preferences. Future work should explore incorporating these aspects to improve the user experience.

- **Chunking Transcripts**: Generating text embeddings is inherently an aggregation process, i.e., arbitrary text is averaged into a single embedding vector. This can result in finer points being lost in the presence of larger concepts within a video. One way to avoid this issue is by chunking video transcripts to generate multiple embedding vectors for the same video, thus reducing the discrepancy between main ideas and finer points.

- **Meta-tag Creation**: Sometimes users may want to filter videos based on meta-tags e.g. "data science", "LLM", "Entrepreneurship". Automatically generating meta-tags for videos would enable this functionality.

- **Hybrid Search**: While semantic search improves some search tasks, it is not a cure-all. In some situations, keyword-based search performs better, e.g., searching for videos on a specific tool or technology. A hybrid search method may allow for the best of both worlds to be merged to provide a better overall search experience.

- **Stop Word Removal**: Since transcripts capture natural speech from YouTube videos, there may be a high incidence of common words which do not contribute to the semantic meaning of the content (e.g., "and", "the”, “uh”, “um”). Removing these words may help improve the effectiveness of the search tool.

