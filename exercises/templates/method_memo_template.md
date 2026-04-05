# Method Memo Template
## Computational Social Science with R

---

## What Is a Method Memo?

A method memo is a two-page (800–1,200 word) formal critique of the methods section of a published social science paper. It is not a summary of the paper's findings and it is not a general evaluation of whether the paper is "good." It is a focused, technically precise analysis of one question: **did the authors choose the right method for their research question, and did they execute it correctly?**

A method memo trains you to read social science research the way a methodologist reads it — not for what the paper claims to find, but for what the method is capable of establishing. Every method makes assumptions. Every method has blind spots. Every methods section contains decisions that could have been made differently and that would have produced a different result. The method memo makes those decisions visible and evaluates them.

A strong method memo does not simply criticize. It engages with the specific choices the authors made, explains the epistemological implications of those choices, and proposes a concrete alternative or extension that would address the most significant limitation. The goal is scholarly engagement, not fault-finding.

**Method memos are 800–1,200 words. No more. Concision is itself a methodological skill.**

---

## Method Memo: Template

**Due:** [Date]  
**Author:** [Your Name]  
**Target Paper:** [Complete citation — see format below]

---

### Section 1: Paper Citation (APA format, with DOI)

> Author(s) (Year). Title of paper. *Journal Name*, Volume(Issue), page–page. https://doi.org/XXXXX

---

### Section 2: Research Question

*In one sentence, state the paper's primary research question.*

[What social problem is the paper addressing? What is the specific empirical relationship being investigated? Be precise: "The paper investigates whether X causes Y in population Z under condition C." Not: "The paper studies X and Y."]

---

### Section 3: Methods Used

*List the primary statistical method(s) used and the data source.*

| Element | Description |
|---|---|
| Primary method | [e.g., Ordinary least squares regression with robust standard errors] |
| Secondary method | [e.g., Instrumental variable estimation for robustness] |
| Data source | [e.g., American Community Survey 2015–2019, 5-year estimates] |
| Unit of analysis | [e.g., Individual respondents / census tracts / country-years] |
| Outcome variable | [e.g., Household income, log-transformed] |
| Key predictor | [e.g., Neighborhood poverty rate, continuous] |
| Sample | [e.g., N = 12,847 adults aged 25–64 in metropolitan areas] |
| Software | [e.g., Stata 17; R 4.2.1 with lme4 package] |

---

### Section 4: Measurement Critique

*Evaluate how well the paper's key constructs are operationalized.*

**Construct of interest:** [Name the construct — e.g., "political trust"]

**How it is measured in this paper:** [Describe the operationalization — e.g., "A single item: 'How much do you trust the federal government to do the right thing?' on a 4-point scale"]

**Methodological concern:** [Is this a valid measure of the construct? Common problems: single-item measurement of a multi-dimensional construct; no validation evidence for the measure; face validity vs. construct validity; ceiling/floor effects; reference period mismatch]

**What stronger measurement would look like:** [Describe the gold-standard alternative — e.g., a validated multi-item scale; a behavioral measure; a latent variable model with fit statistics]

**Severity:** [ ] Minor  [ ] Moderate  [ ] Major — affects core conclusion

---

### Section 5: Identification Strategy Critique

*Evaluate whether the paper's causal claims are supported by the design.*

**The paper's causal claim:** [What is the paper claiming? Is it explicitly causal ("X causes Y"), implicitly causal ("X predicts Y, suggesting a causal relationship"), or descriptive ("X is associated with Y")?]

**The identification strategy:** [What is the paper doing to support causal inference? OLS with covariates? Propensity score matching? Instrumental variable? Difference-in-differences? Fixed effects? If nothing — say so explicitly.]

**The key threat to validity:** [What is the most plausible alternative explanation the design does not rule out? Be specific: name the confounder, the selection mechanism, or the reverse causation pathway.]

**What would be needed to strengthen identification:** [Describe the design improvement — e.g., a natural experiment, a longitudinal panel, an instrumental variable. Be realistic about what data would be required.]

