# Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation (RAG) is a technique that enhances LLM responses by grounding them in external knowledge. Instead of relying solely on the model's training data, RAG retrieves relevant documents from a knowledge base and includes them as context in the prompt.

## How RAG Works

The RAG pipeline has three stages: indexing, retrieval, and generation.

During indexing, documents are split into chunks, converted to vector embeddings, and stored in a vector database like FAISS or Pinecone. The chunk size and overlap are critical parameters — too large and you lose precision, too small and you lose context.

During retrieval, the user's query is embedded using the same model, and the vector database returns the top-k most similar chunks using cosine similarity or inner product search.

During generation, the retrieved chunks are inserted into the prompt alongside the user's question. The LLM then generates an answer grounded in the retrieved context.

## Key Quality Levers

The single biggest quality improvement in RAG comes from reranking. A cross-encoder reranker takes each (query, chunk) pair and produces a relevance score that is far more accurate than embedding similarity alone. This typically improves retrieval precision by 15-30%.

Semantic chunking — splitting documents at natural boundaries like paragraphs or sections rather than fixed character counts — also significantly improves retrieval quality.

Citation tracking is essential for production RAG systems. Every claim in the generated response should trace back to a specific source chunk, enabling users to verify accuracy.

## Common Pitfalls

The most common RAG failure mode is retrieving chunks that are semantically similar but factually irrelevant. For example, a query about "Python memory management" might retrieve chunks about "Python snake habitats" if the embeddings don't capture domain context well enough.

Another pitfall is the "lost in the middle" problem — LLMs tend to pay more attention to information at the beginning and end of the context window, potentially ignoring relevant chunks placed in the middle.
