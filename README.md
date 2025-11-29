## Enhancing Search Engine Relevance for Video Subtitles Using Semantic and Keyword-Based Techniques

### Objective
Build a system that retrieves the most relevant subtitle lines from a large subtitle database using keyword-based and semantic search engines, matched against user audio queries.

---

## Methodology

### 1. Data Ingestion
- Loaded subtitle data from database.
- Extracted raw text + metadata.
- Cleaned and normalized text.
- 30% of data are considered due to resource limitation

### 2. Document Chunking
- Long subtitle documents chunked with:
  - Chunk size: 500 characters
  - Overlap: 50 characters
- Helps maintain context during embedding.

### 3. Embedding Generation
- **BOW** – Bag of Words sparse vectors  
- **TF-IDF** – Weighted keyword importance  
- **Semantic (SentenceTransformers)** – Dense contextual embeddings  

### 4. Vector Database Storage
- Used **ChromaDB** to store:
  - Chunked documents
  - Metadata
  - Embeddings (BOW, TF-IDF, Semantic)

### 5. Audio Query Processing
- 2-minute audio converted to text using Whisper.
- Query embeddings created.
- Cosine similarity used for ranking.

---

## Comparison of Search Engines

### BOW
- Exact keyword matching only.
- Fast but fails on paraphrasing.

### TF-IDF
- Gives weight to rare words.
- Better than BOW but still lacks semantic understanding.

### Semantic Search
- Captures meaning, context, synonyms.
- Works best for audio queries and paraphrased text.
- Significantly higher retrieval accuracy.

---

## Final Conclusion
Semantic Search using SentenceTransformers + ChromaDB provides the highest relevance for subtitle retrieval tasks.  
Keyword-based search (BOW, TF-IDF) are strong baselines but unsuitable for real-world audio-based search.  
Streamlit UI integrated all three search engines for evaluation.

---

## Future Scope
- Improve Whisper accuracy
- Add multi-language subtitle support
- Deploy as full web service / API
- Retrain custom domain-specific embedding models
