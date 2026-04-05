# Answer Key — All CSS Course Quizzes
*Instructor reference. Distribute to students after each module is completed.*

---

# Quiz 1: Foundations of Computational Social Science

## Part A: Short Answer

**Q1. Model Answer:**
Traditional survey and administrative data are collected through deliberate researcher or institutional design — the researcher decides what to ask and when. Digital trace data are generated as a byproduct of behavior (clicking, posting, transacting), making them observational records of action rather than self-reports of attitudes. This matters for validity because trace data can reduce social desirability bias and capture behavior in near-real-time, but it also introduces selection bias (who is online?), measurement ambiguity (what does a "like" mean?), and platform dependency.

**Q2. Model Answer:**
Social desirability bias occurs when respondents answer survey questions in ways they believe are socially acceptable rather than truthfully. It is particularly relevant for CSS because passively collected digital data — such as search queries, browsing history, or purchase records — are not subject to the same presentation concerns. A well-documented example is the gap between survey-reported racial prejudice (which declined steadily) and racially charged Google search terms (which Stephens-Davidowitz documented as persistent), suggesting surveys underestimate prejudice.

**Q3. Model Answer:**
Algorithmic confounding occurs when platform recommendation and curation algorithms — not organic user preferences — determine what content users see and what behaviors are recorded. This means that what appears to be a social pattern (e.g., increasing political engagement) may actually reflect a change in the algorithm's logic rather than a change in users' behavior. Pre-digital data lacked this complication because survey responses and administrative records were not shaped by a profit-maximizing curation system operating between the researcher and the social reality of interest.

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
The `gssr` package bundles the cumulative GSS data internally. `data(gss_all)` loads it into the R session without requiring an internet connection or manual download. This is the standard workflow documented in the package.

*Why the others are wrong:* (a) There is no live NORC server download. (c) `gssr` removes the need for manual Stata import. (d) There is no live SQL connection.

**Q5. Correct Answer: c)**
boyd & Crawford argue that Big Data embeds invisible theoretical assumptions in what is collected, what is excluded, and how it is categorized. The "objectivity" of large N is epistemologically misleading. This is the core of their "critical questions" framework.

*Why the others are wrong:* (a) and (b) are precisely the claims they refute. (d) overstates the limitation — causal inference from Big Data is possible with appropriate designs.

---

## Part C: Code Interpretation

**Q6.** The `pct_missing` column shows the proportion of respondents each year who did not answer the `attend` (church attendance) variable. GSS variables routinely have missing rates of 5–30% depending on the item and year, because the GSS uses a split-ballot design where not all questions are asked of all respondents. Computing this before analysis is essential because (1) missing data mechanisms may be non-random (MNAR), which would bias estimates, and (2) listwise deletion in a model with multiple GSS variables can dramatically reduce the effective sample size in ways that are invisible if not checked explicitly.

**Q7.** GSS variables commonly arrive as labelled integer vectors (class `haven_labelled`) that carry value labels (e.g., 0 = "Not applicable", 8 = "Don't know", 9 = "No answer") but are not automatically converted to `NA`. When `haven_labelled` vectors are passed to `mean()`, R may return `NA` with a type warning because the class is not recognized as standard numeric. The fix is to use `haven::zap_labels()` to strip labels and then recode special values (8, 9, 0, etc.) as `NA` before computing means. This is a fundamental data-cleaning step in any GSS workflow.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- A specific digital trace data source (e.g., Twitter/X retweet networks, Reddit cross-posting, YouTube comment data) with a plausible operationalization of polarization (e.g., cross-partisan retweeting rates, sentiment divergence).
- At least two validity threats from the module: algorithmic confounding (platform sorting affects who sees what), selection bias (Twitter users ≠ general population), social desirability bias (irrelevant for trace data but present if surveys are used), measurement validity (does retweeting = endorsement?).
- Use of GSS as benchmark: e.g., use GSS partisan identity and tolerance items to validate that the Twitter-derived polarization measure correlates with survey-based measures in the expected direction.
- Honest discussion of tradeoffs: trace data offers scale and behavioral validity; GSS offers representativeness and conceptual validity. Neither alone is sufficient for strong inference.
- Optional strong additions: mention of estimand (what causal quantity?), pre-registration, or platform API access limitations post-2023.

---
---

# Quiz 2: Qualitative Foundations and Computational Grounded Theory

## Part A: Short Answer

**Q1. Model Answer:**
Nelson's three steps are: (1) *pattern detection* — use unsupervised methods (e.g., LDA, TF-IDF clustering) to identify unexpected patterns in the corpus without imposing prior categories; (2) *pattern refinement* — bring qualitative interpretive reading to selected texts to understand what the computational patterns mean substantively; (3) *validation* — use supervised or human-coding methods to confirm that the refined categories are reliable and generalizable. Beginning with unsupervised detection is deliberate: it allows the data to surface categories the researcher may not have anticipated, which is the original goal of grounded theory — theoretical openness to the empirical material.

**Q2. Model Answer:**
Deductive reasoning starts from theory and tests predictions. Inductive reasoning derives generalizations from accumulated observations. Abductive reasoning infers the best explanation for a surprising or anomalous observation. Abduction is particularly salient in large corpus work because unexpected TF-IDF terms, unusual topic co-occurrences, or out-of-place framing patterns often signal phenomena the researcher's prior theory does not explain — creating a productive moment of theoretical revision that neither pure deduction nor induction captures well.

**Q3. Model Answer:**
Computational text analysis *supplements* qualitative coding when: (a) the corpus is too large for full human reading, but the theoretical constructs are well-defined; (b) it is used to sample documents for close reading rather than to produce final codes; or (c) it performs a gatekeeping function (e.g., identifying relevant documents). It can *replace* qualitative coding when: (a) the task is well-specified and validated against human judgments; (b) the construct is unambiguous enough to be operationalized lexically or probabilistically; (c) scale and speed requirements make human coding impractical and the cost of some classification error is acceptable. Two guiding criteria: (1) Is the construct sufficiently well-defined that a computer can approximate what a trained coder would do? (2) Has the automated measure been validated against human judgments on a representative sample?

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
TF-IDF scores are high when a word is frequent in a specific document *and* rare across the corpus. "Caravan" scores 0.87 because it distinguishes this document from the rest; "immigration" scores 0.04 because it appears in nearly every post, making its inverse document frequency close to zero.

