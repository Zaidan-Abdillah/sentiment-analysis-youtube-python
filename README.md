# sentiment-analysis-youtube-python

Independent research: sentiment and difficulty-keyword analysis of YouTube Python tutorial comments using VADER.

## Overview
This project analyzes 1,500 top comments from five Python tutorial videos on YouTube. It uses VADER for sentiment classification and whole-word keyword matching to identify terms related to learning difficulties.

## Results
- Sentiment distribution: 64.73% Positive, 27.20% Neutral, and 8.07% Negative.
- 52 comments contained at least one difficulty-related keyword.
- Most frequent keywords: hard (13), error (11), confused (11), lost (9), stuck (5), difficult (3), and problem (2).

## Data
- `sentiment_analysis_results.csv`: All 1,500 comments with sentiment labels.
- `filtered_comments.csv`: 52 comments containing at least one difficulty-related keyword.
- `sentiment_analysis_youtube_python.ipynb`: Complete Python code and analysis using Google Colab.

## Method
1. Collect top comments from five Python tutorial videos using `youtube-comment-downloader`.
2. Clean the text by removing URLs while keeping capitalization, punctuation, and emojis for VADER sentiment analysis.
3. Classify sentiment using VADER compound score thresholds: ≥ 0.05 for positive, ≤ -0.05 for negative, and otherwise neutral.
4. Filter comments using whole-word matching for seven keywords: error, confused, hard, stuck, difficult, problem, and lost.
5. Count keyword frequencies.

## Author
Ahmad Zaidan Abdillah  
SMA Negeri 17 Makassar  
Independent Research, December 2026
