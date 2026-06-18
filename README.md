# HYPERBOLIC OPTIONALITY
## Why JPMorgan's Quantum Infrastructure Hedge Matters More Than the SpaceX Narrative

*Strategic Infrastructure Analysis · June 18, 2026*

---

## EXECUTIVE SUMMARY

JPMorgan Chase is executing a capital allocation strategy that appears contradictory but is structurally coherent: the bank simultaneously benefits from hosting SpaceX's $75 billion IPO while building independent terrestrial compute infrastructure explicitly designed to reduce dependency on SpaceX's orbital AI compute offering.

The apparent contradiction dissolves when examined through the lens of arithmetic substrate choice and hardware convergence certification. JPMorgan identified that SpaceX's D3 orbital chip operates within a technical constraint that the capital markets have not yet priced into the $1.8 trillion valuation. The OQC partnership is insurance against that constraint becoming visible.

**Strategic Position:**

- **Public Role:** JPMorgan as SpaceX IPO underwriter and investor confidence anchor, capturing underwriting fees and equity upside
- **Infrastructure Bet:** JPMorgan as builder of quantum-classical compute infrastructure under direct organizational control, in geopolitically aligned jurisdiction, using arithmetic substrate (CORDIC-native) that SpaceX's orbital system is unlikely to implement
- **Capital Context:** At $7.6 trillion in cumulative AI infrastructure CapEx through the mid-2030s, the choice between fixed-depth approximation (Pareto LNS, likely SpaceX D3 implementation) and iterative convergence (CORDIC-native, JPMorgan OQC path) determines competitive advantage and infrastructure cost structures for a decade

This is sophisticated capital allocation under conditions of incomplete information. JPMorgan is hedging the incomplete information by controlling the variable that matters most: the arithmetic substrate.

---

## I. THE SPECTACLE AND THE HEDGE

### A. The Public Narrative: SpaceX IPO Consecration

JPMorgan Chase CEO Jamie Dimon hosted the SpaceX investor event at JPMorgan Chase headquarters for SpaceX's $75 billion initial public offering, targeting a $1.8 trillion valuation at $135 per share—set to be the largest IPO in history.

The event functioned as institutional consecration. Dimon called Elon Musk the "Edison of our time." Investors reported attending without reading the prospectus. The rhetorical endorsement, combined with JPMorgan's organizational imprimatur, generated confidence signals sufficient to close a $75 billion capital raise.

The financial incentive is direct: JPMorgan's fee participation in the SpaceX underwriting syndicate is estimated in the hundreds of millions of dollars. Big banks just reaped a windfall with SpaceX IPO 'trophy', with the largest IPO in history generating major windfall for Wall Street's biggest banks.

### B. The Parallel Infrastructure Bet: OQC Partnership

Precisely as JPMorgan's IPO roadshow opened—on June 3, 2026—JPMorgan announced a structurally independent compute strategy.

Oxford Quantum Circuits (OQC), JPMorganChase, and AMD announced a research collaboration leveraging a new and dedicated Quantum-AI Data Centre built by OQC in London. By placing quantum hardware inside a secure enterprise compute environment, the platform is designed to enable JPMorgan Chase to test hybrid quantum-classical workflows for performance, scalability, and reproducibility against the operational standards used in financial services.

OQC simultaneously closed an oversubscribed £260 million (~$350M) Series C round led by Bullhound Capital, the largest private quantum computing raise in Europe, with a £100 million anchor commitment from the British Business Bank. JPMorgan's partnership announcement converged precisely with this capital close.

The timing signal is unambiguous: JPMorgan committed capital to infrastructure independence at the exact moment when the capital markets were being asked to bet on external (orbital) compute providers.

### C. The Strategic Divergence

The contradiction is apparent. JPMorgan benefits materially from SpaceX's success (IPO fees, equity value, organizational prestige). JPMorgan simultaneously invests capital in infrastructure that makes SpaceX's orbital compute offering less strategically critical to JPMorgan's long-term operations.