*Why the others are wrong:* (a) TF-IDF is not a raw frequency count. (c) TF-IDF does not measure semantic similarity, only distributional distinctiveness. (d) TF-IDF scores have no statistical threshold; magnitude depends on corpus size and term distribution.

**Q5. Correct Answer: c)**
LDA estimates word-topic and topic-document distributions via a generative probabilistic model. With only 200 documents, the model has too few observations to stably estimate these distributions — topics will vary substantially across model runs and will be highly sensitive to preprocessing choices and random initialization.

*Why the others are wrong:* (a) Stopwords affect quality but are not a hard requirement for LDA to run. (b) LDA is a mixed-membership model: each document has a distribution over all topics, not exclusive assignment. (d) LDA is unsupervised.

---

## Part C: Code Interpretation

**Q6.** The TF-IDF pipeline identifies the words most distinctive to each individual article, not the most common words overall. The output shows that `article_001` is characterized by legislative procedure vocabulary and `article_002` by macroeconomic vocabulary. In Nelson's Step 1, this kind of automated distinctive-term extraction allows the researcher to detect thematic clusters across a large corpus without reading every document — the pattern of distinctive terms across articles is itself an empirical signal that can be used to develop or refine a typology of news frames.

**Q7.** The substantial overlap between topics 2 and 4 (7 of top 10 terms shared) suggests the model has over-extracted topics — the corpus may genuinely contain fewer than 5 distinct thematic clusters, or *k* = 5 is too large for the corpus size. This is a sign of topic instability. The student should: (a) try *k* = 3 or 4; (b) inspect topic coherence metrics; (c) consider whether the corpus needs more aggressive preprocessing (e.g., phrase collocation, domain stopwords).

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- Recognition that CGT assumes the corpus is interpretable through the researcher's cultural/linguistic competence — multilingual WhatsApp data with slang and coded language violates this assumption.
- Step 1 modifications: standard LDA may underperform on short, informal messages; BERTopic or other embedding-based topic models may be more appropriate. Multilingual models (e.g., mBERT) would be needed.
- Step 2 modifications: interpretive close reading must involve community members or native speakers; the researcher cannot assume their reading of coded protest language is accurate.
- Step 3: validation against external criteria (e.g., known event timelines, participant interviews) is especially important.
- Ethical considerations: WhatsApp data from a protest movement raises serious issues — consent (participants did not consent to research use), risk of exposure (repression, legal consequences), data security, and whether analysis serves or harms the movement. IRB review and community consultation are essential.

---
---

# Quiz 3: Measurement — Scales, Factors, and Reliability

## Part A: Short Answer

**Q1. Model Answer:**
Parallel analysis generates a large number of random datasets with the same dimensions as the real data and computes eigenvalues for each. Only factors whose eigenvalues exceed the 95th percentile of the random eigenvalue distribution are retained. The Kaiser criterion (eigenvalue > 1) is arbitrary — it simply means the factor explains more variance than a single item, regardless of what would be expected by chance. Parallel analysis is preferred because it provides a data-adaptive reference distribution and consistently produces fewer, more stable factors, reducing the risk of over-extraction that the Kaiser criterion tends to produce.

**Q2. Model Answer:**
Varimax rotation constrains factors to be orthogonal (uncorrelated), which simplifies interpretation but imposes the assumption that the underlying constructs are independent. Oblimin (or promax) allows factors to correlate, which better reflects social science reality where psychological and social constructs rarely share no variance. A researcher should prefer oblimin when theory predicts or prior literature documents inter-factor correlations. The interpretive consequence is that oblimin produces a pattern matrix (unique factor contributions) and a structure matrix (total correlations including shared variance), and the factor correlation matrix itself becomes a substantively interesting result.

**Q3. Model Answer:**
Cronbach's alpha assumes that all items are equally reliable indicators of the latent factor (the "tau-equivalent" assumption), meaning they should have identical factor loadings. McDonald's omega relaxes this assumption: it computes reliability as the proportion of composite variance attributable to the common factor, accounting for the fact that different items may load more or less strongly. When loadings are unequal — which is almost always the case in practice — alpha underestimates reliability for strong-loading items and overestimates it for weak-loading items, making omega a more accurate and defensible estimate.

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
Kaiser's (1974) heuristics rate KMO values as: ≥ 0.90 "marvelous," ≥ 0.80 "meritorious," ≥ 0.70 "middling," ≥ 0.60 "mediocre," < 0.50 "unacceptable." A KMO of 0.61 is mediocre, meaning the partial correlations among items are not small relative to the simple correlations — some variables may not belong in the factor solution. The researcher should inspect the anti-image correlation matrix for problematic items before proceeding.

*Why the others are wrong:* (a) Bartlett significance and KMO should both be considered; a significant Bartlett test only means the matrix is not an identity matrix, not that it factors cleanly. (c) Bartlett's test does not override KMO. (d) KMO is a ratio of correlation patterns, not a variance explained statistic.

**Q5. Correct Answer: b)**
Hu & Bentler's (1999) conventional cutoffs are CFI > 0.95 (acceptable: > 0.90), RMSEA < 0.06 (acceptable: < 0.08), SRMR < 0.08. CFI = 0.91 barely clears the lenient threshold; RMSEA = 0.08 is at the edge of the acceptable range; crucially, the 90% CI upper bound of 0.11 exceeds 0.10, indicating meaningful model misfit. This is marginal fit, not good fit. The researcher should inspect modification indices for model revision.

*Why the others are wrong:* (a) Incorrectly states all indices "meet cutoffs" — the RMSEA upper CI does not. (c) RMSEA < 0.06 is the *good* fit criterion; < 0.08 is acceptable. (d) Fit indices are interpretable regardless of indicator count.

