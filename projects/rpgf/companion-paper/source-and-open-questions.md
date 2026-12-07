# Source record and author-review questions

This record accompanies [the manuscript](manuscript.md). It records agent inspection, not human scientific verification. No source or claim has been marked human-verified. The author authorized publication of version 0.1.0 as a preprint on 14 October 2026, of version 0.2.0 on 25 October 2026 and of version 0.3.0 on 20 November 2026. Author identity and identifier are taken from the parent manuscript metadata; no affiliation, funding declaration or consent statement is inferred. Human source-verification flags remain unchanged.

Version 0.1.0 quoted the shared mechanism rules from an unpublished working copy of the parent manuscript. The parent's version 1.3.0 publishes those rules, so version 0.2.0 cites and quotes that release instead. Version 0.3.0 keeps that release as its source for shared rules. It retitles the paper, states that the design is retroactive and that its intended output is a credible consensus, names what an accuracy challenge contests, cites SchellingCoin for the Schelling-point pattern, states that the design holds no exceptional-intervention authority and names the arbitrator as a Kleros-like decentralized court. Evidence records E011 to E014 and excerpts P14 and P15 support these additions. Each earlier version's source record remains at its `public-goods-v*` tag, and its publication checks remain in [the verification record](verification-results.json): under `publication_preparation` for version 0.1.0 and under `release_0_2_0` for version 0.2.0. Availability notes may record later removal of working documents without changing their recorded digests or verification status.

## Authority and scope

The paper develops the author's current **ongoing public-goods curation and funding** design. This is a settled direction, not a choice awaiting ratification against the earlier fixed-round application document. The author clarified that current design decisions take precedence over outdated prose under the project directories and requested this consistency audit.

The [foundational working manuscript](../../../paper.qmd) owns the current shared mechanism rules. The released parent and its archived excerpts document their published baseline. The author decisions recorded as E015 govern the current companion draft's funding, attribution and court-timeout rules. E004 preserves an earlier working copy for historical comparison.