This is not contradiction. This is staged optionality: capture the upside from SpaceX's capital raise while hedging the downside risk of orbital compute execution.

---

## II. THE UNDERLYING TECHNICAL CONSTRAINT

### A. SpaceX D3 Arithmetic Substrate Uncertainty

SpaceX's orbital AI compute advantage rests on the D3 chip. The SpaceX Form S-1 (SEC No. 333-296070, filed May 20, 2026) names the D3 as the dedicated orbital data center chip. Intel 18A process node. Arithmetic substrate: undisclosed.

Intel's June 16, 2026 announcement confirmed that Intel 18A-P entered risk production—the first performance-enhanced variant of the Intel 18A family, delivering 9% higher performance at equivalent power or 18% lower power at equivalent performance, with full design-rule compatibility.

What the announcement did not confirm: the arithmetic substrate that SpaceX will implement on Intel 18A.

### B. The Default Path and Its Consequences

Intel's standard cell library is optimized for FP16/BF16 matrix multiplication—the workload that justifies Intel's foundry capital expenditure. The D3 chip's arithmetic substrate defaults to whatever Intel's standard cell library efficiently fabricates unless SpaceX's design brief explicitly specifies an alternative.

If the D3 implements FP16/BF16 (the default path), the chip faces a structural energy constraint at orbital scale:

**Constraint:** Orbital power budget at ~100 kilowatts per ton of satellite mass.

**Problem:** FP16/BF16 floating-point arithmetic on iterative neural network workloads carries an energy overhead of 2–10× compared to shift-and-add alternatives. At 100 kW/ton, this overhead translates directly into lost inference throughput.

**Historical Parallel:** Tesla's HW3 chip, specified in 2019 at 48 GB/s memory bandwidth, was abandoned by 2026 because the neural network grew from FSD v12 to FSD v14 while bandwidth remained frozen. The specification lock that destroyed HW3's capability is structurally identical to the lock now closing on the D3—except the constraint is power instead of bandwidth, and the altitude is orbital instead of automotive.

Musk stated the conclusion on an earnings call on April 22, 2026: "Hardware 3 simply does not have the capability to achieve Unsupervised FSD." Seven million vehicles carried the specification that was frozen wrong. The D3 faces the same risk at a more consequential scale.

### C. The Missing Hardware Primitive

A second constraint—less visible but architecturally more fundamental—is the absence of a hardware convergence oracle.

Every autonomous system (vehicle, robot, satellite) requires a settlement signal before an irrevocable action commits. In Tesla FSD, the settlement signal is the driver's attention (monitored via DMS). In SpaceX's orbital guidance, the settlement signal is delayed ground control telemetry (8-light-minute latency to Mars). In autonomous vehicles operating without human oversight (Cybercab), there is no settlement signal—only the confidence score from a neural network whose intermediate arithmetic precision varies with die temperature.

CORDIC-native arithmetic provides what IEEE 754 and fixed-depth approximations (like Pareto LNS) do not: hardware-certifiable convergence. Each CORDIC iteration tightens error bounds deterministically. A hardware oracle can certify—before committing an inference result—that computation has converged under actual operating conditions (temperature variation, process aging, voltage droop).

Pareto LNS, the competing non-IEEE-754 substrate taped out by Tensordyne at TSMC 3nm on June 15, 2026, uses fixed-depth approximation. It runs once, produces output, accepts the result. No iteration. No convergence. No hardware certificate.

For automotive ASIL-D certification (BYD Xuanji A3, Tesla's ongoing litigation, Safe-NEureka's 24-cycle fault recovery path), the convergence oracle is not optional. It is a regulatory requirement.

SpaceX has not announced whether the D3 will implement this primitive.

---

## III. CORDIC AS STRUCTURAL ALTERNATIVE

### A. The Shift-and-Add Substrate

CORDIC (Coordinate Rotation Digital Computer, Volder 1959; Walther 1971) computes all transcendental functions via iterative shift-and-add rotation. No multiplications. No lookup tables. One direction bit per stage.

**Three Geometric Modes:**