---

## Part C: Code Interpretation

**Q6.** A modification index of this size (and EPC = 0.34) suggests that items `trust_govt` and `trust_media` share variance not explained by the single latent trust factor — likely because both are about institutional trust in politically mediated institutions, creating a method or content-based source of correlated error. It would be theoretically justified to free this residual if there is a substantive reason why these two items share a secondary source of variance (e.g., both are affected by political media framing). The risk of post-hoc modification is capitalization on chance: modification indices are chi-square statistics and will flag spurious misfit in finite samples. Each freed parameter should be specified in advance or clearly labeled as exploratory; reporting the model only after modification without disclosure constitutes specification searching.

**Q7.** The configural model (same factor structure across groups) fits adequately; metric invariance (equal loadings) also fits well (Δχ²(4) = 5.21, *p* = .266), meaning factor loadings do not differ significantly by gender. However, scalar invariance (equal intercepts) fails (Δχ²(8) = 22.47, *p* = .004). This is *partial scalar invariance*: at least one item has a different intercept (mean response tendency) across gender groups after controlling for the latent factor. Substantively, this means that raw mean comparisons of the latent variable across gender groups are not fully valid — the items "read differently" for men and women. The researcher should identify which intercepts are non-invariant using modification indices and report partial invariance, or refrain from latent mean comparisons.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Dimensionality check*: Are the five items all indicators of a single dimension, or do they split into sub-facets (e.g., online vs. offline engagement)? EFA or parallel analysis should precede composite scoring.
- *Reliability*: Compute omega (not just alpha); if omega is below ~0.70, the composite is unreliable and regression coefficients will be attenuated.
- *Validity*: Does the composite correlate in the expected direction with known correlates (convergent validity)? Does it discriminate from conceptually distinct constructs (discriminant validity)?
- *Consequences of skipping*: If the items are actually multidimensional and averaged together, the regression coefficient for the composite is uninterpretable — it is a blend of effects from different constructs. If reliability is low, the regression estimate will be systematically biased toward zero (attenuation), and the researcher may fail to detect a real relationship. Skewing Likert responses from online convenience samples may also reduce variance and restrict correlation ranges.

---
---

# Quiz 4: Structural Equation Modeling and Causal Inference

## Part A: Short Answer

**Q1. Model Answer:**
The *t*-rule states that a necessary (but not sufficient) condition for identification is that the number of free parameters (*t*) must not exceed the number of unique elements in the covariance matrix, which is *p*(*p*+1)/2 for *p* observed variables. With 5 observed variables: 5(6)/2 = 15 unique elements. If 8 free parameters are estimated, the model has 7 degrees of freedom (15 − 8) and satisfies the necessary condition. However, the *t*-rule is necessary but not sufficient: the model may still be empirically underidentified due to its specific structure (e.g., two-indicator factors are only just-identified and sensitive to small modifications). The researcher also needs to verify local identification.

**Q2. Model Answer:**
An *estimand* is the precise causal quantity the researcher wants to know — e.g., "the average treatment effect of social media use on political trust among adult U.S. citizens." An *estimator* is the statistical procedure used to approximate that quantity — e.g., an OLS regression coefficient or a propensity-score-weighted estimate. The problem with choosing the estimator first is that researchers may implicitly estimate a quantity that does not answer their substantive question: e.g., a regression controls for variables that are on the causal pathway (mediators), changing what effect is actually being estimated without the researcher realizing it. Declaring the estimand first forces precision about the target population, the intervention, and which confounders must (and must not) be controlled.

**Q3. Model Answer:**
A collider is a variable that is a common *effect* of two other variables in a causal path: X → C ← Y. Conditioning on a collider (including it as a covariate, or selecting a sample defined by it) opens a spurious association between X and Y even if they are causally unrelated. A CSS example: studying the association between social media use and depression among college students who sought counseling (a sample selected on mental health help-seeking). Help-seeking is likely a collider between social media use and depression; conditioning on it by restricting the sample induces a spurious negative correlation between the two predictors in the sample.

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
In a mediation model X → M → Y with a direct path X → Y, the indirect effect is the product of the a path (X → M) and the b path (M → Y). The total effect is the sum of the direct (c) and indirect (a×b) effects: Total = c + (a × b).

*Why the others are wrong:* (a) Effects are added, not multiplied. (c) The direct effect is substantively meaningful — it is the effect of X on Y not transmitted through M. (d) Subtraction would not preserve the decomposition identity.

**Q5. Correct Answer: b)**
The Sobel test assumes that the sampling distribution of the indirect effect (*a* × *b*) is normal, which is rarely accurate — the product of two regression coefficients has a skewed distribution, especially in small samples. Bootstrap CIs are preferred because they are nonparametric and capture the actual shape of the indirect effect's sampling distribution. The bootstrap 95% CI [0.04, 0.31] excludes zero, providing evidence for a positive indirect effect. Methodologists (Preacher & Hayes, 2008) strongly recommend bootstrapping over the Sobel test.

*Why the others are wrong:* (a) Incorrectly privileges the Sobel test. (c) The discrepancy is expected due to the normality assumption difference — it is not a data error. (d) Bootstrap CIs are valid for any sample size, though precision increases with N.

---

## Part C: Code Interpretation

**Q6.** The indirect effect is 0.18 [0.07, 0.31] — positive and significant. The direct effect (c path) is 0.03 [−0.08, 0.14] — not significantly different from zero. This pattern represents *full mediation*: the effect of media use on trust operates entirely through political efficacy (the mediator), with no meaningful direct effect remaining once the mediator is controlled. Substantively, this suggests that media use enhances trust not directly but by increasing people's sense that they can influence politics — the efficacy mechanism is the active ingredient. This is a stronger claim than partial mediation and should be treated cautiously: it does not rule out other unmeasured mediators.

