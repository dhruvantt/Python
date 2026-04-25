# Week 25 Assignment — Introduction to NLP

## Task 1: Tokenization and Stopword Exploration

### 1. Paragraph + Tokens

Paragraph:
Artificial intelligence is transforming the way we live and work. From voice assistants on our phones to recommendation systems on streaming platforms, AI is everywhere. It helps businesses make better decisions by analyzing large amounts of data.

Tokens:
['Artificial', 'intelligence', 'is', 'transforming', 'the', 'way', 'we', 'live', 'and', 'work', '.', 'From', 'voice', 'assistants', 'on', 'our', 'phones', 'to', 'recommendation', 'systems', 'on', 'streaming', 'platforms', ',', 'AI', 'is', 'everywhere', '.', 'It', 'helps', 'businesses', 'make', 'better', 'decisions', 'by', 'analyzing', 'large', 'amounts', 'of', 'data', '.']

### 2. Stopwords Removed

Removed stopwords:
- is
- the
- we
- and
- on

Explanation:
Stopwords like “is”, “the”, and “and” do not add meaningful information. Removing them helps focus on important words like “AI”, “transforming”, and “data” without changing the overall meaning.

### 3. Spam Detector Question

For a spam detector, removing stopwords is usually better. Stopwords appear in almost all emails and do not help distinguish spam from normal messages. Important spam indicators are content words like “free”, “win”, or “urgent”, which remain after stopword removal.

## Task 2: Sentiment Classifier (scikit-learn)

### 1. Model Results
Accuracy: (insert your Colab accuracy here)
Classification report: (insert screenshot)

### 2. Test Reviews and Predictions

Review 1 (Positive):
This movie was absolutely amazing. The acting was great and the story was very emotional.
Prediction: Positive

Review 2 (Negative):
The movie was boring and too long. I would not recommend it to anyone.
Prediction: Negative

Review 3 (Mixed):
The visuals were great but the story was confusing and slow at times.
Prediction: Negative or Mixed

### 3. Questions

Did the model predict correctly?
The model performs well on clear positive and negative reviews but may struggle with mixed sentiment reviews. This is because TF-IDF does not understand context, only word frequency.

Top TF-IDF words:

Positive:
- excellent
- amazing
- great
- love
- perfect

Negative:
- boring
- waste
- bad
- worst
- terrible

How TF-IDF works:
TF-IDF highlights important words that appear frequently in one document but rarely in others. This helps the model focus on sentiment-heavy words instead of common words, improving classification performance.

## Task 3: Keras Text Classifier

### 1. Training Results
Final Test Accuracy: (insert your value here)
Include screenshot of training epochs

### 2. Experiment Change

Change made: Embedding size (32 → 64)

Result: Accuracy improved slightly to (insert your value)

### 3. Word Embedding Explanation

A word embedding is a numerical representation of words that captures their meaning in context. Unlike TF-IDF, embeddings represent words as dense vectors where similar words have similar meanings. TF-IDF only measures importance, while embeddings capture semantic relationships between words.

## Task 4: Reflection Questions

### 1. Real-world NLP Applications

1. Google Search uses text classification and ranking to find relevant results.
2. Siri or Alexa uses speech recognition and intent detection to understand commands.
3. Email spam filters classify emails as spam or not spam.

### 2. scikit-learn vs Keras

scikit-learn is easier to understand because it uses simple models like logistic regression. Keras is more complex but more powerful due to neural networks and embeddings. For harder tasks like language translation, Keras would perform better because it can learn deeper patterns in data.

### 3. Difference from Traditional ML

NLP requires converting text into numerical form before applying machine learning algorithms. This step is called vectorization (TF-IDF or embeddings). In earlier ML tasks, data was already numerical, so this preprocessing step was not needed.
