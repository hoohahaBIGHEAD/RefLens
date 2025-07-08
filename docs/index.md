# RefLens: Evidence-Grounded Citation Checking with Multi-Agent LLM Framework

**SeungHoo Lee, JuneHyoung Kwon, Jooweon Choi, Jungmin Yun, Seunguk Yu, Yoonji Lee, Jinhee Jang and YoungBin Kim**

**Chung-Ang University, Seoul, Republic of Korea**

[**Project Page**](https://hoohahabighead.github.io/RefLens/) | [**Paper Analysis Site (Try analysis here)**](https://reflens.web.app/) | [**Code (All code will be released in July)**](https://github.com/hoohahaBIGHEAD/RefLens)

---

### **Abstract**
Accurate citation is vital to scholarly research credibility, yet 11-41% of papers contain reference errors, undermining research reproducibility and overloading reviewers. Current citation management tools rely on derived information, exposing users to hallucination risks and failing to provide comprehensive end-to-end verification. We present RefLens, a flexible modular multi-agent framework that leverages large language models for automated citation verification through two key innovations: (1) *Complete Workflow Integration* that automates the entire pipeline from PDF parsing to validation reports, and (2) *Evidence-Grounded Verification* that anchors all decisions in direct quotes from original source documents rather than summaries. Our evaluation shows that commercial LLMs outperform open-source models by 4-5% $F_{1}$ on SciCite, and a 35-participant study gave RefLens average ratings ≥ 4.15 out of 5 across value, trust, usability, and adoption intention. To the best of our knowledge, RefLens represents the first end-to-end automated system for comprehensive citation validation, combining technical excellence with practical utility for a wide range of academic workflows.

### **Framework Architecture**
![image](https://github.com/user-attachments/assets/5b9f0932-86c6-4eb4-8bc1-c09904f927a7)
**Overview of RefLens.** The framework operates through two main phases: (1) **Preprocessing** where the PDF Processor extracts citations and references from the target paper, and the Crawler automatically acquires missing reference documents, and (2) **Verification and Report Generation** where the Citation Verifier and Reference Verifier analyze citation-source pairs to produce dual complementary reports for comprehensive citation validation.

---

### **Key Results**
We evaluated 20 language models on the SciCite benchmark for citation intent classification. Commercial models consistently demonstrated a performance advantage over open-source alternatives, informing our decision to use a hybrid architecture in RefLens for maximum accuracy and accessibility.

| Rank | Model                 | F1-Score |
| :--- | :-------------------- | :------- |
| 1    | Claude Sonnet 3.7     | 82.91    |
| 2    | Claude Sonnet 3.5     | 82.64    |
| 3    | Claude Haiku 3.5      | 81.80    |
| 4    | ChatGPT 4o            | 81.35    |
| 5    | Gemini Flash 2.0      | 79.49    |
| 6    | Qwen 2.5 – 14B        | 78.33    |
| 7    | Gemma 2 – 27B         | 77.86    |
| 8    | Mistral Nemo – 12B    | 77.39    |
| 9    | Gemma 2 – 9B          | 75.12    |
| 10   | Phi 3 Medium – 14B    | 74.67    |
| 11   | LLaMA 3 – 8B          | 74.39    |
| 12   | ChatGPT 4o-mini       | 73.53    |
| 13   | Qwen 2 – 7B           | 72.89    |
| 14   | LLaMA 3.1 – 8B        | 72.46    |
| 15   | Claude Haiku 3        | 72.38    |
| 16   | Gemma 2 – 2B          | 68.79    |
| 17   | Phi 3.5 Mini – 3.8B   | 68.25    |
| 18   | LLaMA 3.2 – 3B        | 67.99    |
| 19   | Gemini Flash Lite 2.0 | 57.30    |
| 20   | LLaMA 3.2 – 1B        | 45.44    |

---
*Please visit our [project page](https://hoohahabighead.github.io/RefLens/) or try an analysis at our [paper analysis site](https://reflens.web.app/).*