**Q7.** The colleague's concern is that freeing the residual covariance between Y (the outcome) and M (the mediator) in a model that already includes a structural path from M to Y may be conceptually incoherent — it implies the two variables share unmeasured variance *beyond* what the structural path explains, which could signal model misspecification (e.g., a missing third variable, a bidirectional relationship, or a misspecified functional form). It would be defensible to free the residual covariance if there is a clear substantive reason for shared measurement error (e.g., both Y and M were measured on the same occasion using the same self-report scale, creating method variance) — and if this is specified before examining modification indices.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Estimand declaration*: The researcher must specify whether they want the total effect of social media use on polarization, the direct effect not through partisan content, or the average effect for a specific subpopulation.
- *Identification challenges*: (1) Self-selection — more polarized users may seek partisan content, making the X → M path reverse-causal. (2) The platform algorithm is a collider/confounder between content exposure and polarization. (3) Unmeasured confounders (personality traits, offline social networks).
- *Collider bias risks*: Controlling for account age, follower count, or verified status could introduce collider bias if these are downstream of both the outcome and the treatment.
- *Necessary assumptions for causal mediation*: (1) No unmeasured X-Y confounding; (2) no unmeasured M-Y confounding; (3) no unmeasured X-M confounding; (4) no M-Y confounder caused by X (the "cross-world" assumption). These are strong and unlikely to hold without randomization.
- *What panel data helps with*: lagged predictors can help address reverse causation; but the algorithm confounder problem remains.

---
---

# Quiz 5: Latent Class Analysis and Mixture Models

## Part A: Short Answer

**Q1. Model Answer:**
The EM algorithm alternates between two steps. In the *E-step* (Expectation), the algorithm computes the posterior probability that each individual belongs to each class, given the current parameter estimates and the observed data. In the *M-step* (Maximization), the algorithm updates all model parameters (class sizes and item-response probabilities) to maximize the expected log-likelihood, treating the posterior probabilities as fractional class memberships. The cycle repeats until convergence. Multiple random starts are required because the likelihood surface is non-convex and has multiple local maxima; a single starting value may converge to a suboptimal solution that does not represent the global best fit.

**Q2. Model Answer:**
With posterior class probabilities, each individual is assigned a probability of belonging to each class (e.g., 60% Class 1, 25% Class 2, 15% Class 3), and these probabilities can be used as weights in subsequent analyses. Modal assignment assigns each person to the class with the highest posterior probability, creating a discrete categorical variable. Modal assignment introduces classification error whenever posterior probabilities are not close to 0 or 1 — a person with probabilities of 0.52/0.48 is classified with high uncertainty but treated as a certain class member. Entropy quantifies this: entropy near 1.0 indicates well-separated classes (modal assignment is reliable); entropy near 0 indicates substantial overlap and high classification error.

**Q3. Model Answer:**
LCA applies to models where the indicator variables are categorical (binary or ordinal), estimating the probability of each response category for each item within each class. LPA applies when indicators are continuous, estimating a mean and variance for each indicator within each class — it is the categorical-latent counterpart of cluster analysis on continuous variables. An example where LPA is more appropriate: classifying daily digital activity patterns from smartphone screen-time logs (hours on social media, news apps, productivity apps, etc.). These are continuous variables, making LPA the natural choice.

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
BIC is the preferred criterion for class enumeration in LCA because it penalizes model complexity more aggressively than AIC, reducing the tendency to over-extract classes. The BIC minimum at k=4 indicates that this solution provides the best balance of fit and parsimony. AIC continues to decrease through k=6 because it under-penalizes additional parameters in large samples.

*Why the others are wrong:* (a) More classes are not always substantively meaningful; AIC alone should not guide class selection. (c) The second-lowest BIC does not warrant selection when the minimum is clear. (d) BIC differences of less than 10 points are modest, but a difference of 7 points (4,756 − 4,749) is not negligible and the global minimum should be taken seriously.

**Q5. Correct Answer: b)**
`poLCA` requires all indicator variables to have response categories indexed starting from 1. Binary variables coded 0/1 will cause an error because 0 is not a valid category label. The fix is to add 1 to each binary variable before passing it to the model: `item1 = item1 + 1`.

*Why the others are wrong:* (a) The `~ 1` specification (no covariates) is valid syntax for a pure LCA. (c) The `cbind()` syntax is correct. (d) `poLCA` handles binary indicators without issue once they are 1-indexed.

---

## Part C: Code Interpretation

**Q6.** The entropy of 0.79 indicates reasonably well-separated classes — values above ~0.80 are generally considered good, so 0.79 is acceptable but warrants attention. In practical terms, modal class assignment will be reliable for most individuals, though there will be meaningful classification uncertainty at the class boundaries. The class proportions (0.48, 0.31, 0.21) indicate that the largest class contains nearly half the sample, and all three classes have adequate size for interpretation. The researcher should also inspect the conditional item-response probabilities to give substantive labels to each class and assess whether the three-class solution is theoretically meaningful.

**Q7.** Modal assignment (Approach A) treats each person's class membership as known with certainty, ignoring the classification uncertainty reflected in posterior probabilities. This downward bias in the variance of class membership leads to attenuated regression coefficients in the outcome model — the "errors-in-variables" problem applied to latent class predictors. The 3-step method (and the BCH correction) propagates classification uncertainty into the outcome model by using the posterior probabilities and their associated measurement error, producing asymptotically unbiased estimates of the association between class membership and the outcome. Simulations show that the bias from modal assignment can be substantial when entropy is below ~0.80.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *When to use confirmatory LCA*: If theory predicts specific profile patterns — specific item-response probabilities for each class — a CCA approach (constraining some parameters a priori) is appropriate and has greater power to disconfirm the theory. It treats LCA as a confirmatory test.
- *Risks of exploratory LCA with prior theory*: The researcher may rationalize any solution as confirming the theory post-hoc; class labels are assigned after the fact and are susceptible to interpretation bias.
- *Risks of CCA when theory is wrong*: If the data do not actually contain the predicted profiles, constrained models will produce poor fit and misleading results; over-constraining can mask important heterogeneity.
- *Hybrid approach*: (1) Run exploratory LCA, identify the number of classes, and describe their profile shapes without labeling them by theory. (2) Evaluate whether the obtained profiles align with theoretical predictions as a separate confirmatory step, reporting both the fit of the constrained and unconstrained models. (3) Use fit indices (BIC) and interpretability to adjudicate.
- *Additional considerations*: With only 8 binary items and three expected classes, statistical power for distinguishing classes depends heavily on how distinct the theoretical profiles are. A power analysis via simulation is advisable before data collection.

