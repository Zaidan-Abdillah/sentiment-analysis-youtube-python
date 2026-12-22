# sentiment-analysis-youtube-python

Independent research: sentiment and difficulty-keyword analysis of YouTube Python tutorial comments using VADER.

## Overview
This project analyzes 1,500 top comments from five beginner Python tutorial videos on YouTube. It uses VADER for sentiment classification and whole-word keyword matching to identify terms related to learning difficulties.

## Key Results
- Sentiment distribution: 64.73% Positive, 27.20% Neutral, 8.07% Negative.
- 52 comments contained at least one difficulty-related keyword.
- Most frequent keywords: hard (13), error (11), confused (11), lost (9), stuck (5), difficult (3), problem (2).

## Data
- `sentiment_analysis_results.csv`: All 1,500 comments with sentiment labels.
- `filtered_comments.csv`: 52 comments containing difficulty-related keywords.
- `sentiment_analysis_youtube_python.ipynb`: Full Python code (Google Colab).

## Method
1. Collect top comments from five Python tutorial videos using `youtube-comment-downloader`.
2. Clean text by removing URLs (preserving capitalization, punctuation, and emojis for VADER).
3. Classify sentiment using VADER compound score thresholds: ≥ 0.05 positive, ≤ -0.05 negative, otherwise neutral.
4. Filter comments using whole-word matching for seven keywords: error, confused, hard, stuck, difficult, problem, lost.
5. Count keyword frequencies.

## How to Run
Open the notebook in Google Colab using the badge above, then run the cells sequentially.

## Author
Ahmad Zaidan Abdillah  
SMA Negeri 17 Makassar  
Independent Research, December 2026
