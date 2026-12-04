# *The Blue Kite* on Douban: Writing Sample Materials

Thanks for stopping by and taking a look! This is the companion to my writing sample on how viewers on Douban make sense of [*The Blue Kite*](https://www.kanopy.com/en/product/blue-kite) (蓝风筝, dir. Tian Zhuangzhuang, 1993).

The paper is mostly close reading of what viewers wrote. The materials here helped me see the bigger patterns in how people talk about the film, and they show how I found my way to the reviews I read closely to understand those patterns. Feel free to look around, and I'm always happy to hear questions or thoughts.

## Quick links

| Looking for… | Go to |
|---|---|
| **All online figures and tables in one PDF** | [Online supplement](supplement/Blue_Kite_Online_Supplement.pdf) (Figures S1–S2, Tables S1–S3) |
| **Figure 1, interactive** | [Open the topic map](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html): hover over a circle or a word ([English only](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html?lang=en) · [Chinese only](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html?lang=zh)) |
| **The two t-SNE word maps** (footnote 3) | [Figures S1–S2 and Table S1](results/tsne/) |
| **How reviews were coded for responsibility** (footnote 1) | [Codebook and counts](hand_coding/responsibility_codebook.md) (Table S3) |
| **How viewers use the folk belief *kefu*** | [Codebook, counts, and texts](hand_coding/kefu_codebook.md) (Table S2) |
| **The analysis code** | [`blue_kite_analysis.Rmd`](code/blue_kite_analysis.Rmd) |

## About the paper

**"Bitterness without Sweetness: Making Sense of China's Revolutionary Past in Social Media Reviews of *The Blue Kite*."** The film, banned in mainland China, follows one family through the Anti-Rightist Campaign, the Great Leap Forward, and the Cultural Revolution. It is available to stream on [Kanopy](https://www.kanopy.com/en/product/blue-kite) with most university library logins.

The paper builds on an earlier study of reviews of *Farewell My Concubine* and *To Live*, co-authored with Chandler Rosenberger ([Zhang and Rosenberger 2026](https://doi.org/10.1007/s10767-026-09590-4)), and turns to a more difficult case: *The Blue Kite* ends without any promise that its losses will be redeemed.

**Research questions.** How do people make sense of suffering brought about by the very revolution that promised to end it? What explanations do viewers find for this suffering, and how important is figuring out who was responsible in their attempts to come to terms with the past?

## More detail

Click to expand.

<details>
<summary><b>Every table and figure in the paper, and where to find it</b></summary>

| In the paper | Where to see it | Repository file |
|---|---|---|
| Data and Methods, footnote 1: responsibility coding (74 long reviews) | Table S3 | [`hand_coding/responsibility_codebook.md`](hand_coding/responsibility_codebook.md) |
| Mapping the Reviews, footnote 3: two t-SNE word maps and keyword tables | Figures S1–S2, Table S1 | [`results/tsne/`](results/tsne/): both maps with keyword tables |
| Table 1: unsupervised LDA (eight topics) | In the paper | [`results/topic_models/lda_summary.csv`](results/topic_models/lda_summary.csv); choice of k: [`k_selection.csv`](results/topic_models/k_selection.csv) |
| Figure 1: intertopic distance map (seeded LDA) | In the paper; interactive version online | [Interactive map](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html) ([`results/LDAvis_seeded_en.html`](results/LDAvis_seeded_en.html)); Chinese original: [`results/LDAvis_seeded_standalone.html`](results/LDAvis_seeded_standalone.html) |
| Appendix Table A1: seed dictionary | In the paper | [`results/topic_models/seed_paragraph_counts.csv`](results/topic_models/seed_paragraph_counts.csv) (paragraphs containing each seed word) |
| Appendix Table A2: seeded LDA topics, share and stability | In the paper | [`stability_seeded_topics.csv`](results/topic_models/stability_seeded_topics.csv), [`seeded_topic_prevalence.csv`](results/topic_models/seeded_topic_prevalence.csv) |
| Explaining Misfortune: where unseeded words (母亲, 丈夫, 树娟) land | Discussed in the text | [`results/topic_models/stability_word_landing.csv`](results/topic_models/stability_word_landing.csv) |
| Explaining Misfortune: the Gender test topic | Discussed in the text | [`gender_topic_words.csv`](results/topic_models/gender_topic_words.csv); robustness checks: [`robustness.csv`](results/topic_models/robustness.csv) |
| Explaining Misfortune: *kefu* (克夫) | Table S2 | [`hand_coding/kefu_codebook.md`](hand_coding/kefu_codebook.md) |

</details>

<details>
<summary><b>Methods</b></summary>

Computational methods are used to guide close reading, not to replace it.

1. **Preprocessing** (`quanteda`): Chinese word segmentation with character names kept as single tokens; standard and custom stopword lists; paragraphs as documents (1,989 paragraphs from 306 long reviews); words used at least 5 times in at least 3 paragraphs.
2. **Exploratory maps** (`Rtsne`): t-SNE of the 80 most frequent and the 80 most distinctive (TF-IDF) words.
3. **Unsupervised LDA**: k = 8, chosen after comparing values of k from 4 to 15; 100 fits from different random starts, with the most typical fit reported.
4. **Seeded LDA** (`seededlda`): a seed dictionary of 7 topics, built from the exploratory models with explicit rules for each seed word, plus 3 residual topics; 100 fits.
5. **Close reading and hand coding**: every quoted review was read in full. Two coding schemes, for the attribution of responsibility and for the folk belief *kefu*; their codebooks and counts are in [`hand_coding/`](hand_coding/).

</details>

<details>
<summary><b>Code: what each section of the R Markdown file does</b></summary>

All analysis code is in [`code/blue_kite_analysis.Rmd`](code/blue_kite_analysis.Rmd) (R Markdown, R ≥ 4.5). Package versions are printed at the end of the file.

| Section | Contents |
|---|---|
| 0–2 | Packages; loading and cleaning; tokenization and stopwords |
| 3–6 | Word counts and collocates; export of *kefu* passages for hand coding; paragraph corpus |
| 7 | t-SNE word maps |
| 8 | Unsupervised LDA: choosing k, 100 fits, most typical fit, stability |
| 9 | Seeded LDA: seed rules, 100 fits, stability, and the gender test (with its possible outcomes stated in advance) |
| 10 | Where key unseeded words land |
| 11 | Robustness: random starts, residual topics, alternative dictionaries, review-level model |
| 12 | LDAvis topic map |

All results come from one final run. An earlier full run produced byte-for-byte identical data files; only the label placement in the t-SNE figures differs.

</details>

<details>
<summary><b>Repository layout</b></summary>

```
README.md                         this guide
supplement/
  Blue_Kite_Online_Supplement.pdf Figures S1–S2, Tables S1–S3
code/
  blue_kite_analysis.Rmd          full R analysis (cleaning → t-SNE → LDA → seeded LDA → LDAvis)
  tsne_glossary.csv               English labels for the t-SNE maps
hand_coding/
  responsibility_codebook.md      codebook and counts (Table S3)
  kefu_codebook.md                codebook, counts, and texts for the folk label kefu (Table S2)
results/
  LDAvis_seeded_en.html           Figure 1, interactive (bilingual)
  LDAvis_seeded_standalone.html   Figure 1, Chinese original
  tsne/                           t-SNE word maps and keyword tables (Figures S1–S2, Table S1)
  topic_models/                   tables behind Table 1, Tables A1–A2, and the robustness checks
```

</details>

## Data and privacy

306 long reviews (2005–2026) and 1,079 short comments from the film's Douban page (film ID 1303967; Douban shows the page only to logged-in users), collected with [douban-reception-scraper](https://github.com/jiayizhang-k/douban-reception-scraper). **Review texts are not redistributed.** Many reviews discuss politically sensitive history, so the raw texts, user information, and the review-level responsibility codes are kept private to protect reviewers. Reviews quoted in the paper are identified by their Douban review IDs. Apart from the short excerpts in Table S2, which are given without review IDs, no file in this repository contains review text.

## Author

Jiayi Zhang, M.A. candidate in East Asian Studies, UCLA · [jiayizhang-k.github.io](https://jiayizhang-k.github.io)

## License

Code: MIT (see `LICENSE`). The license covers the code only, not the Douban review texts.