**Severity:** [ ] Minor  [ ] Moderate  [ ] Major — affects core conclusion

---

### Section 6: Generalizability Critique

*Evaluate the scope of the paper's claims.*

**The paper claims to generalize to:** [What population, time period, or context does the paper's conclusion address?]

**The sample actually represents:** [Describe who is in the sample — age, geography, time period, sampling frame, response rate]

**The generalizability concern:** [Why might the finding not replicate in the broader target population? WEIRD problem (Western, Educated, Industrialized, Rich, Democratic)? Temporal specificity? Geographic specificity? Platform/medium specificity for digital data?]

**Whether this limitation is acknowledged:** [Does the paper acknowledge it? Does the acknowledgment change the substance of the conclusion?]

---

### Section 7: What a Second Method Would Add

*Propose a methodologically motivated extension.*

**The gap this paper leaves:** [What question does the current analysis leave unanswered? What does the method structurally *cannot* tell us — not because the authors forgot to add it, but because of the method's epistemological limits?]

**The complementary method:** [Name the method and explain why it would address the gap. Be specific: not "qualitative research" but "semi-structured interviews with 20 respondents in the highest-trust and lowest-trust counties, analyzed using open coding to identify mechanisms not visible in survey data."]

**What the combination would reveal:** [One sentence: what specific new knowledge would the combination of existing method + proposed method produce that neither could alone?]

---

### Section 8: Overall Verdict

*A three-sentence evaluative summary.*

[Sentence 1: What is the paper's principal methodological strength? Be specific.  
Sentence 2: What is the most consequential methodological limitation — and does it affect the paper's core conclusion?  
Sentence 3: Would you cite this paper's empirical finding with high, moderate, or low confidence? Why?]

---

## Grading Criteria

Method memos are graded on a 100-point scale:

| Criterion | Points | Description |
|---|---|---|
| **Technical accuracy** | 25 | All method descriptions are technically correct. No errors about what the method does or assumes. |
| **Specificity** | 20 | Critique is specific to this paper, this method, and this data — not generic criticisms that could apply to any paper |
| **Epistemological depth** | 20 | Engages with *what the method claims about reality*, not just whether the code runs correctly |
| **Constructive extension** | 20 | The proposed second method is specific, feasible, and genuinely adds value to the research design |
| **Writing quality** | 15 | Precise, concise, scholarly prose. No padding. Length is 800–1,200 words. |

**What distinguishes an A from a B:**  
A B-level memo correctly describes the method and identifies a limitation. An A-level memo explains *why* the limitation matters for this specific research question — what conclusion is threatened, and how much — and proposes a genuinely complementary extension rather than just "do more analysis." An A-level memo reads like a journal referee report: rigorous, fair, and actionable.

---

## Example of a Strong Method Memo Excerpt

The following is an example of the kind of writing that earns full marks on the Identification Strategy Critique section. Note the specificity: it names the confounder, traces its plausible pathway, and proposes a concrete design fix.

---

> **Target paper:** Kluver & Spoon (2015). Bringing Salience Back In: Including Parties' Issue Emphasis in a Model of Electoral Competition. *Party Politics*, 21(2), 259–271.
>
> **Section 5: Identification Strategy Critique**
>
> The paper's central claim is that parties emphasize salient issues because doing so increases vote share. The identification strategy is an OLS regression of vote share change on salience weighting, with lagged vote share and party family fixed effects as controls. The most plausible threat to this identification is reverse causation: parties that are already electorally strong can afford to emphasize salient issues without alienating their base, while weak parties avoid this risk. If electoral strength causes both salience emphasis *and* vote share growth, the OLS coefficient is upwardly biased — the paper's finding would be an artifact of confounding by prior electoral position. The authors include lagged vote share but do not discuss this causal pathway. A within-party panel design with staggered treatment adoption — examining cases where the same party shifts its emphasis strategy across electoral cycles — would substantially improve causal identification.

---

*This excerpt is 160 words. It names one specific concern, traces the causal logic, evaluates the existing control strategy, and proposes a concrete improvement. It does not list every possible problem with the paper.*
