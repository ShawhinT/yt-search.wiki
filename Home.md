Authored by: Shaw Talebi

# Summary
This project implements a proof-of-concept semantic search application for my [YouTube channel](https://www.youtube.com/@ShawhinTalebi). The goal is to enhance the user experience by allowing users to search for videos using natural language queries, returning relevant video content based on the semantic meaning of the query rather than just keyword matching.

Additionally, this work is meant to serve as an instructive example of how to implement a data science project end-to-end. Toward this end, a video and blog series walking through key project stages are available on [YouTube](https://youtube.com/playlist?list=PLz-ep5RbHosWmAt-AMK0MBgh3GeSvbCmL&si=ae164n1AFlhGhbqB) and [Medium](https://shawhin.medium.com/list/full-stack-data-science-f0910c75d006), respectively.

# Background
Traditional search systems rely on keyword matching. While this greatly solves the search problem, it can often lead to irrelevant results if the exact keywords are not used. In the context of my educational YouTube channel, this presents challenges for learners navigating new concepts since they often lack familiarity with technical jargon and their relations to one another.

Recent innovations in large language models (LLMs) have enabled a fundamentally new way to solve this problem using semantic search. This new approach can improve the accuracy of search results by understanding the context and intent behind user queries rather than just the specific keywords used. The crux of semantic search are so-called [text embeddings](https://youtu.be/sNa_uiqSlJo?si=RWrdmLOrqa9iB40v), which are semantically meaningful numerical representations of text. Text embeddings allow queries and video content (i.e. title and transcripts) to be represented in a shared concept space, enabling search through similarity measures between query and content representations.

# Data Engineering
## Data Sources & Acquisition
The data for this project are primarily sourced from my YouTube channel, including video titles and transcripts. The [YouTube Data API](https://developers.google.com/youtube/v3) is used to fetch this information programmatically.

Steps:
1. **YouTube Data API**: Used to fetch video data, including titles and video IDs.
2. **Transcript Extraction**: Obtained using the [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) Python library, which extracts captions from a YouTube video given its video ID.

## Data Preparation
Once the data were extracted, minimal pre-processing was applied to the text. This consisted of the following two steps.
1. Special character strings including: ['&#39;', '&amp;,' 'sha '] were replaced with natural language versions, i.e. ["'," "&," "Shaw "].
2. Text data were stored in a structured format using the [polars](https://pola.rs/) Python library and saved to a parquet file. The data schema is given below.

#### Structured Text Data Schema
| Field Name | Data Type  | Description                                         | Example                           |
|------------|------------|-----------------------------------------------------|-----------------------------------|
| video_id   | string     | A unique identifier for each video on YouTube.      | 03x2oYg9oME                       |
| datetime   | datetime   | The date and time when the video was published.     | 2024-04-25 15:16:00               |
| title      | string     | The title of the YouTube video.                     | How to Manage Data Science Projects |
| transcript | string     | Transcript of the YouTube video.                    | this video is part of a larger s... |


# Search Development
## Experiments
## Evaluation Metrics

# Implementation
## Data Pipeline Automation
## Search API
## User Interface

## Limitations & Future Works