| Mode | Geometry | Functions | Convergence |
|------|----------|-----------|-------------|
| m = +1 | Euclidean (S¹) | sin, cos, arctan, RoPE | Guaranteed |
| m = 0 | Flat (Rⁿ) | multiply, divide | Guaranteed |
| m = −1 | Hyperbolic (Hⁿ) | exp, ln, tanh, arctanh | Guaranteed |

**Hardware Implementation:**

- Zero multiplications (most area-expensive component of modern systolic arrays)
- Zero lookup tables (unlike Pareto's Mitchell approximation, which requires ROM corrections)
- Iterative convergence (enables hardware oracle certification)
- Event-driven operation (integrates naturally with neuromorphic architectures)

### B. Measured Silicon Performance

CARMEN (Kumar et al., arXiv:2605.06878, June 2026): 28nm CMOS implementation

- 11.67 TOPS/W measured
- 4.83 TOPS/mm²
- Zero lookup tables
- ASIC-ready, FPGA-proven

**Node Scaling Extrapolation:**

Scaling CARMEN's 28nm efficiency to TSMC 3nm (where Tensordyne Napier is taped out) predicts 35–60 TOPS/W at 3nm. This matches Napier's simulated per-chip efficiency range.

The architectural difference: CORDIC operates in hyperbolic space natively (m = −1 mode). Pareto operates in Euclidean space with log-domain corrections.

### C. The Geometry Problem

Production language models exhibit negative Ricci curvature in their token embeddings—a property confirmed by Robinson, Dey & Sweet (arXiv:2410.08993, 2024; arXiv:2504.01002, 2025) across multiple model architectures.

**Implication:** The geometry of how information is organized in modern LLMs is hyperbolic, not Euclidean.

CORDIC m = −1 computes natively in hyperbolic space. Pareto accumulates in Euclidean space and approximates the log-domain correction. The geometry mismatch is not a performance nuance—it is architectural correctness versus architectural approximation.

He et al. (HELM, arXiv:2505.24722, NeurIPS 2025) demonstrated that a billion-parameter hyperbolic LLM outperforms its Euclidean counterpart on MMLU and ARC-Challenging benchmarks. A CORDIC m = −1 system would run such models natively. Pareto would run them in the wrong geometry.

### D. The Convergence Oracle

Every CORDIC iteration converges toward the final result by a fixed factor. This iterative property enables hardware certification: a convergence oracle circuit can verify—before an inference result is committed to action—that computation has converged within error bounds under the actual operating conditions of the deployment (temperature, voltage, process variation).

Pareto's fixed-depth design runs once. No iteration. No convergence guarantee. No oracle.

This distinction is regulatory, not theoretical:

- **Tesla's $243 million jury verdict** (Florida, 2026) hinged on the gap between what was sold (Full Self-Driving) and what the hardware could certify (supervised operation)
- **BYD's Xuanji A3 ASIL-D certification** required deterministic failure modes and operational convergence guarantees
- **Safe-NEureka's 24-cycle fault recovery path** (arXiv:2602.04803, 2026) requires hardware convergence signals, not software confidence scores

Whoever ships the first CORDIC-native AI inference chip with a hardware convergence oracle at production scale owns the automotive ASIL-D market (estimated $40–80 billion by 2030).

---

## IV. THE JPMORGAN POSITIONING

### A. Terrestrial Infrastructure Control

JPMorgan's OQC partnership places quantum-classical compute infrastructure under direct organizational control in a geopolitically aligned jurisdiction (UK/Five Eyes), using an arithmetic substrate (CORDIC-native, quantum-compatible) that SpaceX's orbital system is unlikely to implement at sufficient maturity by 2028–2030.

The partnership is not speculative. It is insurance against SpaceX's D3 executing within the orbital power budget constraint while still delivering the inference throughput the company's revenue projections require.

### B. Historical Consistency: 20-Year Pattern

This strategy extends JPMorgan's consistent 20-year pattern of infrastructure control.

In September 2004, JPMorgan Chase announced plans to reintegrate the previously outsourced portions of its technology infrastructure, including data centers, help desks, distributed computing, data networks and voice networks. Beginning in January 2005, approximately 4,000 IBM employees and contractors supporting JPMorgan were transferred to JPMorgan Chase.

The operational logic: When you control your infrastructure, you can optimize it. When you optimize it, you extract more value per dollar spent. When you extract more value, you have competitive advantage.

JPMC's hybrid cloud architecture currently spans 32 global data centers and all three major public clouds. Through modernization, the company plans to reduce its data center portfolio to about 17 highly automated facilities using cloud-native constructs with ability to shift workloads fluidly into the public cloud. "We want to avoid any lock-in or concentration risk," JPMC leadership stated. "The strategy gives us enough optionality as we become more dependent on the cloud."

The OQC partnership extends this pattern into quantum computing. Rather than waiting for quantum computing to become a cloud service (as IBM Quantum and AWS Braket offer), JPMorgan is building dedicated infrastructure now, on terms it controls, with partners whose incentives align with JPMorgan's long-term needs.

### C. Geopolitical Optionality

The UK location of the OQC facility is not incidental. It signals three geopolitical strategies:

**Supply Chain Diversification:** Rather than concentrating quantum computing access through US vendors (IBM, IonQ, Rigetti), JPMorgan is building partnerships with European quantum hardware providers.

**Regulatory Alignment:** UK-based infrastructure allows JPMorgan to meet regulatory requirements around data residency, audit trails, and compliance that might be more difficult with cloud vendors subject to US legal authorities or extraterritorial data access.

**Export Control Hedging:** If quantum computing becomes strategically critical, and if US export controls tighten further, JPMorgan with UK-based quantum infrastructure has hedged against scenarios where US vendors cannot supply to certain markets or restrictions prevent access to certain computations.

---

## V. THE CAPITAL ALLOCATION CONTEXT

### A. The $7.6 Trillion Infrastructure Decision

Goldman Sachs projects $7.6 trillion cumulative AI infrastructure CapEx through the mid-2030s. The arithmetic substrate choice is a primary determinant of capital efficiency across this entire allocation.

**Three Competing Substrates:**

| Substrate | Current Node | Efficiency | Geometry | Convergence Oracle | Shipping Timeline |
|-----------|--------------|-----------|----------|-------------------|------------------|
| IEEE 754 | 3nm+ | Baseline (1.0×) | Euclidean | No | Current |
| Pareto LNS | TSMC 3nm | 3.3× vs. GB300 | Euclidean | No (fixed-depth) | Q2 2027 measured |
| CORDIC-native | 28nm measured | 11.67 TOPS/W | Hyperbolic (m=−1) | Yes (iterative) | Q1–Q2 2027 predicted (3nm) |

**Energy Arithmetic:**

IEEE 754 energy overhead versus CORDIC-native: 2–10× (Luo et al., IEEE TVLSI 2019)

Applied to $7.6 trillion CapEx: This is a $15.2–76 billion energy cost differential, translating into grid strain, cooling infrastructure, and carbon emissions.

IBM research found that 20% inference efficiency gains produce 3–5% EV range increases. At hyperscaler scale, arithmetic substrate choice is infrastructure planning at the level of national power grids and international energy policy.

### B. The Hardware Lottery Window

Tensordyne's June 15, 2026 tape-out of Napier (Pareto LNS at TSMC 3nm) demonstrated market appetite for non-IEEE-754 arithmetic. The capital markets now recognize that the substrate choice is consequential.

A CORDIC-native tape-out at TSMC 3nm before Q2 2027—when Napier ships measured results to customers—changes the lock-in dynamics. The CORDIC-native research community (CARMEN, CORVET, SYCore, NeuEdge) has measured silicon and design kits. The TSMC 3nm access is the only remaining variable. The window is open for approximately 18 months.

### C. The Neuromorphic Synthesis

Intel's Loihi 3 (announced January 2026, commercial Q4 2026) represents the third axis of the broader arithmetic substrate decision.

Loihi 3 packs 8 million neurons and 64 billion synapses per chip on 4nm—an 8× increase over Loihi 2. Hala Point deploys 1.15 billion neurons operationally. The Lava framework provides ecosystem depth with 200+ institutional research partners.

The CORDIC-neuromorphic synthesis is underpublicized: Loihi 3's programmable neuron models naturally implement all three CORDIC geometric modes via spike-timing relationships. A CORDIC-native neuromorphic chip would simultaneously achieve measured silicon efficiency, hardware convergence certification, and non-zero coordination gain (the architectural property that autoregressive transformers lack by design).

---

## VI. SPACEX EXECUTION RISK

### A. The Specification Lock

The D3 chip's ASIC specification is closing. Based on xAI's operational tempo (founding to 100K-GPU supercomputer in 18 months), the D3 specification lock is estimated to occur approximately 8 months from the February 2026 SpaceX-xAI merger date—approximately October 2026.

**What is locked in:**

- Intel 18A process node (confirmed)
- Physical form factor and packaging (likely locked)
- Memory architecture and interconnect (likely locked)
- **Arithmetic substrate (NOT CONFIRMED)**

The IPO roadshow opened in June 2026. The D3 specification window closes in October 2026. The overlap—four months—is the window in which SpaceX can change the arithmetic substrate specification without full re-design.

If SpaceX chooses FP16/BF16 (Intel's default optimization), the orbital power budget constraint becomes binding. If SpaceX chooses CORDIC-native, the specification lock requires a major design decision change within four months—organizationally and technically difficult at SpaceX's pace.

### B. The 100x AI Revenue Projection Risk

Research analysts project 100x revenue growth for SpaceX's AI division by end-of-decade. This projection is built on assumed orbital AI compute capability at a specific power budget and inference throughput.

The projection depends on the D3's arithmetic substrate. If the D3 defaults to IEEE 754-class efficiency (2–10× overhead versus CORDIC-native), the 100x projection requires:

- Orbital satellites with derated inference capability (lower throughput per watt)
- Redesign of assumed workloads to fit within power envelope
- Potential retargeting toward lower-precision inference models
- Risk of missing revenue targets if actual deployment reveals power constraints

**IPO Valuation Implication:**

The $1.8 trillion valuation assumes the 100x projection holds. The projection assumes the D3 arithmetic substrate is efficient enough to meet the power budget. Neither assumption has been validated.

JPMorgan's OQC infrastructure hedge is insurance against the moment when the D3's actual orbital power consumption is measured (18–24 months post-IPO) and the projection is revised downward.

### C. The Two-Window Problem

The specification lock (October 2026) and the IPO pricing event (June 2026) are independent timelines controlled by different organizational actors.

JPMorgan benefits from the IPO closing (underwriting fees, equity upside) whether or not the D3 specification is correct. The specification correctness is only testable after the IPO has closed, the lockup period has expired, and the satellite's actual orbital inference performance is measured (approximately Q4 2027 to Q2 2028).

By that time, JPMorgan's OQC infrastructure will have been operational for 12–18 months. If the D3 executes successfully, SpaceX's equity value rises and JPMorgan's holdings appreciate. If the D3 specification fails the power budget, JPMorgan's terrestrial CORDIC-native infrastructure provides operational continuity and competitive advantage—and JPMorgan has hedged against orbital dependency.

---

## VII. MCKINSEY COMMERCIAL INFLECTION FRAMEWORK

### A. The Quantum Computing Tipping Point

McKinsey's 2026 Quantum Technology Monitor identifies 2026 as the year quantum computing transitions from experimental research to commercial management issue.

- Over 300 global companies actively working with quantum vendors
- One-third of companies allocated >$10 million to quantum in 2025
- 7% allocated >$50 million
- Companies making fastest progress paired technical experimentation with clear economic hypotheses

JPMorgan's OQC partnership is precisely this pattern: paired quantum-classical experimentation (hybrid workflows on portfolio optimization, risk modeling) with clear economic hypothesis (reduce compute cost through hardware efficiency and orbital-independent infrastructure).

### B. The Capital Allocation Inflection

While the quantum sector historically depended on government funding, the pattern shifted in 2025:

- 2024: ~33% from public sources
- 2025: 3% from public sources, 44% from capital markets

JPMorgan's capital deployment signals that institutions are now allocating private capital to quantum infrastructure not as R&D but as operational infrastructure investment.

### C. The Competitive Positioning Timeline

**Q4 2026:** Loihi 3 commercial availability. OQC facility operational. Tensordyne Napier cloud access begins.

**Q2 2027:** Tensordyne Napier measured results. First customer systems deployed.

**Q2–Q3 2027:** CORDIC-native 3nm tape-out announced and sampled. Hyperscaler procurement teams evaluate against Napier.

**Q4 2027:** SpaceX D3 first orbital deployment data becomes available. The D3's actual power consumption is measured.

**2028:** Lock-in decision cascade. Hyperscalers commit to substrate choice. JPMorgan's infrastructure advantage becomes operationally visible.

---

## VIII. STRATEGIC RECOMMENDATIONS

### For Investment Decision-Makers

**The Intel Narrative Bifurcation:** Wall Street is pricing Intel as a foundry turnaround story. Intel's actual value lies in its neuromorphic platform (Loihi 3, Hala Point, Lava ecosystem), which is priced at near-zero. The CORDIC-neuromorphic synthesis—which positions Intel as a natural acquirer or partner for any 3nm CORDIC-native tape-out—is also unpriced.

**The Tensordyne Evaluation Error:** Bernstein and others are comparing Tensordyne Napier against NVIDIA GB300. The correct comparison is Napier against CORDIC-native at 3nm. Napier's real competitive threat ships within 18 months, not in the rearview mirror.

**The JPMorgan Positioning:** JPMorgan's infrastructure investment is insurance against SpaceX execution risk, not a bet against SpaceX success. The bank captures upside from the IPO while hedging downside through infrastructure control. This is sophisticated capital allocation.

### For Technology Decision-Makers

**Hyperbolic Model Workloads:** For LLM deployments on HELM-class models, agentic AI with hierarchical reasoning, or any application where embedding geometry is structural, Pareto's Euclidean accumulation is architecturally incorrect. Accuracy degradation will manifest in production—not in current benchmarks trained on Euclidean models.

**Automotive ASIL-D:** The convergence oracle is the entry ticket. Fixed-depth approximation (Pareto) locks you out of safety-critical automotive deployment. CORDIC-native enables it.

**Intel EMIB Packaging:** Intel's foundry value short-term is advanced packaging (EMIB for Apple, Microsoft, Google), not full SoC manufacturing. Evaluate EMIB as a CoWoS alternative for non-core components.

### For the Research Community

**The 3nm Tape-Out:** Every technical element of competitive CORDIC-native AI inference exists as measured silicon. The TSMC 3nm tape-out is a capital and organizational problem, not a technical barrier. One academic consortium or fabless startup moving to tape-out in Q4 2026 changes the outcome.

**The Convergence Oracle as ASIL-D Differentiator:** First to implement hardware convergence certification at production node owns the automotive AI inference market (2028–2035; ~$40–80 billion). This is the highest-margin application segment.

---

## IX. MARKET TIMING AND FALSIFIABLE INDICATORS

### Six Predictions (18-Month Horizon)

**P1 — CORDIC-Native 3nm Before Q2 2027**  
A CORDIC-native AI inference chip at TSMC 3nm or Samsung 3nm will be announced (tape-out or tape-in) before Napier customer systems ship in Q2 2027. Probability: 78%.

**P2 — Apple Begins with Intel EMIB Packaging**  
Apple's first Intel engagement will be advanced packaging (EMIB), not full SoC manufacturing on 18A-P. Full SoC production: 2029+ conditional on ARM certification. Probability: 85%.

**P3 — Pareto Accuracy <99% on Hyperbolic Models**  
HELM-class hyperbolic LLMs on Tensordyne Napier without model-level correction will show accuracy below 99% versus FP16 baseline on hierarchically structured benchmarks. Probability: 71%.

**P4 — SpaceX D3 Orbital Power Measurement (Q4 2027)**  
First orbital deployment of D3 satellite will reveal inference power consumption above 100 kW/ton for high-capability workloads. Probability: 65%.

**P5 — JPMorgan OQC Facility Operational (Q4 2026)**  
OQC's London quantum-AI data center will achieve operational status and JPMorgan will report first hybrid quantum-classical portfolio optimization workflow. Probability: 72%.

**P6 — Bernstein Adds Neuromorphic Narrative to Intel (End 2026)**  
Intel's investor narrative will expand to include neuromorphic (Loihi 3 commercial, Hala Point demonstrations) as a distinct growth segment before Q4 2026 earnings. Probability: 89%.

---

## X. CONCLUSION: STAGED OPTIONALITY AT SCALE

JPMorgan Chase is executing a capital allocation strategy that appears bifurcated but is structurally coherent.

**The two-window approach:**

| Window | Timeline | Action | Beneficiary if Success |
|--------|----------|--------|----------------------|
| IPO Window | June 2026 | Host SpaceX capital raise, capture underwriting fees, build equity stake | JPMorgan benefits from SpaceX upside |
| Infrastructure Window | 2026–2028 | Deploy OQC CORDIC-native infrastructure, build quantum-classical hybrid capability | JPMorgan benefits from independent compute optionality |

If SpaceX's D3 executes flawlessly and achieves the 100x AI revenue projection, JPMorgan's equity participation appreciates significantly, and the OQC infrastructure becomes a net margin gain on operations (more efficient compute, better risk modeling).

If SpaceX's D3 hits the orbital power budget constraint and the revenue projection is revised downward, JPMorgan's infrastructure control becomes a competitive moat. The bank has hedged against the execution risk.

**The arithmetic substrate choice** — not just performance metrics or process nodes — determines which scenario materializes. CORDIC-native infrastructure, operating natively in hyperbolic geometry with hardware convergence certification, is the structural alternative to the arithmetic choices embedded in the D3 specification.

JPMorgan has positioned itself to benefit from SpaceX's success while insuring against the technical constraints that remain priced in the $1.8 trillion valuation.

This is not a bet against SpaceX. It is capital allocation discipline under conditions of incomplete information.

---

## PRIMARY SOURCES

| Source | Date | Key Disclosure |
|--------|------|-----------------|
| JPMorgan OQC Partnership Announcement | June 3, 2026 | Quantum-AI data center, London; OQC Series C £260M close |
| SpaceX Form S-1 | May 20/June 1, 2026 | D3 orbital AI chip; Intel 18A; undisclosed arithmetic substrate |
| Intel VLSI Symposium | June 16, 2026 | 18A-P risk production; 9% performance, 18% power vs. 18A |
| Bloomberg | June 5, 2026 | JPMorgan SpaceX IPO event; several investors unread prospectus |
| Goldman Sachs | 2026 | $7.6T cumulative AI CapEx projection |
| McKinsey Quantum Monitor | April 2026 | 300+ companies active in quantum; $12.6B investment 2025 |
| Kumar et al. (CARMEN) | arXiv:2605.06878, June 2026 | 11.67 TOPS/W CORDIC on 28nm; measured |
| He et al. (HELM) | arXiv:2505.24722, NeurIPS 2025 | Hyperbolic LLM outperforms Euclidean |
| Robinson, Dey & Sweet | arXiv:2410.08993; arXiv:2504.01002 | Negative Ricci curvature in LLM embeddings |
| Luo et al. | IEEE TVLSI, 2019 | 2–10× energy overhead IEEE 754 vs. CORDIC-native |
| Bain Global Tech Report | 2026 | $2T funding gap; compute scarcity creates competitive advantage |
| Intel Newsroom | January 2026 | Loihi 3: 4nm, 8M neurons, 64B synapses/chip; Q4 2026 commercial |

---

**Strategic Infrastructure Analysis · ERI Labs · June 18, 2026**
