# FAQ-RAG
FAQ Retrieval-Augmented Generation with Sentence Transformers & T5

Notebook-first FAQ bot that:

- Stores FAQs as dense embeddings (SentenceTransformer + FAISS)
- Retrieves the closest Q/A pairs for a user query
- Uses a fine-tuned **T5 (“t5_faq”)** model to generate the final answer

---

## Dataset

- Source: Public FAQ JSON files downloaded from **Kaggle**
- Original data was spread across multiple JSONs with inconsistent fields  
- Pipeline:
  - Merge all files into **one clean JSON** (normalized keys, remove useless columns)
  - Keep only fields needed for QA (e.g., `question`, `answer`, optional `category`)
  - Create **train / test split** specifically for T5 fine-tuning (e.g., `train.json`, `test.json`)

---

## Project Structure

Main pieces you’ll see in this repo:

- `datasets/`
  - `faq_all.json` – merged + cleaned FAQ data
  - `train.json`, `test.json` – split for T5 fine-tuning

- `1. Format Data.ipynb`  
  Load Kaggle JSONs → merge → clean → save `faq_all.json` + train/test split.

- `2. Vectorize Docs.ipynb`  
  - Encode FAQ questions (and/or answers) using **SentenceTransformer**
  - Build a **FAISS** index
  - Save:
    - `docs.pkl` – stored questions, answers, metadata
    - `faiss.index` – dense vector index

- `3. Retrieval.ipynb`  
  - Encode incoming query
  - Use FAISS to get top-k similar FAQs
  - **Re-rank with a CrossEncoder** for better ordering
  - Prepare text context for the generator (T5 input string)

- `4. Train T5 Model.ipynb`  
  - Use `train.json` / `test.json`
  - For each training example:
    - Input: user question + retrieved FAQ context
    - Target: ground-truth FAQ answer
  - Fine-tune a **T5-small** model to become **`t5_faq`** (a domain FAQ generator) 

- `5. Inference.ipynb`  
  End-to-end pipeline:
  1. Take user question
  2. Retrieve closest FAQ embeddings from `faiss.index`
  3. Feed those top-k entries into the **`t5_faq`** model
  4. Generate the final natural-language answer

- Artifacts:
  - `docs.pkl`
  - `faiss.index`
  - `t5_faq` checkpoint (local folder or downloaded from Drive)

---

## End-to-End Flow


1. **User asks a question**  
2. **Retriever**  
   - Encode question with SentenceTransformer  
   - Search FAISS index for nearest FAQ vectors  
   - Re-rank with CrossEncoder for better semantic match  
3. **Generator (T5)**  
   - Build an input string: query + top-k retrieved Q/As  
   - `t5_faq` generates an answer in plain language  
4. **Response**  
   - Show generated answer (and, if desired, the supporting FAQs)

> My bias: this “retrieve, then generate” pattern is more flexible than pure retrieval, but you always have to keep an eye on hallucinations.

---

## Pretrained `t5_faq` Checkpoint (Google Drive)

Once your fine-tuned model is uploaded, link it here:

> **t5_faq model download:**  
> 👉 [Download from Google Drive](https://drive.google.com/drive/folders/1zes9ubranktsLCa3n0xtX2FmpQW27jai?usp=sharing)

Use this path in the training / inference notebooks instead of the base T5 model.

---

## Notes & Limitations

- Works **very well** when:
  - User questions are close to training phrasing
  - Typos, small grammar issues, or punctuation differences (dense embeddings handle these nicely)
- Tends to **struggle / hallucinate** when:
  - Questions are paraphrased heavily or go beyond the FAQ scope
  - The retriever pulls only loosely related entries, and T5 tries to “fill the gaps” creatively

If you want more semantic robustness, you’d likely need stronger retrievers and more paraphrased training data — but for FAQ-style, keyword-ish questions, this pipeline is a nice, compact sweet spot.

---