The [presentation evidence register](https://github.com/0xferit/decentralized-curation/blob/73000c9e696ee08c91681e729d0d0927630c11de/docs/presentation-sources.md) documents the ongoing-funding baseline, including immediate claimability of earned funding. The companion's working decisions extend that baseline.

The [claim register](claims.csv) maps numbered evidence comments in the working manuscript to [source identifiers](source_manifest.json). Each hash covers the preceding prose paragraph or contiguous list block, excluding the evidence comment and normalizing whitespace to single spaces. Published works use the [shared bibliography](../../../references.bib). The [verification record](verification-results.json) covers the published snapshots. All working claims retain their unverified scientific status.

## Inspected evidence

Relevant parent and presentation-register passages are preserved in [the archival evidence supplement](source-evidence.md); the full-source digests identify the versions from which they were extracted.

Inspection date: 14 October 2026; E001 and E002 were re-inspected on 25 October 2026 for version 0.2.0. For version 0.3.0, the line ranges and digests of the fifteen parent excerpts were checked again against the published source on 20 November 2026. Local source digests identify the bytes inspected even where the working tree was uncommitted. They do not make those bytes a publicly archived release.

| ID | Source and role | Inspection and boundary |
| --- | --- | --- |
| E001 | Ferit Tunçer, *Decentralized Curation: Trustless Transformation of Information into Knowledge*, version 1.3.0. [Published preprint](https://doi.org/10.5281/zenodo.23636842). | Zenodo metadata and the released Portable Document Format (PDF) file opened directly. Metadata gives 25 October 2026, version 1.3.0 and the stated title and creator. Framework, inherited concepts, shared mechanism rules and published limitations. |
| E002 | [Archived parent excerpts](source-evidence.md) from the published version 1.3.0 source. | Quotes `paper.qmd` at the published source revision `8dafde2cd6407cfb4631d70677a3fa22801a9c69`: architectural commitments, the modeled dispute-resolution provider, accuracy, relevance, jury, fees, coherence penalties, appeals and their limits. Each excerpt's digest binds it to that source. |
| E003 | [Presentation evidence register](https://github.com/0xferit/decentralized-curation/blob/73000c9e696ee08c91681e729d0d0927630c11de/docs/presentation-sources.md). | Inspected author clarifications about ongoing funding, accuracy, existing earnings, allocation, appeals, source scope and evidence limits. This is the local authority for the selected ongoing profile. It is not a peer-reviewed study or executable specification. |
| E004 | Earlier fixed-round application document (deleted). | Working copy modified at parent repository HEAD `ba7eb4ec37eda970dc7d7051a066ec5ad67dc573`. Re-read only to locate stale requirements and conflicting lifecycle/accounting rules. The recorded digest identifies those uncommitted bytes, not a released or retrievable Git snapshot. No adopted mechanism claim in this draft depends on it. |
| E005 | [Workshop policy definitions](https://github.com/0xferit/decentralized-curation/blob/73000c9e696ee08c91681e729d0d0927630c11de/public/domain.js). | Inspected `POLICY` only for the research-infrastructure illustration. The scope, prompts and attribution rule are workshop-specific. No project-specific empirical claim from the nominee descriptions is reused. |
| E006 | Clément Lesaege, Federico Ast and William George, *Kleros: Short Paper*, version 1.0.7, September 2019. [Primary PDF](https://kleros.io/static/whitepaper.pdf). | Title page and sections 2 and 4 opened. Supports attribution of the Schelling-point and coherence-incentive design family, not proof that this application is truthful or secure. |
| E007 | Nolan Miller, Paul Resnick and Richard Zeckhauser, *Eliciting Informative Feedback: The Peer-Prediction Method*, 2005. [Publisher record](https://pubsonline.informs.org/doi/10.1287/mnsc.1050.0379); [author-hosted copy](https://rzeckhauser.scholars.harvard.edu/sites/g/files/omnuum4441/files/rzeckhauser/files/feedback.pdf). | Publisher metadata and abstract, author record and page 1360 opened. Supports the narrow distinction between rewarding agreement and eliciting informative reports. Its equilibrium result is not attributed to this game. |
| E008 | Timothy Kassis, Vinayak Agarwal, Yuhuan He, Darshil Patel and Aubrey M. Brueckner, *Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents*, 2026. [arXiv record](https://arxiv.org/abs/2609.00065). | Current record opened; version 2 lists these authors. Included only for the preparation method. |
| E009 | [Worked example](worked-example.json). | Synthetic parameters and exact arithmetic generated for this manuscript. No observations, participant data, costs, market prices or study results are implied. |
| E010 | Author’s 14 October 2026 revision brief for the ongoing funding design. | The author stated that current decisions are more up to date than project documents and requested correction of inherited stale assumptions. The revision brief confirms the ongoing profile, optional later beneficiary funding, preserved immediate claimability, nomination-scoped challenges and separate relevance procedures. This is an instruction/provenance record, not empirical evidence. |
| E011 | Vitalik Buterin, *SchellingCoin: A Minimal-Trust Universal Data Feed*, Ethereum Foundation blog, 28 March 2014. [Blog post](https://blog.ethereum.org/2014/03/28/schellingcoin-a-minimal-trust-universal-data-feed). | Post opened. Supports attribution of the Schelling-point oracle pattern, its interquartile payout and its hedged premise that the truth is the most powerful Schelling point. It raises a small briber's attack only to judge it impractical, so it is not a source for that attack, and it is not evidence about this application's payoffs. |
| E012 | Ferit Tunçer, [author decision on exceptional-intervention authority](https://github.com/0xferit/manuscript-decentralized-curation/issues/183), issue #183, filed 25 October 2026. | Inspected on 26 October 2026; the body had no edits. Supports only the design's position on exceptional-intervention authority and the application of the disclosure rule to deployments that add one. |
| E013 | Ferit Tunçer, [author decision on dispute resolution](https://github.com/0xferit/manuscript-decentralized-curation/issues/181#issuecomment-6404599850), issue #181 and its refining comment, both filed 25 October 2026. | Inspected on 26 October 2026; neither the body nor the comment had edits. Supports only the design's commitment to a Kleros-like decentralized court rather than to Kleros's implementation, and the alternatives the author names. |
| E014 | Vitalik Buterin, *Review of Optimism Retro Funding Round 1*, blog post, 16 November 2021. [Blog post](https://vitalik.eth.limo/general/2021/11/16/retro1.html). | Post opened on 19 November 2026. Supports only that retroactive public-goods funding rewards work already done and that Optimism ran it as a round; it is not evidence about this application's design or outcomes. |
| E015 | Ferit Tunçer, author decisions of 6 December 2026 for the working manuscripts. | Design choices for pool parameters, accuracy and relevance settlement, attribution, nomination revisions, earning eligibility, retained budgets, wallet designation and collection, and court timeouts. These decisions specify the working design. They supply no empirical validation or authorization for a new deposit. |

### Exact source fingerprints

The 256-bit Secure Hash Algorithm (SHA-256) digests below identify the inspected source bytes.

| Source | SHA-256 |
| --- | --- |
| Released parent PDF, E001 | `d127537d76fea58b7836c34b5ea9c193b2daf3cd4283658a731c4335b6c1c2d3` |
| Published parent manuscript source, E002 | `9cb527b355bad111e6cd5956be38fa4f6a42aff849e19e5c3bc48889b7e15e6f` |
| Presentation register, E003 | `ca74354d104da4f1eaff64d23f4efa6a3038f40a9c9a8658f2782c6d731908c8` |
| Working fixed-round design, E004 | `760c73555074770cd17b51ab2b4812ece9f2fbe31256fb6a84d1c962521a5b15` |
| Workshop policy source, E005 | `18fd821d8d74c7e10ad688f1c006c8176f7a2f1d67257dddd2533a50b03aef6d` |

The published source revision is [8dafde2cd6407cfb4631d70677a3fa22801a9c69](https://github.com/0xferit/manuscript-decentralized-curation/tree/8dafde2cd6407cfb4631d70677a3fa22801a9c69). The released PDF and metadata were read through public Zenodo endpoints. No unpublished manuscript text was transmitted to an external service.

## Decisions already settled

| Topic | Rule used by this paper | Evidence |
| --- | --- | --- |
| Scope | Public-goods curation is one application of the broader framework. | E001, E003, E010 |
| Curation and funding | Relative weights can be established before a beneficiary budget exists. Curation still needs service resources. | E003, E010 |
| Allocation and unused budgets | [Allocation of eligible weights and retention of unused scheduled funds](manuscript.md#6-turn-curated-weights-into-funding-when-funding-exists). | E002, E003, E015 |
| First earning | [Pool-specific waiting period, assessment and eligibility during challenges](manuscript.md#6-turn-curated-weights-into-funding-when-funding-exists). | E003, E010, E015 |
| Beneficiary wallets and earned balances | [Public designation and replacement](manuscript.md#3-publish-contributions-as-contestable-nominations) and [collection to the wallet in effect at accrual](manuscript.md#preserve-the-distinction-between-earned-and-prospective-funding). | E003, E010, E015 |
| Accuracy | Active nominations remain challengeable before and during relevance assessment. Successful challenges transfer the bond and return the counter-stake to the fact-checker, close that nomination and permit a fresh nomination under ordinary rules. | E002, E003, E010 |
| Challenge cashflows and court timeouts | [Court deadlines, payment defaults and refunds](manuscript.md#why-put-a-deposit-at-risk). Timeout outcomes are public-goods application rules. | E002, E015 |
| Relevance | Private reports, separate service fees and utility-token coherence incentives; honesty, care and competence are distinct. Competence selection is conditional, not proved by winning a round. | E002, E003, E010 |
| Appeals and reassessment | Fixed-target public score positions and a common appeal jury/pot; periodic reassessment is separate. Issuance, finality, refunds, prior funded contests and qualifying post-exit continuation retain their specified meanings. | E002, E003 |
| Attribution and revisions | [Distinct and jointly credited contributions](manuscript.md#a-concrete-goal-and-rubric) and [the scope of evidence updates](manuscript.md#5-separate-appeals-from-reassessment). | E002, E005, E015 |
| Intervention authority | The design gives no actor a power to pause, upgrade or override execution outside the published rules. A deployment that adds such an authority must make that authority and its duration visible. | E001, E002, E012 |
| Dispute resolution | An external decentralized court reached through the `IArbitrable` interface decides accuracy challenges, with Kleros v1 as the parent's modeled provider. The design commits to a Kleros-like court, not to Kleros's implementation. | E001, E002, E013 |

## Documentation drift corrected in this draft

The previous draft treated the earlier fixed-round document as a coequal source and asked the author to ratify the already-selected ongoing profile. That framing is removed. The old document's finite holdback/disbursement lifecycle does not restrict the ongoing application's active-nomination challenge window or the immediate collection of earnings.

The previous draft also borrowed a universal materiality threshold and a mandatory bounded period per nomination. The current shared accuracy rules support proposition-specific challenges and do not impose that materiality condition. A pool may publish relevant temporal and evidentiary requirements, but the example template is not a protocol-wide mandatory schema. The current shared challenge grounds include factual falsification, lack of testability, topic-scope violations and semantic template violations; the old batch profile's removal of a scope-violation type is not inherited.

The foundational paper defines the counter-stake and challenge tax for a merits dispute. The public-goods timeout terms in E015 address missed required payments and court silence. The earlier fixed-round document supplies neither the stake basis nor the timeout default.

No protocol claim in the revised manuscript uses E004 as normative support. Deleting the obsolete document does not change the historical inspection record or its verification status.

## Remaining implementation questions

The working rules above determine entitlement, destination and forfeiture. An implementation still needs to record the evidence for a project's published wallet and its changes, distinguish missed required payments from court delay, and reconcile scheduled earnings with changes in eligible weights. The parent also leaves engineering work on cryptographic proof validation, numerical representations, payment interfaces and exceptional cancellations.

## Research and publication work

The evaluation agenda must test net returns, evidence acquisition, effort and competence separately, including asset valuations, opportunity costs and adversarial coordination. The absence of an informational edge alone does not establish a negative total expected payoff. Work on causal impact needs a policy and evidentiary standard distinct from the current-reliance illustration.

The companion remains a preprint. Journal submission is deferred. Its tagged releases bind published source and reviewed PDF to a specific commit. The current working revision is for author review.

## Verification record

- Agent inspected the sources and verified public bibliographic metadata, with source roles kept distinct.
- The [verification record](verification-results.json) preserves the arithmetic and manuscript-to-registry checks for the archived publication snapshots.
- Human source verification and scientific approval remain pending. Automated checks do not certify truth, completeness, novelty, incentive compatibility or publication readiness.
- No human subjects, observations, experiments, deployments or performance measurements were created or claimed.
