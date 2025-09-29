### AI System Architecture

Our AI system is built on a modular architecture composed of three core models that work together to provide comprehensive legal analysis and guidance. This pipeline automates the process from document ingestion to generating actionable legal advice.

---

## Project Source Code

The full source code for this project was not uploaded directly to GitHub due to file size limitations. Instead, it is available for download via Google Drive.

* Project Source Code Download (Google Drive)
https://drive.google.com/drive/folders/12PYp2oXJz6TJUeiVTEkIxr9mdMlKZVzq?usp=sharing

---

### AI Model Directory Structure

| File/Directory | Description |
| :--- | :--- |
| AI_model/ | The main directory for all AI models and related files. |
| ├── 01_KLUE-BERT_classification_model.pt | [cite_start]Legal Clause Classification Model: This model is based on the KLUE-BERT architecture, a Korean-specific variant of the BERT model[cite: 912, 914]. [cite_start]Its primary function is to classify legal clauses as either favorable or unfavorable to the user, acting as the initial step in flagging potential risks in a contract or legal document[cite: 913, 915]. [cite_start]We fine-tuned this model on a dataset of 1,021 legal clauses, achieving a validation accuracy of 98.7%[cite: 917, 922]. |
| ├── 02_case_embedding_faiss_model.pt | [cite_start]Case Embedding and Search Model: This model combines sentence embeddings from a model like KoSBERT with a FAISS index to enable semantic search[cite: 934, 938]. [cite_start]It's designed to embed legal case precedents into a vector space, allowing for the quick retrieval of similar cases[cite: 934, 940]. [cite_start]When a user queries a legal situation or clause, this system searches a database of precedents (sourced from a publicly available dataset) to find similar cases and provide relevant examples[cite: 935, 942]. |
| └── 03_legal_guidance_model.pt | [cite_start]Legal Guidance Generation Model: This is a fine-tuned large language model (LLM), likely based on a model such as KoAlpaca-PolyGlot-5.8B[cite: 1029]. [cite_start]Its role is to generate clear, structured legal guidance in a consistent tone[cite: 993]. [cite_start]It takes the output from the classification and case search models and translates it into a human-readable explanation, suggesting improvements or outlining the legal implications of a given clause[cite: 994, 1022]. [cite_start]We used a LoRA (Low-Rank Adaptation) technique for efficient fine-tuning[cite: 1032]. |

---

### Overall Workflow

The three models form a powerful, automated pipeline:

1.  A user uploads a legal document.
2.  [cite_start]The document's clauses are extracted and processed by the 01_KLUE-BERT model, which classifies them as favorable or unfavorable[cite: 913].
3.  [cite_start]Simultaneously, key clauses are sent to the 02_case_embedding_faiss model to find and retrieve similar legal precedents[cite: 942].
4.  [cite_start]The combined results from the classification and search models are then sent to the 03_legal_guidance_model[cite: 1022].
5.  [cite_start]This final model generates a comprehensive legal guide that summarizes the risks, cites relevant precedents, and provides actionable suggestions for improving the document[cite: 1022].

[cite_start]This integrated approach ensures a fast, accurate, and highly relevant legal analysis, making complex legal information accessible to everyone[cite: 1035].