---
---

# Quiz 6: Text as Data — From TF-IDF to Word Embeddings

## Part A: Short Answer

**Q1. Model Answer:**
TF-IDF = TF × IDF, where TF (term frequency) = (count of term *t* in document *d*) / (total terms in *d*), and IDF (inverse document frequency) = log(N / df_t), where N is the number of documents and df_t is the number of documents containing *t*. A word appearing in every document has df_t = N, so IDF = log(1) = 0, and TF-IDF = 0 regardless of how often it appears in any single document. This means corpus-ubiquitous words — including many common words that survive stopword lists (e.g., "also," "said," "new") — will receive zero weight, effectively being filtered out by the mathematics of the formula.

**Q2. Model Answer:**
A *prevalence covariate* in STM affects how often topics appear across documents — e.g., conservative documents may discuss immigration topics more frequently. A *content covariate* affects which specific words are used within a topic — e.g., conservatives and liberals may both discuss immigration (similar prevalence) but use systematically different vocabulary (different content). A design using both simultaneously: a corpus of op-eds from left-wing and right-wing newspapers across 10 years. `prevalence = ~ ideology + s(year)` estimates whether topic shares shift over time and differ by ideology; `content = ~ ideology` estimates whether the vocabulary used within each topic differs by the outlet's ideology — capturing framing differences, not just agenda-setting differences.

**Q3. Model Answer:**
Pointwise Mutual Information between words *w* and *c* is PMI = log[P(w,c) / (P(w) × P(c))], where P(w,c) is the probability of observing them in the same context window. High PMI means the two words co-occur much more often than would be expected if they were independent, indicating semantic relatedness or association. PMI struggles with rare words because when either P(w) or P(c) is very small, even a single co-occurrence produces an extremely high PMI value — the estimate is statistically unreliable. Practical implementations use "positive PMI" (PPMI), which floors negative values at zero, and weight rare pairs down.

---

## Part B: Multiple Choice

**Q4. Correct Answer: c)**
A decreasing perplexity curve that flattens around k=30–40 (with k=40 and k=30 differing by only 3 points) indicates diminishing returns from additional topics. The perplexity "elbow" suggests k=30–40 as the range of interest. Perplexity alone is insufficient — researchers should also evaluate topic coherence (e.g., NPMI) and human interpretability before selecting a final model.

*Why the others are wrong:* (a) Lower topic counts do not always produce more generalizable models — they may underfit. (b) Perplexity can overfit with very large k on finite corpora. (d) Perplexity is a valid evaluation metric for LDA; BIC is used for mixture models like LCA.

**Q5. Correct Answer: b)**
BERT-based classifiers can capture context, negation, sarcasm, and domain-specific political language far better than AFINN or similar dictionaries, which assign fixed valence scores to out-of-context words. However, BERT requires labeled training data, is a "black box" compared to dictionaries, and may not transfer to political contexts or time periods different from its training data. Dictionary methods are transparent and reproducible but systematically miss irony, slang, and evolving political vocabulary.

*Why the others are wrong:* (a) Dictionary transparency is a real advantage, but calling them "always preferred" ignores documented accuracy limitations. (c) The methods are not equivalent in accuracy for domain-specific text. (d) BERT models use subword tokenization and handle short texts effectively; the 512-token limit is a maximum, not a minimum.

---

## Part C: Code Interpretation

**Q6.** The `ideology_score` effect plot shows that topic 3 increases in prevalence as ideology becomes more conservative, while topic 7 decreases. This means conservative documents in the corpus disproportionately discuss the content of topic 3 (whatever its substantive theme — e.g., border security) and relatively less of topic 7 (e.g., humanitarian concerns). The `content = ~ party_id` argument goes beyond this: it allows the specific words used *within* each of the 15 topics to differ by party. So even when both parties discuss the same topic, STM estimates whether they use systematically different vocabulary — capturing rhetorical framing differences, not just which topics each group talks about.

**Q7.** Both colleagues have a point, which illustrates a fundamental tension in word embedding research. The model *is* accurately reflecting the corpus — these were the word associations present in historical newspaper language, and that is a valid empirical finding about linguistic history. However, the colleague calling it "bias" is also correct in a methodological sense: if this model were deployed in an NLP application today (e.g., to classify job candidates or generate text), the historical gender-role associations would produce discriminatory outputs. For CSS research, the key limitation is that word2vec encodes the dominant discourse of the training corpus; associations among marginalized groups, minority dialects, or historically suppressed voices are systematically underrepresented or distorted, making the embeddings unreliable for studying those groups.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Dictionary approach risks*: A static dictionary may not capture how climate framing vocabulary evolved over 30 years (e.g., the rise of "climate crisis" vs. "global warming" vs. "climate change"). Frame categories are imposed externally; the dictionary may miss novel frames that emerge in later periods.
- *LDA risks*: Topic instability across time — topic labels may mean different things in 1993 vs. 2023. Standard LDA does not model temporal dynamics; running separate models per year makes topics not comparable. Dynamic Topic Models (DTM) would be an improvement.
- *STM advantages*: Explicitly models how topic prevalence changes with year and outlet ideology, and how content (vocabulary) shifts. Most directly addresses the research question. Requires careful preprocessing and selection of k.
- *Recommended approach*: Begin with STM (year + ideology as prevalence covariates, ideology as content covariate) to estimate temporal and ideological patterns simultaneously. Use the top topic terms and `findThoughts()` to qualitatively validate topic labels with a representative sample of article texts. Report dictionary-based measures as a robustness check or for direct comparability with prior literature. Be explicit that STM topics may shift meaning over time and require qualitative anchoring at multiple time points.

---
---

# Quiz 7: Network Analysis

## Part A: Short Answer

