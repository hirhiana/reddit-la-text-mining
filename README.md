# What Is Los Angeles Talking About? Text Mining r/LosAngeles

Group project for **GBA 6410 Social Media Analytics & Text Mining** (M.S. Business Analytics, Cal Poly Pomona, Summer 2026). We analyzed 300 days of Reddit discussion (Aug 28, 2025 – Jun 24, 2026) from r/LosAngeles and r/AskLosAngeles to find what residents talk about, how they feel about it, and what drives engagement.

## Research questions

**Main question:** What are the dominant themes in LA-focused Reddit discussions, and how do they differ in sentiment and community engagement?

1. What are the most common discussion themes, and how does their prevalence vary?
2. Which themes carry the most negative, positive, or neutral sentiment?
3. Which themes generate the most community engagement?
4. Are the most negative themes also the most engaging?

## Data

- **498,147 comments** and **9,070 posts** after cleaning, collected from the two subreddits over a 300-day window
- Two-stage cleaning pipeline: removed duplicates, deleted/removed content, bots and megathreads; kept English only; then lemmatized and removed stopwords
- The raw and cleaned datasets are not included here because of their size (up to ~335 MB) and because they contain Reddit users' content

## Methods

| Stage | Techniques |
|---|---|
| Exploratory analysis | Corpus statistics, length distributions, word/bigram/trigram frequency, Zipf's law, word clouds |
| Topic modeling | LDA, NMF, and BERTopic, with K chosen by perplexity, coherence, and topic diversity |
| Sentiment analysis | Twitter-RoBERTa, chosen after benchmarking against TextBlob, VADER, and multilingual BERT on 100 hand-labeled comments |
| Clustering & classification | TF-IDF + SVD with k-means (silhouette-selected k), text classification, LLM-assisted analysis |
| Engagement analysis | Reddit score, upvote ratio, and comment counts by theme |

## Key findings

- **Housing dominates.** LDA (K = 5) found Housing Affordability & Urban Issues was the largest comment theme (25.5% of comments), followed by Neighborhoods & Living Conditions (21.0%) and Politics & Public Policy (19.0%).
- **Criticism targets institutions, not places.** Every theme was net negative. Politics (net sentiment −49.9) and Housing (−47.6) were the most negative, while Neighborhoods was the least negative (−22.1) and the most neutral (43.5%).
- **Twitter-RoBERTa** was the best sentiment model, with 70.0% accuracy and 70.3 macro-F1 on the benchmark, about 20 points above the alternatives.
- **Negativity does not drive engagement.** The most negative theme (Politics) ranked only third by volume, and no consistent link between negativity and engagement appeared across themes. Volume tracks how central a topic is to daily life.
- **LDA** gave the best balance of interpretability and topic quality for summarizing the discussion.

## Files

| File | What it is |
|---|---|
| `LA_Reddit_Text_Mining.ipynb` | Full annotated Python notebook: cleaning, EDA, topic modeling, sentiment, clustering, engagement. Chart images and outputs showing Reddit usernames were removed to keep the file small and protect users' privacy. |
| `Group7_LA_Reddit_Text_Mining_Report.pdf` | Final written report (68 pages) with all tables, charts, and recommendations |

The notebook was built in Google Colab and reads data from Google Drive (`/content/drive/MyDrive/...`). To rerun it, collect the subreddit data and update those paths.

## Team (Group 7)

Adam Adrian Chua, Bianca Louise Del Castillo, Murat Avcu, Rhiana Le, Sara Roldan Calderon

**My role (Rhiana Le):** I framed the project and wrote the research questions in the Introduction. I also wrote the Summary of Findings, which turns the topic modeling, sentiment, clustering, and engagement results into answers to each research question, along with the Limitations and Future Work sections. Authors of each section are listed in the report.

Course: GBA 6410, Dr. Sonya Zhang. Shared with the team's agreement.
