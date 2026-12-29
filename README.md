# Tweet Analysis: Public Reaction to ChatGPT's Launch

How did Twitter users react to ChatGPT in its first weeks? I analyzed 39,054 tweets from December 5–20, 2022, looking at tweet volume, common words and sentiment. I labeled the sentiment of 300 tweets by hand.

## Key findings

- **Interest peaked early.** Volume was highest on December 6 (over 6,500 tweets), then declined.
- **People talked about using it.** Frequent words included *asked*, *write*, *code* and *answer*, which point to Q&A, writing and coding.
- **Positive tweets outnumbered negative ones by about 2.5 to 1**, but almost half of the sample was neutral:

| Sentiment | Tweets | Share |
|---|---|---|
| Neutral | 144 | 48% |
| Positive | 111 | 37% |
| Negative | 45 | 15% |

## Method

1. **Cleaning:** filled 6,049 missing hashtag values from the tweet text and removed links, mentions and emojis with regex
2. **Volume:** counted tweets per day
3. **Word frequency:** found the top 20 words with scikit-learn's `CountVectorizer`
4. **Sentiment:** labeled a random sample of 300 tweets as positive, neutral or negative
5. **Word clouds:** made one for each sentiment

I labeled by hand because tweets often contain irony and context that automatic tools can miss.

## Files

| File | Contents |
|---|---|
| [Final dashboard.ipynb](Final%20dashboard.ipynb) | Report with charts and insights (start here) |
| [full_code.ipynb](full_code.ipynb) | All the code |

## Tools

Python, pandas, regex, scikit-learn, matplotlib, wordcloud

## How to run

1. Download `tweets.csv` from [Kaggle](https://www.kaggle.com/code/mpwolke/chatgpt-tweets?select=tweets.csv) and put it in the same folder as the notebooks
2. Install the libraries: `pip install pandas matplotlib seaborn scikit-learn wordcloud notebook`
3. Open `full_code.ipynb`. The labeling cell asks you to type a sentiment for each of the 300 tweets; my own labels are visible in the saved output

## Limitations

- The sentiment results come from 300 tweets labeled by one person
- The data starts on December 5, five days after ChatGPT's launch, and has no tweets for December 14–18