**Q1. Model Answer:**
Network density is the proportion of all possible edges that are actually present: density = observed edges / (n(n−1)/2) for undirected networks. The clustering coefficient (transitivity) measures the proportion of open triangles (A–B, B–C) that are closed (A–C also present). A network can be sparse (low density) but highly clustered — think of a small-world network like a professional field where most people are in small tight-knit groups but groups are sparsely connected to each other. Conversely, a moderately dense network can have low clustering if edges are distributed randomly. This matters for social structure: two communities with identical density may have very different group cohesion, information closure, and norm enforcement capacity.

**Q2. Model Answer:**
Betweenness centrality counts how many shortest paths between all node pairs pass through a given node — it identifies bridges and brokers. Eigenvector centrality assigns scores based on the quality of a node's connections: being connected to high-centrality nodes inflates your own centrality. For studying information diffusion in a political Twitter network, betweenness centrality better identifies accounts that connect otherwise disconnected communities (cross-partisan bridges or gatekeepers), while eigenvector centrality identifies accounts embedded in the core of the most influential cluster. Betweenness is the more relevant measure if the question is about information flow across community boundaries; eigenvector is more relevant for identifying influential accounts within the main information hub.

**Q3. Model Answer:**
The Louvain algorithm is a greedy optimization method that maximizes *modularity* — a measure of how densely connected nodes are within identified communities compared to what would be expected in a random network with the same degree sequence. It does not use any node attribute: communities emerge purely from the structure of edges. Partitioning by a node attribute (like party affiliation) imposes external categories that may or may not align with actual structural communities. CSS researchers should prefer Louvain when they want to *discover* community structure rather than impose it, and then compare the detected communities to known attributes as a validation step.

---

## Part B: Multiple Choice

**Q4. Correct Answer: a)**
`nodecov("citations")` tests whether citation count predicts tie formation (main effect of the covariate on edge probability). `gwesp` (Geometrically Weighted Edgewise Shared Partners) captures transitive closure — the tendency for nodes with shared partners to connect, controlling for degree distribution. `edges` controls for overall network density (analogous to an intercept). Together, the model tests whether scientific collaboration is driven by status (citations) and by the structural tendency toward triangulation (having shared collaborators increases the chance of new collaboration).

*Why the others are wrong:* (b) `gwesp` captures transitivity, not geographic proximity. (c) Degree heterogeneity is captured by `gwdegree`, not `gwesp`. (d) ERGMs can be estimated for cross-sectional networks; `gwesp` does not require longitudinal data.

**Q5. Correct Answer: a)**
Network data violate the independence assumption of standard statistical tests because ties are not independent observations — the presence of an A–B tie affects the probability of A–C and B–C ties. The appropriate inferential approach is a permutation test (CUG = conditional uniform graph; QAP = quadratic assignment procedure) that generates a reference distribution by randomly permuting network structure while holding fixed the property being conditioned on.

*Why the others are wrong:* (b) Even with full population data, inferential tests address whether the observed pattern is consistent with a structural null model (e.g., random graph), which remains a meaningful question. (c) ERGMs are routinely estimated on complete networks. (d) Descriptive-only approaches are increasingly considered insufficient; structural inference is valid and informative.

---

## Part C: Code Interpretation

**Q6.** User_447's pattern — high betweenness, low eigenvector centrality, low in-degree — is the signature of a *structural broker* or *bridge node*. The account does not have many followers (low in-degree) and is not embedded in the high-centrality core (low eigenvector), but it lies on many shortest paths between otherwise disconnected nodes. In information diffusion terms, this account is a "weak tie" bridge in the Granovetterian sense: it connects communities that would otherwise be informationally isolated. For political Twitter, this could be a journalist, a cross-partisan aggregator, or a bot that bridges ideological silos. Studying this account may reveal which communities are connected through the account and whether the bridging is facilitating or distorting cross-community information flow.

**Q7.** Poor MCMC mixing for the `gwesp` term, confirmed by the Geweke diagnostic z-score of 3.41 (significant at conventional thresholds), indicates that the Markov chain has not converged — the sampler is not exploring the parameter space adequately, and the posterior estimates cannot be trusted. The researcher should: (1) increase the number of MCMC iterations and burn-in; (2) check whether the network is too sparse or too dense for the `gwesp` decay parameter (try adjusting the 0.5 fixed decay); (3) consider whether the model is misspecified (e.g., a missing structural term causing the sampler to be trapped); (4) re-run with multiple starting values to assess convergence. Model results should not be reported until adequate mixing is achieved.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Endogeneity*: The core problem is that tie formation and the outcome of interest (extremism) are jointly determined — more extreme accounts may avoid cross-partisan retweeting, so the "treatment" (cross-partisan exposure) is not randomly assigned and is likely caused by the same unobserved factors as the outcome.
- *Strategies that help*: (1) Longitudinal network data — use lagged cross-partisan retweeting to predict future extremism changes. (2) Instrumental variables — find a plausible instrument for cross-partisan exposure (e.g., exogenous network shocks). (3) ERGMs — can statistically control for structural confounds (e.g., degree, reciprocity) when modeling tie formation.
- *What remains unresolvable*: Without randomization of network exposure, the assumption of no unmeasured common cause of tie formation and extremism cannot be verified. Selection into the network itself (who uses Twitter, who becomes politically active) is a structural confound that cannot be addressed with observational data alone.
- *Descriptive vs. statistical*: A descriptive network analysis (e.g., mapping community structure, measuring cross-partisan bridging) avoids causal claims and is perfectly valid as a contribution. The problem is when descriptive network metrics are used as predictors in regression models without acknowledging the endogeneity.

---
---

# Quiz 8: Spatial Analysis and Geographic Data

## Part A: Short Answer

**Q1. Model Answer:**
Tobler's First Law states that "everything is related to everything else, but near things are more related than distant things." For statistical modeling, this means spatial units (counties, tracts, neighborhoods) share unobserved characteristics with their geographic neighbors — violating the independence assumption that OLS regression requires. When the unit of analysis is a geographic area, this violation is not merely theoretical: spatial autocorrelation in the residuals of an OLS model leads to underestimated standard errors (inflated Type I error rates) and potentially biased coefficient estimates if the spatial dependence is in the outcome variable itself. Ignoring spatial structure when modeling geographic data produces falsely precise results.

