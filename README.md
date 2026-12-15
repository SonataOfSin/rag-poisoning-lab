# RAG Poisoning Lab

A small offline retrieval demo that shows how a misleading document can enter a RAG context and why source trust should be visible to the application.

## Run it

Requires Python 3.10 or newer.

```sh
python main.py
```

The program searches a tiny fictional knowledge base for a question about support hours, prints the selected sources, and contrasts an unfiltered context with a trusted-source-only context.

## How it works

- Each local document has an ID, trust label, and text.
- A simple keyword scorer ranks documents; it is intentionally not an embedding model.
- One document contains an obvious synthetic instruction attempting to override the answer.
- The output shows what a naive retriever might pass along and what a trust filter would exclude.

This demo doesn't call a model and doesn't prove that filtering alone defeats indirect prompt injection. Retrieval provenance, access control, output validation, and testing all matter.

## Safe use

All documents are fictional and stored in the script. There are no external URLs, credentials, model APIs, or live targets.
