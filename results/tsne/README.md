# t-SNE Word Maps (Figures S1–S2, Table S1)

These two maps and their keyword tables accompany footnote 3 of the paper (section "Mapping the Reviews"). They were the first, exploratory step of the analysis: they suggested the themes that later guided the seed dictionary (Appendix Table A1) and the close reading.

The same figures and table, formatted as in the paper, are in the [online supplement (PDF)](../../supplement/Blue_Kite_Online_Supplement.pdf).

**How to read them.** Each point is a word. Words that are used in the same paragraphs of the 306 long reviews (1,989 paragraphs) sit close together (t-SNE, perplexity 20; van der Maaten and Hinton 2008). Colors and shapes mark five k-means clusters, computed separately for each map, so cluster numbers do not correspond between the two figures. Nearness *within* a cluster is meaningful; distances *between* clusters are not. Words are shown in English; the tables give the Chinese originals.

In both maps, terms for family relationships (Mother, Father, Stepfather, Husband) sit close to terms for the political campaigns (Rightist, Red Guards, Criticize and Denounce).

## Figure S1. The 80 most frequent words

![t-SNE map of the 80 most frequent words](fig_tsne_freq.png)

**Table S1, Panel A.** Top terms by cluster

| Cluster | Label | Top terms | Other key terms |
|---|---|---|---|
| 1 | Politics in Ordinary Life | Era (时代), Politics (政治), Story (故事), Child (孩子), Shot (镜头), Family (家庭), Time (时间), Audience (观众), Tragedy (悲剧), Nation (国家) | Memory (记忆) |
| 2 | The Fifth Generation and the Ban | Director (导演), Tian Zhuangzhuang (田壮壮), China (中国), Period (年代), To Live (活着), Art (艺术), Work (作品), Farewell My Concubine (霸王别姬), Banned (被禁), Ten Years (十年) | Fifth Generation (第五代) |
| 3 | Reviewers’ Reflections | History (历史), Daily Life (生活), Society (社会), Authentic (真实), Individual (个人), Hope (希望), Experience (经历), Lü Liping (吕丽萍), Problem (问题), At the Time (当时) | Calm (平静), Blue (蓝色), Freedom (自由) |
| 4 | The Fathers and the Campaigns | Tietou (铁头), Campaign (运动), Cultural Revolution (文革), Mom (妈妈), Stepfather (继父), Father (父亲), Dad (爸爸), Uncle (叔叔), Rightist (右派), Criticize and Denounce (批斗) | Red Guards (红卫兵), Revolution (革命), The Party (党), Counterrevolutionary (反革命), Rectification (整风) |
| 5 | Shujuan, Her Son, and Her Husbands | Mother (母亲), Shujuan (树娟), Fate (命运), Crow (乌鸦), Character (人物), Husband (丈夫), Home (家), Son (儿子), Shaolong (少龙), Mother and Son (母子) | — |

## Figure S2. The 80 most distinctive words (TF-IDF)

![t-SNE map of the 80 most distinctive words by TF-IDF](fig_tsne_tfidf.png)

**Table S1, Panel B.** Top terms by cluster

| Cluster | Label | Top terms | Other key terms |
|---|---|---|---|
| 1 | The Fifth Generation, the Ban, and History | History (历史), Director (导演), China (中国), Tian Zhuangzhuang (田壮壮), Period (年代), Society (社会), To Live (活着), Individual (个人), Work (作品), Happiness (幸福) | Farewell My Concubine (霸王别姬), Banned (被禁), Ten Years (十年), Calm (平静), Fifth Generation (第五代) |
| 2 | Living Through the Era | Cultural Revolution (文革), Authentic (真实), Time (时间), Nation (国家), Experience (经历), Natural (自然), Expression (表现), At the Time (当时), Ordinary (普通), Background (背景) | Counterrevolutionary (反革命), Rectification (整风) |
| 3 | Politics and the Family Story | Politics (政治), Campaign (运动), Story (故事), Mom (妈妈), Child (孩子), Fate (命运), Dad (爸爸), Uncle (叔叔), Character (人物), Shot (镜头) | — |
| 4 | The Family and the Campaigns | Tietou (铁头), Mother (母亲), Shujuan (树娟), Crow (乌鸦), Stepfather (继父), Father (父亲), Rightist (右派), Husband (丈夫), Red Guards (红卫兵), Criticize and Denounce (批斗) | Revolution (革命), Lü Liping (吕丽萍), The Party (党) |
| 5 | General Commentary (mixed) | Era (时代), Daily Life (生活), Family (家庭), Home (家), Audience (观众), Art (艺术), Zhu Ying (朱瑛), Hope (希望), Problem (问题), Reality (现实) | Blue (蓝色), Freedom (自由) |

## Notes

- **Top terms** are the ten highest-weighted words in each cluster (by frequency in Figure S1, by TF-IDF weight in Figure S2). **Other key terms** are campaign, ban, and gender words and words left unseeded in the seeded model that also fall in the cluster.
- Cluster labels are my own summaries of each cluster's vocabulary.
- 自然 ("Natural") often appears in 三年自然灾害, "the three years of natural disasters," the official term for the 1959–61 famine; elsewhere it means "naturally" or "nature."
- English labels come from [`code/tsne_glossary.csv`](../../code/tsne_glossary.csv). The maps are produced by section 7 of [`code/blue_kite_analysis.Rmd`](../../code/blue_kite_analysis.Rmd); the data files are in [`tsne_cluster_terms.csv`](tsne_cluster_terms.csv).
