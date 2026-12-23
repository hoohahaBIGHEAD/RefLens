# RefLens: End-to-End Evidence-Grounded Citation Verification with LLM Agents

**SeungHoo Lee, JuneHyoung Kwon, Jooweon Choi, JungMin Yun, Seunguk Yu, Yoonji Lee, Jinhee Jang, and YoungBin Kim**

Chung-Ang University, Seoul, Republic of Korea

**AAAI 2026 · System Demonstrations**  
*Proceedings of the AAAI Conference on Artificial Intelligence*, 40(48), 41625–41627. Published March 14, 2026.  
[doi.org/10.1609/aaai.v40i48.42361](https://doi.org/10.1609/aaai.v40i48.42361)

[**AAAI publication**](https://ojs.aaai.org/index.php/AAAI/article/view/42361) · [**PDF**](https://ojs.aaai.org/index.php/AAAI/article/download/42361/46322) · [**AAAI demo video**](https://ojs.aaai.org/index.php/AAAI/article/view/42361/46619)  
[**Code**](https://github.com/hoohahaBIGHEAD/RefLens-app) · [**Paper analysis site**](https://reflens.web.app/)

---

### Overview

RefLens checks citations in a paper against the original sources. It pairs each citation with the relevant passages so readers can inspect the evidence for themselves. An interactive report brings these checks together for the full paper.

In the study reported at AAAI 2026, 35 participants rated RefLens on a five-point scale. Mean scores were 4.34 for overall value, 4.15 for information quality and trust, 4.19 for usability, and 4.28 for adoption intention.

### **Framework Architecture**
![image](https://github.com/user-attachments/assets/5b9f0932-86c6-4eb4-8bc1-c09904f927a7)
**Overview of RefLens.** The framework operates through two main phases: (1) **Preprocessing** where the PDF Processor extracts citations and references from the target paper, and the Crawler automatically acquires missing reference documents, and (2) **Verification and Report Generation** where the Citation Verifier and Reference Verifier analyze citation-source pairs to produce dual complementary reports for comprehensive citation validation.

---

### Supplementary experiment on citation intent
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

[Read the published paper](https://ojs.aaai.org/index.php/AAAI/article/download/42361/46322) · [Watch the demonstration](https://ojs.aaai.org/index.php/AAAI/article/view/42361/46619) · [Browse the code](https://github.com/hoohahaBIGHEAD/RefLens-app)