**Q2. Model Answer:**
MAUP refers to the fact that statistical results depend on the arbitrary choice of how spatial units are delineated and aggregated, and there is no single "correct" level. For example, a study of income segregation and school quality may find a positive association at the census tract level (affluent tracts have better schools) but no significant association at the ZIP code level (where boundaries blur tract-level variation) or a negative association at the school district level (districts deliberately include diverse communities). This is a CSS-specific example because researchers who choose a convenient administrative unit without testing robustness across scales may report findings that are artifacts of the geographic unit rather than the underlying social process.

**Q3. Model Answer:**
The Spatial Autoregressive (SAR/lag) model assumes that the outcome in each area is directly influenced by the outcomes in neighboring areas — spillover effects, diffusion, or contagion. The model includes a spatial lag of the outcome variable (Wy) as a predictor. The Spatial Error Model (SEM) assumes that unobserved confounders are spatially correlated — the spatial process is in the error term, not the outcome itself. Lagrange Multiplier tests on OLS residuals help decide: if LM-lag is significant and LM-error is not (or if the robust LM-lag is significant), the SAR is preferred; if LM-error is significant and LM-lag is not, SEM is preferred. If both robust tests are significant, a Spatial Durbin Model may be needed.

---

## Part B: Multiple Choice

**Q4. Correct Answer: b)**
Moran's I ranges from approximately −1 (perfect negative autocorrelation/checkerboard pattern) to +1 (perfect positive autocorrelation/clustering), with 0 indicating a random spatial pattern. A value of 0.63 with *p* < .001 indicates strong positive spatial autocorrelation: high-turnout counties cluster together geographically and low-turnout counties cluster together.

*Why the others are wrong:* (a) Moran's I is not an R-squared analogue; it measures spatial correlation, not variance explained. (c) There is no fixed threshold (e.g., 0.80) for when spatial regression is "required"; the decision should be based on significance and theoretical justification. (d) The range is approximately −1 to +1, not 0 to 1.

**Q5. Correct Answer: b)**
LISA codes indicate the relationship between a focal unit's value and its neighbors' values. "LH" means the focal tract has a *low* value (low poverty) surrounded by neighbors with *high* values (high poverty). These are spatial outliers — unusual areas that diverge from their surroundings. Sociologically, LH tracts in a high-poverty context may represent recently gentrified areas, commercial zones, or historical enclaves of relative affluence within a poor region.

*Why the others are wrong:* (a) LL = low surrounded by low (affluent cluster). (c) HL = high surrounded by low (isolated deprivation). (d) Non-significant local Moran's statistics are typically excluded from LISA maps or coded separately.

---

## Part C: Code Interpretation

**Q6.** The Moran's I of 0.54 (p < .001) and the scatterplot showing most points in HH and LL quadrants confirm strong positive spatial autocorrelation in voter turnout: high-turnout counties cluster geographically near other high-turnout counties, and low-turnout counties cluster near other low-turnout counties. This finding has direct implications for regression strategy: running OLS on these data without accounting for spatial structure will violate the independence assumption, produce underestimated standard errors, and likely yield biased coefficient estimates if the spatial dependence reflects genuine substantive spillovers (neighbors mobilizing each other) or shared unmeasured confounders (regional political culture). The researcher should run LM diagnostics on OLS residuals to choose between spatial lag and spatial error specifications.

**Q7.** The diagnostic output clearly favors the Spatial Lag (SAR) model. The robust LM test for the lag term (RLMlag) is highly significant (p < .001, statistic = 15.41) while the robust LM test for the error term (RLMerr) is not significant (p = .349, statistic = 0.88). The robust tests are preferred when both unadjusted tests are significant (as here: LMerr significant at p=.040, LMlag highly significant), because the robust versions control for the presence of the other type of dependence. The significant robust lag result indicates that a spatially lagged outcome variable (neighbor turnout rates) is the appropriate specification, suggesting substantive spillover effects — neighboring counties' turnout influences each other, not just shared unobserved regional factors.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Justification for OLS as baseline*: OLS is a valid starting point to establish the unadjusted association; it is also computationally simple and transparent. But it cannot be the final model without spatial diagnostics.
- *Diagnostic tests to run*: (1) Moran's I on OLS residuals — if not significant (p > .05, I near 0), spatial regression may not be necessary and OLS can be reported with appropriate caveats. (2) LM and robust LM tests to distinguish lag from error specification if Moran's I is significant.
- *SAR vs. SEM interpretation*: SAR implies that mental health in one tract is causally affected by green space in neighboring tracts (spillover); SEM implies that unmeasured regional factors (e.g., air quality, socioeconomic history) create spatial error clustering. The theoretical mechanism guides the choice.
- *MAUP robustness*: Report analyses at multiple levels (tract, ZIP, neighborhood planning district) to demonstrate the association is not an artifact of the chosen aggregation unit.
- *Robustness checks*: (1) Spatial lag model; (2) Spatial error model; (3) Geographically Weighted Regression (GWR) if effects may vary across the city; (4) Multiple spatial weights matrix specifications (queen vs. rook contiguity, k-nearest neighbors).
- *Limitations to acknowledge*: Ecological fallacy (tract-level associations may not hold at the individual level); endogenous green space placement (wealthier neighborhoods may have more parks and better mental health for other reasons).

---
---

# Quiz 9: Integration — Mixed Methods, Reproducibility, and Research Design

## Part A: Short Answer

**Q1. Model Answer:**
Triangulation refers to checking whether findings from different methods converge on the same conclusion — if the survey and the text analysis both suggest increasing polarization, the conclusion is considered robust. Integration goes further: it requires that the different methods and data sources inform each other at the level of interpretation and theory-building, not just at the level of confirmatory comparison. True integration might mean that unexpected divergence between methods is theoretically productive (it reveals something about the different populations each method captures), or that one method generates hypotheses that are tested by another. Triangulation treats convergence as the goal; integration treats complementarity and dialogue between methods as the goal.

