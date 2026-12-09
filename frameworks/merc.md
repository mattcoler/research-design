---
title: MERC
section: Content
parent:
  title: Frameworks
  url: /frameworks/
---

# MERC: critical analysis of research papers

Critical appraisal is the systematic evaluation of research to judge trustworthiness, value, and relevance. The MERC framework helps you evaluate research papers in speech tech. For studies that use machine learning as evidence for a scientific claim, the REFORMS checklist (Kapoor et al., 2024) lists what such a study should report about its data, models and evaluation, and is a useful companion when you judge methodology and evidence. It asks four questions of each paper:

- **M**ethodology: are the research methods appropriate and rigorous for addressing the research question?
- **E**vidence: how strong is the evidence presented? Are claims supported by the data?
- **R**elevance: how does this work connect to your research question?
- **C**ontribution: what does this study add to the field?

We introduce MERC in Class 4 ({% include classdate.html n="4" fmt="medium" %}), and you use it in your [first draft]({{ '/assignments/first-draft/' | relative_url }}), part 1. The MERC analysis worksheet, with space for your notes on each paper, is in BrightSpace. The questions on the worksheet are below.

## Paper details

- Citation
- Database/Source and date
- Your RQ

## Methodology

Are the research methods appropriate and rigorous for addressing the research question?

**Research design & appropriateness**

- Is the overall research design appropriate for the RQ?
- Are there methodological limitations that affect interpretation?

**Data collection & sampling**

- Are data collection methods clearly described and appropriate?
- Is the sample size adequate? Is it representative?
- Are potential confounding variables controlled?

**Speech technology-specific**

- Are evaluation metrics appropriate for the task?
- Is the baseline comparison fair and current?
- Are language/dialect considerations addressed?
- Do methods reflect real-world usage patterns?

## Evidence

How strong is the evidence presented? Are claims supported by the data?

**Statistical rigor**

- Are statistical tests appropriate and properly reported?
- Are effect sizes reported, as well as p-values?
- Is statistical power adequate?

**Claims vs. data**

- Are claims adequately supported by evidence?
- Are alternative explanations considered?
- Do authors acknowledge limitations appropriately?

**Generalizability**

- Can results generalize beyond the specific sample?
- Do computational results transfer to human performance?
- Are cross-linguistic claims supported by data?

## Relevance

How does this work connect to your research question?

**Connection to your research**

- How does this paper relate to your RQ? (direct/tangential/methodological)
- What aspects are most relevant to your investigation?
- What aspects are less relevant?

**Transferable insights**

- What methodological insights can you apply to your own work?
- What theoretical frameworks might inform your research?

## Contribution

What does this study add to the field?

**Nature of contribution**

- Significant (major advancement), incremental (modest step forward), or limited? Explain.
- What is novel about the approach or findings?

**Impact & limitations**

- What is the potential impact on the field?
- What limitations constrain the contribution?
- What future research directions does this suggest?

## Synthesis & comparative analysis

After analyzing 2+ papers, compare methodological approaches and identify patterns:

- How do different methodological approaches yield different types of insights?
- Where do studies complement or contradict each other?
- What theoretical insights emerge from considering both studies together?

## Optional reading

These papers help you judge methodology and evidence in speech and machine learning papers. None is required. The first three are the most relevant to MERC.

- Ferrer, L., Scharenborg, O., & Bäckström, T. (2024). *Good practices for evaluation of machine learning systems* (working draft, v1.0). arXiv:2412.03700. <https://arxiv.org/abs/2412.03700>. Practical guidance on test data, metrics, baselines and confidence intervals, with examples from speech. Start with the sections on data splits and leakage (2.1, 2.2, 2.4 to 2.6), metrics (3.1, 3.5, 3.6) and confidence intervals (4.1, 4.2).
- Szymański, P., Żelasko, P., Morzy, M., Szymczak, A., Żyła-Hoppe, M., Banaszczak, J., Augustyniak, Ł., Mizgajski, J., & Carmiel, Y. (2020). *WER we are and WER we think we are*. arXiv:2010.03432. <https://arxiv.org/abs/2010.03432>. The authors argue that the WERs reported on popular benchmarks are too optimistic. Read it as a worked example, then appraise it with MERC: it's a preprint with a small test set that can't be reproduced.
- Lipton, Z. C., & Steinhardt, J. (2018). *Troubling trends in machine learning scholarship*. arXiv:1807.03341. <https://arxiv.org/abs/1807.03341>. Four patterns to watch for: speculation presented as explanation, gains credited to the wrong source, mathiness, and misused language. An opinion piece with examples mostly from vision and general deep learning.
- Kapoor, S., et al. (2024). REFORMS (full reference below). A 32-item checklist for studies that use a model's performance as evidence for a scientific claim. It fits some speech papers and not others.
- Keshav, S. (2007). How to read a paper. *ACM SIGCOMM Computer Communication Review, 37*(3). <https://doi.org/10.1145/1273445.1273458>. A short guide to reading in three passes, with five questions to ask after the first. General, not specific to speech.

## References

Kapoor, S., Cantrell, E. M., Peng, K., Pham, T. H., Bail, C. A., Gundersen, O. E., Hofman, J. M., Hullman, J., Lones, M. A., Malik, M. M., Nanayakkara, P., Poldrack, R. A., Raji, I. D., Roberts, M., Salganik, M. J., Serra-Garcia, M., Stewart, B. M., Vandewiele, G., & Narayanan, A. (2024). REFORMS: Consensus-based recommendations for machine-learning-based science. *Science Advances, 10*(18), eadk3452. <https://doi.org/10.1126/sciadv.adk3452>

*Prepared for Research Design (MSc Speech Technology), University of Groningen*
