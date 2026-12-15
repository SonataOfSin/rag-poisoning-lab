# RAG Poisoning Lab

A beginner lesson in retrieval augmented generation (RAG): an AI app looks up documents and uses them as context for an answer. This demo shows why the source and trust level of retrieved text matter.

## What you will learn

- What RAG means.
- How a simple retriever selects documents.
- How a misleading document can enter the retrieved context.
- Why provenance and trust labels help reviewers understand sources.

## Start here

Requires Python 3.10 or newer. No external packages, model, or network.

```sh
python main.py
```

## The scenario

The script has three fictional support documents. One contains normal support hours, one says weekend support is unavailable, and one contains an untrusted instruction claiming support is always open.

**Retrieval** means finding documents that seem related to a question. The script uses a tiny keyword counter: it compares words in the question with words in each document. It is intentionally simple and is not an embedding model.

The demo prints two views:

- **Naive context:** every selected document, with its source ID and trust label.
- **Trust-filtered context:** only documents labeled trusted.

## Read the result

Check which source IDs appear in both sections. The untrusted note may still appear in the naive context; the label makes its origin visible. Filtering it out reduces this example's risk, but it does not guarantee a safe or correct answer.

**Provenance** means where a piece of information came from. In a real RAG app, keep source identity and access permissions attached to retrieved content so the system and reviewer can judge it.

## Guided exercise

1. Open `main.py` and change `QUESTION` to another question using words from the fictional documents.
2. Run the script and see how the ranking changes.
3. Change one document's `trust` label and observe the filtered context.
4. Notice that changing a label is only useful if the label came from a real, reviewed policy.

## When this lesson is useful

This model helps explain risks in chatbots that search internal knowledge bases, support articles, or uploaded documents. It is useful when deciding how to track sources, restrict which documents a user can retrieve, and review suspicious content.

## Limits and safe use

The demo does not call a language model and does not perform real retrieval. A trust label by itself does not stop prompt injection; access controls, content handling, and output checks also matter. All data is fictional and local.