**Q2. Model Answer:**
The garden of forking paths refers to the large number of researcher decisions made before and during analysis — each of which is individually defensible but collectively inflates the probability that a significant result is spurious. These decisions are not typically pre-specified and may be made differently depending on early looks at the data. In a text analysis study, undisclosed researcher degrees of freedom might include: (1) choosing the number of LDA topics after seeing the outputs of multiple *k* values and selecting the one that produces the most "interesting" topic labels; (2) deciding to include or exclude certain stopwords after observing which words appear prominently in the model; (3) setting the sentiment dictionary threshold for positive/negative classification after examining the distribution of scores.

**Q3. Model Answer:**
An estimand is the precise causal or descriptive quantity the researcher wants to know — e.g., "the average treatment effect of broadband access on civic participation among rural adults." An estimator is the statistical procedure used to approximate that quantity — e.g., difference-in-differences, propensity score matching, or OLS with controls. Declaring the estimand is a reproducibility practice because it forces the researcher to specify the target quantity in advance, independent of what statistical tools are available, which prevents post-hoc rationalization of the estimate. Without a declared estimand, different researchers may use different estimators and believe they are answering the same question when they are actually estimating different quantities.

---

## Part B: Multiple Choice

**Q4. Correct Answer: d)**
`renv` solves package version conflicts (a). `here` solves absolute file path problems (b). `set.seed()` solves stochastic reproducibility within a session (c). None of these tools address the problem of *upstream data changes*: if an API returns different data because the platform changed its algorithm, the dataset was revised, or access policies changed, the original analysis cannot be reproduced regardless of perfect package management and seed control.

*Why the others are wrong:* (a), (b), and (c) are all problems that the combination of `renv`, `here`, and `set.seed()` does solve, so they are incorrect answers to what the combination *fails* to solve.

**Q5. Correct Answer: b)**
The research question has two components: (1) identifying distinct mobilization profiles — a person-centered classification task best addressed by LCA on the survey's individual-level items; (2) predicting profile membership from community-level factors — which requires linking individual profiles to geographic/contextual data, best accomplished by merging LCA class assignments (or posterior probabilities) with spatially aggregated community variables. STM and network analysis do not directly address the profile classification task.

*Why the others are wrong:* (a) STM produces topic proportions per document, not person-level typologies. (c) Network analysis is valuable for relational questions but does not produce the membership profiles called for. (d) Forum posts would not represent the survey respondents; the STM corpus and the survey sample are different populations.

---

## Part C: Code Interpretation

**Q6.** The most likely explanation is that the STM model involves stochastic initialization, and even with `set.seed()` set globally, the seed must be set *immediately before* the stochastic function call to guarantee identical results — or the STM function must have its own seed argument set explicitly. If any other stochastic operation runs between `set.seed(20240315)` and `source("03_stm_model.R")`, the random number sequence will be offset from the original run. Additionally, if the STM model was originally run on a different version of R or the `stm` package, minor algorithmic differences may produce slightly different parameter estimates even with the same seed. The correct fix is to set the seed inside the STM estimation call using `stm(..., seed = 20240315)` and to record the exact R and package versions in the `renv.lock` file, which `renv` handles automatically.

**Q7.** The two deviations are: (1) *Rotation method changed from oblimin to varimax* — the pre-registration specified oblimin (oblique) rotation; the final paper used varimax (orthogonal) without explanation. This is consequential because the choice of rotation affects factor structure and whether factor intercorrelations are modeled. (2) *Number of factors reduced from 3 (parallel analysis) to 2* — parallel analysis suggested 3 factors; the final paper retained 2 without disclosing this departure. Each deviation would be acceptable *only* if the researcher discloses it transparently and provides a theoretical or empirical justification (e.g., "parallel analysis suggested 3 factors; however, the third factor had only one salient loading and was deemed a Heywood-case artifact; we retained 2 factors consistent with theory"). Required disclosures: the pre-registered plan, the deviation, the rationale, and ideally a supplementary analysis showing the pre-registered solution for comparison.

---

## Part D: Critical Thinking

**Q8. Key points a strong answer should include:**
- *Estimand declaration*: The student should specify whether they want the association between social cohesion and health (descriptive), the causal effect of cohesion on health (interventional), or the degree to which neighborhood-level cohesion predicts individual health variation (explanatory). Each implies different methods and covariates.
- *Survey (LCA or EFA/CFA)*: Apply LCA or CFA to the 2,500-respondent cohesion items to derive a reliable latent measure of cohesion types or a latent score. Primary validity threat: self-report bias and sample representativeness.
- *311 data (spatial analysis)*: Aggregate 311 requests by census tract to create an "informal civic infrastructure use" index; merge with tract shapefiles. Run spatial regression (SAR or SEM after Moran's I diagnostics) to examine whether cohesion-health associations vary by neighborhood context. Primary validity threat: 311 use reflects both need and capacity to engage government services — high-cohesion neighborhoods may both have more problems and be more effective at reporting them (MAUP also applies).
- *Nextdoor corpus (STM)*: Apply STM with census tract poverty rate and residential stability as prevalence covariates to identify how health-relevant topics (e.g., safety concerns, mutual aid, complaints) vary across neighborhood types. Validate topic themes against the survey cohesion measure via correlation. Primary validity threat: Nextdoor users skew toward homeowners; coverage is not uniform across neighborhoods.
- *Integration (not just triangulation)*: The three-method design should be integrated, not merely compared. Example: LCA class membership (survey) used as a content covariate in STM to estimate whether high-cohesion class members use different health-relevant language; spatial analysis links the STM-derived health discourse scores and the survey cohesion measures to ACS health outcome proxies.
- *Integration logic*: Divergence between survey-reported cohesion and 311/Nextdoor behavioral indicators should be treated as theoretically informative, not as a measurement failure — it may reveal the difference between felt solidarity and enacted solidarity.
