# Writing Sample: Douban Reviews of *The Blue Kite*

Thanks for stopping by and taking a look! This is the companion to my writing sample on how viewers on Douban make sense of [*The Blue Kite*](https://www.kanopy.com/en/product/blue-kite) (蓝风筝, dir. Tian Zhuangzhuang, 1993). The paper is mostly close reading of what viewers wrote. The materials here helped me see the bigger patterns in how people talk about the film, and they show how I found my way to the reviews I read closely to understand those patterns. Feel free to look around, and I'm always happy to hear questions or thoughts.

The paper is titled "Bitterness without Sweetness: Making Sense of China's Revolutionary Past in Social Media Reviews of *The Blue Kite*." The film, banned in mainland China, follows one family through the Anti-Rightist Campaign, the Great Leap Forward, and the Cultural Revolution. It is available to stream on [Kanopy](https://www.kanopy.com/en/product/blue-kite) with most university library logins.

**Research question.** How do viewers make sense of suffering brought about by the very revolution that promised to end it, and how do they explain its causes and assign responsibility?

## Start here

- **Online supplement (PDF)** → [`supplement/Blue_Kite_Online_Supplement.pdf`](supplement/Blue_Kite_Online_Supplement.pdf): Figures S1–S2 and Tables S1–S3, formatted as in the paper.
- **Figure 1, interactive** → [Open the topic map](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html). Hover over a circle to see the words that define a topic, or over a word to see which topics use it. Words appear in English and Chinese ([English only](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html?lang=en) · [Chinese only](https://jiayizhang-k.github.io/Writing-sample/results/LDAvis_seeded_en.html?lang=zh)).
- **The two t-SNE word maps and their keyword tables** (footnote 3; Figures S1–S2, Table S1) → [`results/tsne/`](results/tsne/)
- **Responsibility coding** (footnote 1; Table S3) → [`hand_coding/responsibility_codebook.md`](hand_coding/responsibility_codebook.md)
- **Full analysis code** → [`code/blue_kite_analysis.Rmd`](code/blue_kite_analysis.Rmd)

## Paper ↔ repository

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

## Repository layout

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

## Methods

Computational methods are used to guide close reading, not to replace it.

1. **Preprocessing** (`quanteda`): Chinese word segmentation with character names kept as single tokens; standard and custom stopword lists; paragraphs as documents (1,989 paragraphs from 306 long reviews); words used at least 5 times in at least 3 paragraphs.
2. **Exploratory maps** (`Rtsne`): t-SNE of the 80 most frequent and the 80 most distinctive (TF-IDF) words.
3. **Unsupervised LDA**: k = 8, chosen after comparing values of k from 4 to 15; 100 fits from different random starts, with the most typical fit reported.
4. **Seeded LDA** (`seededlda`): a seed dictionary of 7 topics, built from the exploratory models with explicit rules for each seed word, plus 3 residual topics; 100 fits.
5. **Close reading and hand coding**: every quoted review was read in full. Two coding schemes, for the attribution of responsibility and for the folk belief *kefu*; their codebooks and counts are in [`hand_coding/`](hand_coding/).

## Code

All analysis code is in [`code/blue_kite_analysis.Rmd`](code/blue_kite_analysis.Rmd) (R Markdown, R ≥ 4.5). Package versions are printed at the end of the file.

| Section | Contents |
|---|---|---|
| 0–2 | Packages; loading and cleaning; tokenization and stopwords |
| 3–6 | Word counts and collocates; export of *kefu* passages for hand coding; paragraph corpus |
| 7 | t-SNE word maps |
| 8 | Unsupervised LDA: choosing k, 100 fits, most typical fit, stability |
| 9 | Seeded LDA: seed rules, 100 fits, stability, and the gender test (with its possible outcomes stated in advance) |
| 10 | Where key unseeded words land |
| 11 | Robustness: random starts, residual topics, alternative dictionaries, review-level model |
| 12 | LDAvis topic map |

All results come from one final run. An earlier full run produced byte-for-byte identical data files; only the label placement in the t-SNE figures differs.

## Data and privacy

306 long reviews (2005–2026) and 1,079 short comments from the film's Douban page (film ID 1303967; Douban shows the page only to logged-in users), collected with [douban-reception-scraper](https://github.com/jiayizhang-k/douban-reception-scraper). **Review texts are not redistributed.** Many reviews discuss politically sensitive history, so the raw texts, user information, and review-level hand codes are kept private to protect reviewers. Reviews quoted in the paper are identified by their Douban review IDs. Apart from the short excerpts in Table S2, which are given without review IDs, no file in this repository contains review text.

## Author

Jiayi Zhang, M.A. candidate in East Asian Studies, UCLA · [jiayizhang-k.github.io](https://jiayizhang-k.github.io)

## License

Code: MIT (see `LICENSE`). The license covers the code only, not the Douban review texts.
