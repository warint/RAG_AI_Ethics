# Responsible AI Platform Ethics RAG Corpus

This repository hosts the data used for a retrieval-augmented generation (RAG) analysis of corporate AI ethics and governance documents produced by major platform and information-technology firms. The corpus underlies the article *Responsible Artificial Intelligence in Practice: How Platform Firms Govern Artificial Intelligence and Internet Integrity* and is designed to support transparent, replicable research on convergence and divergence in corporate AI ethics.

The data consist of publicly available AI ethics and governance materials issued between 2018 and 2024 by platform and ICT firms central to the global AI ecosystem. For each document, the repository provides machine-readable text, segmentation into semantically coherent units, vector representations for retrieval, and structured outputs from the RAG pipeline. Together, these elements allow researchers to reconstruct the presence–absence matrix of ethical principles, compute similarity measures across firms, and audit the underlying passages that informed the empirical results.

## Conceptual and Methodological Overview

The repository reflects a conceptual framework that combines overlapping consensus and ethical pluralism. At the level of principle, global platform firms converge on a shared vocabulary of fairness, transparency, accountability, non-maleficence, privacy, inclusiveness, autonomy, and beneficence, echoing comparative mappings of AI ethics guidelines (Floridi & Cowls, 2019; Jobin et al., 2019; Fjeld et al., 2020; Bender et al., 2021). At the level of implementation, however, firms diverge in emphasis and procedural rigor, shaped by regional regulatory regimes and organizational incentives (Bietti, 2020; Buhmann et al., 2019; DeNardis & Hackl, 2015; Pasquale, 2015).

The RAG architecture operationalizes this framework in a way that is both computationally efficient and normatively reflexive. Documents are first transformed into UTF-8 plain text and segmented into semantically coherent chunks of approximately (300) to (500) words. Each chunk is embedded into a dense vector space using a sentence-level transformer model $f_{\theta}(\cdot)$ such that, for a text segment ($s_i$), the embedding is

$$
\mathbf{v}*i = f*{\theta}(s_i) \in \mathbb{R}^d,
$$

with (d = 384) when using the all-MiniLM-L6-v2 architecture (Reimers & Gurevych, 2019). These embeddings are indexed in a similarity search structure to enable efficient retrieval.

Queries corresponding to ethical principles are formulated as short natural-language prompts ($q_p$) for each principle (p) in the set

$$
\mathcal{P} = {fairness, transparency, accountability, non\text{-}maleficence, privacy, inclusiveness, autonomy, beneficence}.
$$

Each query is embedded as $\mathbf{u}*p = f*{\theta}(q_p)$, and similarity between query and segment is computed using cosine similarity

$$
cossim(\mathbf{u}_p, \mathbf{v}_i) = \frac{\mathbf{u}_p \cdot \mathbf{v}_i}{\lVert \mathbf{u}_p \rVert , \lVert \mathbf{v}_i \rVert}.
$$

For each principle (p) and each document (d), the top-(k) most similar segments are retrieved and passed to a local large language model, which returns a binary label $y_{p,d} \in {0,1}$ indicating the presence or absence of that principle, along with a supporting quotation and a segment identifier. The resulting presence–absence matrix

$$
M \in {0,1}^{|\mathcal{D}| \times |\mathcal{P}|}
$$

has entries $M_{d,p} = y_{p,d}$ for document set $\mathcal{D}$. This matrix is the basis for computing prevalence, blind-spot scores, and cross-document similarity.

To quantify convergence, the analysis employs Jaccard similarity for principle coverage between pairs of document sets (A) and (B):

$$
J(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert},
$$

where (A) and (B) are the sets of principles with $M_{d,p} = 1$ for the respective firms. High values of $J(A,B)$ indicate strong overlap in stated ethical commitments. In parallel, cosine similarity is used over principle vectors or aggregated embeddings to capture semantic proximity in how principles are framed, even when the exact terminology differs. Blind-spot scores for a principle (p) are defined as

$$
\text{BlindSpot}(p) = 1 - \frac{1}{|\mathcal{D}|} \sum_{d \in \mathcal{D}} M_{d,p},
$$

which corresponds to the proportion of document sets omitting that principle.

This combination of Jaccard, cosine, and blind-spot metrics provides an ethical cartography of the corporate AI governance landscape: it reveals a core of convergence around safety, privacy, accountability, fairness, and transparency, alongside systematic gaps in autonomy and inclusiveness that are most pronounced where institutional oversight is weaker (Buhmann et al., 2019; Morley et al., 2021; Mittelstadt, 2019).

## Repository Contents

The repository is organized to make the RAG pipeline auditable end to end. It typically includes the following components.

First, there is a corpus of original AI ethics and governance documents, in either PDF or converted plain-text form, for the platform and ICT firms included in the study. These documents represent the primary normative artifacts through which firms articulate principles such as fairness, transparency, and accountability (Floridi & Cowls, 2019; Jobin et al., 2019; Fjeld et al., 2020).

Second, there are processed text segments with unique identifiers, each corresponding to a contiguous block of the original document. These segments preserve provenance information so that any RAG classification can be traced back to specific passages. For each segment, the repository stores both the text and its embedding vector, computed using the sentence-transformer model described above (Reimers & Gurevych, 2019).

Third, the repository includes structured outputs from the RAG classification stage. For each document and each principle $p \in \mathcal{P}$, there is a label indicating presence or absence, a supporting quotation, and a set of metadata fields documenting the retrieval scores and model configuration used. These outputs are stored in machine-readable formats to facilitate downstream analysis.

Fourth, summary data derived from the presence–absence matrix are provided, such as firm-level blind-spot scores, principle prevalence statistics, and pairwise similarity matrices. These derived tables reproduce the empirical backbone of the article’s findings on convergence and divergence, including the observation that platform firms cluster tightly in principle space, whereas the industrial comparator exhibits a distinct, compliance-oriented profile.

In addition, scripts or notebooks may be included to illustrate how to reconstruct the main quantitative metrics from the raw and intermediate data. The design goal is that an independent researcher can reproduce the prevalence plots, the similarity distributions, and the blind-spot rankings using only the contents of the repository and standard open-source tooling.

## Ethical and Legal Considerations

All documents in the corpus are drawn from publicly available corporate AI ethics, governance, and responsibility statements. The repository does not redistribute proprietary models or confidential materials. Nevertheless, researchers using these data should treat them as subject to the underlying copyright of the original publishers and firms. The repository is intended for academic and non-commercial research on AI governance, digital ethics, and platform accountability.

Methodologically, the RAG pipeline strives to embody the same principles it analyzes. Reproducibility is supported through version-controlled scripts and structured data formats. Transparency is promoted by retaining the intermediate retrieval and classification outputs, allowing external scrutiny of both successes and errors in principle detection. Proportionality is respected by combining automation with human verification on a sample of cases, thereby reducing the risk of both spurious positives and systematic biases (Mittelstadt et al., 2016; Morley et al., 2021).

## How to Cite

If you use this corpus or the derived metrics in your own work, please cite the associated article on responsible AI and platform governance, as well as the key methodological references. A suggested citation for the dataset itself is:

Warin, T., de Marcellis-Warin, N., & Pilato, V. (2025). Responsible AI Platform Ethics RAG Corpus [Dataset].


