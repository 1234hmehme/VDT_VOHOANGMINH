# Cross-Lingual Summarization into Vietnamese

This repository contains experiments evaluating different architectures for Cross-Lingual Summarization (CLS) targeting Vietnamese as the output language. The study focuses on translating and summarizing source documents from English (EN) and Chinese (ZH) into Vietnamese (VI).

## 📂 Repository Structure & Experiments

The project is divided into four main Jupyter Notebooks, each representing a specific experimental setup evaluating different methodologies across two distinct datasets.

### 1. Pipeline Approaches (Cascade Models)
These notebooks evaluate traditional cascade pipelines: 
* **Translate-then-Summarize:** Translates the full source document to Vietnamese first, then summarizes it.
* **Summarize-then-Translate:** Condenses the source document in its native language first, then translates the short summary to Vietnamese.

* 📄 **`crosslingual-viettel-crossum-2pipelines-ipynb`**: Evaluates both pipeline architectures on the **CrossSum** dataset (news articles).
* 📄 **`crosslingual-viettel-wikilingual-2pipelines.ipynb`**: Evaluates both pipeline architectures on the **WikiLingua** dataset (instructional step-by-step guides).

### 2. LLM Zero-Shot Generation
These notebooks establish a baseline for modern foundation models, prompting a Large Language Model (LLM) to directly read the source text and generate a Vietnamese summary in a single pass without explicit fine-tuning.

*  **`crosslingual_viettel_Crossum_Zeroshot.ipynb`**: Evaluates the zero-shot approach on the **CrossSum** dataset.
*  **`crosslingual_viettel_Wikilingual_Zeroshot.ipynb`**: Evaluates the zero-shot approach on the **WikiLingua** dataset.

---

##  Models Utilized

To ensure fairness and consistency across the experiments, comparable parameter-scale models were utilized for the distinct tasks:

* **Machine Translation Pipeline:** 
  * `Helsinki-NLP/opus-mt-en-vi` (MarianMT)
  * `Helsinki-NLP/opus-mt-zh-vi` (MarianMT)
* **Summarization Pipeline:** 
  * `sshleifer/distilbart-cnn-12-6` (English texts)
  * `csebuetnlp/mT5_multilingual_XLSum` (Chinese and Vietnamese texts)
* **Zero-Shot LLM:** 
  * `Qwen/Qwen2.5-1.5B-Instruct`

---

## 📊 Key Findings & Evaluation

Summaries are evaluated using the standard ROUGE metric suite (ROUGE-1, ROUGE-2, ROUGE-L, and ROUGE-Lsum) against human-curated references. 

* **Best Performance:** The **Summarize-then-Translate** pipeline consistently yielded the highest ROUGE scores across both datasets. By condensing the semantic core before the machine translation bottleneck, this approach significantly minimizes catastrophic cascading errors.
* **LLM Limitations:** The parameter-efficient zero-shot LLM baseline struggled with complex cross-lingual instructions (particularly on Chinese texts), underscoring the need for dedicated task fine-tuning or contrastive learning approaches in low-resource settings.

---

##  Author
**Vo Hoang Minh**  
*Artificial Intelligence Engineering, University of Information Technology (UIT) - VNUHCM*

##  Acknowledgements
This research was conducted with the support of the **Viettel Artificial Intelligence Center (Viettel Group)**. Special thanks to **Mr. Xuan-Dung Doan** for his invaluable mentorship, guidance, and support throughout the duration of these experiments.
