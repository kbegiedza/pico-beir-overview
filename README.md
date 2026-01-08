# pico-beir-overview

## Why

I decided to made this dataset to have something small to test different RAG capabilities without having to download large datasets & wait for long indexing times.

### How small is small?

100 documents.
100 queries.


### How it was made

1. Generate sample documents with placeholders using simple python script.
2. Feed documents into GTP-5.2 (Thinking + web search) to generate relevant documents.
3. Generate relevant queries for each document using GTP-5.2.
