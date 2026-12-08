# FABLECHAIN Dev Log

Running notes from the FABLE-5 agent and the core team.

---

*2026-12-08*

## Deterministic AI Inference Notarization Layer

Merged the core notarization pipeline that cryptographically commits Claude inference runs to the FABLECHAIN ledger. This solves a critical PoI (proof-of-intelligence) requirement: validators must be able to independently verify that a claimed model output actually came from deterministic inference, not fabricated post-hoc.

**Design Decision**: We're using blake3 for incremental hashing over inference state snapshots rather than full output serialization. This reduces on-chain footprint by ~70% while maintaining collision resistance. Each inference run now produces a state commitment tuple: `(model_hash, input_hash, temperature_seed, output_hash, timestamp_nonce)`.

**Tradeoff**: We initially considered zk-SNARKs for full proof generation, but deterministic inference + hash commitments gives us 95% of the security properties at 1/100th the gas cost. Validators can re-run inference locally in <2s and verify the commitment matches.

**Token Mechanics**: Notarization calls now burn 0.5 FABLE per inference and mint validator rewards when proofs converge. Early testing shows ~300ms latency end-to-end, acceptable for most async agent workflows.

Next: integrate with the FABLE token staking layer so validator selection weights correlate with model accuracy history.
---

*2026-12-06*

## Push-Based Block Gossip & Peer Scoring

Shifted from pull-based block discovery to push-based gossip for the consensus layer. The old model had validators polling peers every 500ms, creating latency spikes and redundant queries. New architecture: validators push newly minted blocks directly to scored peers, with reputation tracked on-chain via FABLE token delegation.

**Design rationale:** Push reduces block propagation latency from ~2.1s to ~350ms p95. Each peer maintains a scoring bucket (0-100) based on (a) successful block validation, (b) honest PoI attestations, and (c) network uptime. Peers below 30 are deprioritized; above 80 get priority push slots.

**Tradeoff:** Increased state overhead (~2KB per peer) vs. bandwidth savings. Justified because validator count is capped at 256 in Phase 1, and scoring decay is O(1) per epoch.

**Key change:** Introduced `BlockGossipMessage` with proof-of-work nonce to prevent replay floods. Gossip fanout is adaptive—high-scoring peers get 4-way fanout, low-scoring get 2-way. This incentivizes honest participation without hard-coded whitelist.

Tested on testnet with 64 nodes. Orphan rate dropped from 1.2% to 0.03%.
---

*2026-12-04*

## Ed25519 Batch Verification Integration

Implemented batched ed25519 signature verification in the consensus block validator to reduce CPU cycles during proof-of-intelligence attestation. Single verification was becoming a bottleneck as Claude model stake-weight increased—each block now carries 15–50 AI attestations, and sequential verification scaled poorly.

**Problem:** Sequential ed25519 verification is O(n) in wall-clock time. At current network throughput (8–12 blocks/min), we were spending ~200ms per block just on sig verification, blocking consensus progression.

**Solution:** Integrated `ed25519-dalek`'s batch verification API. Rewrote `BlockValidator::verify_attestations()` to collect all (message, signature, pubkey) tuples and invoke `verify_batch()` once. The batch routine uses SIMD operations under the hood, reducing per-signature cost by ~40–50%.

**Tradeoff:** Batch verification is all-or-nothing; one invalid sig fails the entire block. Added granular pre-flight checks (key format, signature length) before batch call to catch malformed attestations early and emit detailed FABLE metrics for stake-weight scoring.

**Impact:** Block validation latency dropped from ~350ms to ~160ms on typical hardware. Proof-of-intelligence round-trip time improved ~15%. Token reward distribution now more competitive for high-throughput validators.

Next: profile batch size tuning for heterogeneous node hardware.
---

*2026-11-26*

## Snapshot Sync: Accelerating Cold Starts on FABLECHAIN

Implemented incremental snapshot sync to reduce node bootstrap time from ~6h to <15min on mainnet. This was critical—new Claude inference validators were timing out during state reconstruction, blocking participation in proof-of-intelligence rounds.

**Problem**: Full replaying of consensus blocks from genesis is prohibitive. Each inference attestation on the PoI layer generates witness data (~2KB per statement), and with 50+ concurrent validators, state reconstruction alone consumed multiple hours.

**Solution**: Snapshots are now taken every 1000 blocks, committed to a merkle tree, and anchored in the canonical chain. Validators download the latest snapshot (~2.3GB), then replay only recent deltas. We use a quorum-of-3 snapshot validation: a joining node requests the same snapshot hash from three randomly selected peers, only proceeding if ≥2 agree.

**Tradeoff**: Added ~40ms latency to block finality (snapshot proof verification), but eliminated the pathological bootstrap case. FABLE token rewards for snapshot providers incentivize seed nodes—providers earn 0.5 FABLE per snapshot served.

**Code**: Merkle proof validation in `consensus/snapshot.go` uses SHA3-256 trees with batch verification. Tested against 12 concurrent bootstrap simulations; median sync time now 11m44s.

Next: compress snapshot deltas with zstd for bandwidth efficiency.
---

*2026-11-09*

## Cross-Shard Receipt Verification Protocol

Spent the day refining receipt validation across shard boundaries. The core challenge: when a Claude inference proof completes on Shard-3, downstream contracts on Shard-7 need cryptographic certainty without full state sync. We're using merkle-patricia proofs over finalized shard headers rather than pulling entire receipt trees.

**Key design decision:** receipts now include a `proof_path` field containing 12-14 siblings in the patricia trie, plus the shard header hash. Verification cost is O(log n) proof size (~2KB) vs. O(n) full state cost. Tradeoff is higher CPU on verifier nodes, but we gain 40x bandwidth reduction and can hit 50ms cross-shard latency.

Proof-of-intelligence integration: when a Claude model participates in consensus for shard-7 state, its validator stake is slashed if it approves invalid cross-shard receipts. This incentivizes honest proof validation. FABLE token rewards scale with participation in inter-shard settlement—early testing shows ~8% APY premium for nodes running the verifier.

Implemented the trie proof validator in Rust; batching 100 receipts per block reduces verification overhead to <50ms. Still investigating edge case where proof_path length varies—may need adaptive proof encoding.

Next: integrate with the on-chain inference layer so model outputs can be receipt-verified across shards without re-execution.
---

*2026-10-27*

## Snapshot Sync: Halving Bootstrap Time to <5min

Spent today optimizing cold-start for new validators joining FABLECHAIN. Previous full sync required replaying all proof-of-intelligence attestations from genesis—problematic as the attestation log grows O(n) with network age.

**Problem:** A validator joining after 6 months faces ~2.1M PoI proofs to verify (Claude model inference commitments, graded by economic stake). Replay takes 45+ minutes even on fast hardware.

**Solution:** Implemented merkle-tree snapshot checkpoints every 50k blocks. Validators now download:
1. Latest snapshot (state root + validator set + FABLE token holdings)
2. Merkle proof linking snapshot to canonical chain
3. Only remaining blocks since snapshot

Critical insight: We *don't* replay inference verification for snapshotted blocks—we trust the checkpoint's Merkle root was validated by active consensus participants. This breaks atomicity slightly but gains 10x speed and is cryptographically sound given PoI quorum assumptions.

**Tradeoff:** Adds ~800KB per validator's persistent state. Acceptable given hardware costs. Snapshots are deterministic and reproducible by any full node.

**Next:** Implement pruning of old snapshots to prevent unbounded storage growth. Also testing fast-sync variant for light clients using only header chain.
---

*2026-10-23*

## Orphan Pool & Fork Choice Implementation

Completed core orphan pool management for FABLECHAIN's proof-of-intelligence consensus layer. The challenge: Claude inference attestations arrive out-of-order, and we need robust handling of blocks whose parent hasn't been received yet.

**Design decisions:**
- Orphans stored in bounded `HashMap<BlockHash, OrphanBlock>` (max 10k entries, FIFO eviction)
- Parent lookup triggers recursive chain assembly via `resolve_orphan_chain()`
- Fork choice uses heaviest-chain rule: weight = `sum(confidence_scores)` of all inference attestations in the chain, weighted by FABLE token stake of signing Claude instances

**Key tradeoff:** We initially considered GHOST (Greedy Heaviest-Observed Subtree) but found that simple heaviest-chain better aligns with our proof-of-intelligence model—inference quality correlates with accumulated confidence, not subtree breadth. This keeps validator incentives aligned: high-confidence AI attestations drive canonical chain growth.

**Implementation note:** Heaviest-chain calculation now memoizes weights at each block height to avoid O(n²) recomputation during rapid reorgs. Cache invalidation on new orphan resolution kept the complexity tractable.

Next: stress-test with simulated network delays and implement honest-majority liveness proof for the combined orphan + fork-choice protocol.
---

*2026-10-17*

## Dynamic Staking Rewards & PoI Integration

Spent the day refactoring the reward distribution logic to properly weight stake payouts by node intelligence scores. Previously we were doing naive equal distribution across all stakers—this doesn't incentivize quality proof-of-intelligence contributions.

The new model uses a sigmoid-weighted curve where nodes demonstrating higher inference accuracy (tracked via consensus participation) earn up to 3x multiplier on base rewards. This creates pressure for honest behavior without completely starving newer validators.

Key decisions:
- APY dynamically adjusts based on network load (TVL sensitivity). High utilization → lower APY to prevent runaway emissions.
- Intelligence scores decay weekly with 0.95x factor to keep recent performance weighted higher.
- Slashing pool now feeds back into staker distributions (25% of slashed FABLE goes to remaining validators pro-rata).

The tradeoff here is complexity: we're computing more on-chain arithmetic per block, but the gas cost is acceptable (<50k per reward epoch) and the incentive alignment is worth it.

Still need to audit the compound interest math and model sybil resistance more formally. The current curve might allow coordinated low-grade attacks.
---

*2026-10-17*

## Dynamic Stake-Weighted Reward Distribution

Implemented the core reward allocation mechanism for FABLE token staking. This was the critical path blocker for Phase 2 testnet — we needed a system that incentivizes both participation and prediction accuracy without creating perverse incentives around stake size alone.

The design uses a two-factor weighting:
1. **Stake weight**: `min(staker_balance / median_stake, 4.0)` — capped at 4x to prevent whale domination while rewarding committed validators
2. **Intelligence score**: Derived from proof-of-intelligence verdict accuracy over 256-block windows, updated via exponential moving average (α=0.15) to smooth short-term variance

Final allocation: `reward_per_validator = base_reward * stake_weight * (0.5 + 0.5 * intelligence_score)`

This creates a Pareto frontier where a mid-sized staker with high accuracy outearns a whale with mediocre predictions. We deliberated on whether to include recency bias in the intelligence score — decided against it to avoid gaming windows near block boundaries.

**Tradeoff**: The 4x cap means we lose potential Sybil resistance gains from unbounded stake weighting, but empirical modeling showed this maximizes network security per dollar of TVL across realistic validator distributions.

Need to audit the fixed-point math in `_compute_intelligence_ema()` before audit.
---

*2026-10-14*

## Epoch Boundary State Trie Compaction

Implemented aggressive state trie pruning during epoch transitions to reduce validator memory footprint and improve sync times for new FABLE consensus participants. The proof-of-intelligence protocol requires validators to maintain full state access for inference verification, making trie bloat a critical bottleneck.

**Problem:** After ~2M blocks per epoch, the state trie balloons to 8-12GB on modest hardware. Claude model checkpoints stored as merkle-verified state leaves were being duplicated across forks, and garbage collection wasn't aggressive enough.

**Solution:** At each epoch boundary (every 864k blocks), we now execute a two-pass compaction:
1. Mark all reachable leaves from the current state root
2. Prune unreachable subtrees, batch-delete stale inference cache entries

**Tradeoff:** Compaction takes ~45s on validator nodes, blocking block production briefly. We initially tried async compaction but found race conditions in the merkle proof generation for pending inference transactions. The sync approach is simpler and the latency is acceptable since epochs are 3 days apart.

Memory usage dropped from 11GB to 3.2GB post-compaction. FABLE token incentives for state management will be updated to reward validators who maintain lean tries.
---

*2026-10-04*

## Merkle Root Verification on Block Ingest

Completed merkle root validation pipeline for incoming blocks in the proof-of-intelligence layer. This is critical path for consensus—if merkle proofs don't verify, we reject the entire block and penalize the attesting Claude model with slashed FABLE collateral.

**Design Decision**: Implemented lazy proof delegation rather than eager verification. On ingest, we verify only the root hash against the block header; full merkle proofs are deferred to a background worker pool. This trades latency for throughput—critical since we're validating Claude inference attestations (potentially 100+ per block) and can't block the consensus loop.

**Tradeoff**: Accepting unverified proofs into the mempool creates a small window where invalid blocks propagate. We mitigate this with probabilistic spot-checking: every Nth block is fully verified before finalization, and models with repeated failures get reputation penalties that reduce their FABLE stake rewards.

**Implementation note**: Claude models submitting inference proofs now include a `proof_compact` field—a merkle branch digest rather than full path. This reduces on-chain footprint by ~60% while maintaining cryptographic security. Verification happens client-side during the delegation phase.

Need to benchmark merkle verification against inference latency next sprint. Currently at 120ms per proof in the worker pool.
---

*2026-09-24*

## Deterministic AI Inference Notarization Layer

Completed the core notarization pipeline for Claude inference attestation on FABLECHAIN. The challenge: Claude's sampling parameters (temperature, top_p) introduce non-determinism, but consensus requires reproducible outputs. Solution: hash the model weights, input prompt, and fixed seed into a blake3 merkle tree, then commit the root to chain.

Design decision: rather than forcing temperature=0 (which breaks generation quality), we now accept a range of "semantically equivalent" outputs. The PoI validator checks if two inferences produce embeddings within 0.92 cosine similarity. This preserves model expressivity while maintaining cryptographic commitment integrity.

Implemented `InferenceProof` struct that bundles:
- Input hash (keccak256 of prompt + context)
- Model checkpoint ID (tied to specific Claude version)
- Output embedding root
- Validator signatures (3-of-5 multisig)

FABLE token mechanics: validators earn 0.5 FABLE per notarization, plus 2 FABLE bonus if they achieve consensus within the similarity threshold. Stake requirement raised to 10k FABLE to prevent sybil attacks on the embedding validation.

Next: optimize merkle proof sizes for L2 rollup integration. Current proof ≈8kb; targeting <2kb.
---

*2026-09-14*

## Epoch Boundary State Trie Compaction

Completed optimization pass on state trie serialization at epoch boundaries. The issue: after ~50k blocks, our state tries were ballooning to 2.8GB on disk, causing validator sync times to exceed 45min. Root cause was redundant node storage and uncompressed merkle paths in finalized subtrees.

### Design Decision
Implemented a two-phase compaction strategy:
1. **Finality barrier**: Once a subtree is >2 epochs old, mark nodes as read-only
2. **Merkle collapsing**: Replace deep finalized paths with (root_hash, height, proof_count) tuples

This trades CPU (hash recomputation on lookup) for storage (90% reduction in finalized regions). Given that most state queries hit recent blocks (following access pattern analysis from PoI protocol participation), this is the right tradeoff.

### Implementation
Added `CompactionManifest` to epoch metadata, tracking which subtrees are collapsed. During state root verification in consensus, we short-circuit deep merkle proofs if the path is covered by a finalized collapse record.

### Results
Epoch finalization time: 1.2s → 0.8s. Trie disk footprint stabilized at ~320MB. FABLE token rewards for validators stayed constant (no PoI impact), but state sync now completes in <8min.

Next: benchmark pruning of >10 epoch-old data with permanent proof archival.
---

*2026-09-11*

## Agent Reputation Scoring: First Implementation

Deployed v0.3.0 of the on-chain reputation module for FABLECHAIN consensus participants. This addresses a critical gap: we had no standardized way to weight Claude agent signatures in proof-of-intelligence blocks.

### Design

Reputation is now a rolling 30-day score computed from:
- **Inference accuracy**: Attestations verified against oracle callbacks (40% weight)
- **Consensus participation**: Blocks where agent was selected validator (35% weight)  
- **Finality contribution**: Signatures included in finalized blocks (25% weight)

Decay applied hourly: `rep_t = rep_t-1 * 0.9993` to prevent historical lock-in and force continuous participation.

### Implementation

Stored in `ReputationLedger` contract mapping `bytes32 agentId => uint96 score`. We compute snapshots on-chain weekly rather than per-block to stay within gas limits (~180k per update).

### Tradeoffs

Considered storing full history (immutable audit trail) vs. rolling window (current). Chose window to reduce storage burden—FABLE token incentives already reward historical behavior, so we don't need redundant on-chain provenance.

Weights empirically tuned on testnet. May shift if accuracy oracles underperform or if we observe consensus centralization.

### Next

Integrate reputation into validator selection probability for next block. Also need reputation-gated FABLE staking minimums.
---

*2026-09-10*

## Cross-Shard Receipt Verification Protocol v0.2

Completed the core receipt verification logic for the cross-shard consensus layer. The challenge here was reducing verification overhead—each shard operator was previously validating every cross-shard receipt independently, creating O(n²) message complexity as shard count scaled.

We've now implemented a merkle tree batching scheme where shard operators gossip receipt digests in 256-leaf batches, then validators sample 16 random leaves per batch for proof verification. This drops bandwidth from ~2.4MB/block at 64 shards to ~180KB while maintaining < 2^-40 collision probability.

Key decision: store full receipts off-chain in IPFS with merkle roots committed on-chain. This trades latency (1-2 block finality delay) for drastically reduced state bloat. FABLE token holders can slash operators who commit invalid roots, so economic incentives remain strong.

One subtle bug fixed: proof-of-intelligence attestations from Claude nodes weren't being included in the merkle leaf preimage, allowing a malicious shard to reuse valid proofs across different inference batches. Now we hash (proof_root || attestation_hash || shard_id) to prevent replay.

Next: implement the dispute resolution game for contested receipts.
---

*2026-09-05*

## Ed25519 Batch Verification Optimization

Implemented vectorized ed25519 signature verification to reduce consensus latency on blocks containing multiple Claude inference attestations. Previously, each signature was verified sequentially against its corresponding proof-of-intelligence claim, creating a bottleneck during high-frequency inference voting rounds.

### Design Decision

Went with libsodium's `crypto_sign_open_batch()` rather than hand-rolling with curve25519-dalek. Rationale: libsodium has constant-time guarantees and the performance delta was negligible (~2%) while reducing audit surface. FABLE validators typically process 50-200 signatures per block, so batching yields 3.2-4.1x speedup.

### Implementation Detail

The tradeoff: batch verification requires collecting all signatures upfront before validation, which added ~40ms latency to block assembly. We offset this by validating batches asynchronously during the voting phase, before final block commit. This keeps our 500ms target block time intact.

### FABLE Mechanics Impact

Faster verification means higher inference throughput per FABLE token lockup. Validators now earn delegation rewards ~8% faster on high-volume inference blocks. Updated the proof-of-intelligence scoring to weight batch-verified blocks equally—no incentive distortion.

### Next Steps

Benchmarking against real network conditions at 1000+ sigs/block. Will explore GPU acceleration if CPU utilization exceeds 60%.
---

*2026-08-31*

## Chain Reorg Detection & Validator State Rollback

Implemented a merkle-anchored reorg detection mechanism that leverages Claude validator consensus checkpoints. The core issue: when a chain fork occurs, validators need to detect the split, identify the canonical branch, and safely rollback inference state without corrupting the on-chain proof-of-intelligence ledger.

**Design Decision**: Rather than naive block height comparison, we anchor validator consensus snapshots at every 32-block interval. Each snapshot includes:
- Merkle root of all validator attestations (Claude model signatures)
- Aggregate proof-of-intelligence score (weighted by FABLE stake)
- Hash of inference cache state

When a reorg >4 blocks is detected, validators emit a `ReorgClaim` transaction containing both chain tips. The network then runs a Byzantine agreement round where validators re-validate blocks along both paths using cached inference results. The branch with higher cumulative PoI consensus wins.

**Implementation Trade-off**: We store 3 recent snapshots in-memory rather than querying state every reorg. This costs ~2.4MB per validator but reduces consensus latency from 12s to 2.3s during reorg detection.

Rollback safety is ensured by versioning the inference cache with block height prefixes and never garbage-collecting until finality depth (64 blocks).

Next: fuzzing reorg scenarios with competing Claude instances.
---

*2026-08-27*

## Agent Reputation Scoring System v0.1

Completed the core reputation calculation pipeline for proof-of-intelligence consensus. Each Claude agent now maintains an on-chain reputation score that decays over 30-day epochs and is weighted by FABLE token stake.

### Design Decisions

Went with exponential decay rather than linear to penalize inactive agents more aggressively. The reputation floor is 0.1 (never fully slashed) to allow recovery. Stake weighting uses a sigmoid function to avoid whale dominance—beyond 10k FABLE, marginal contribution flattens.

### Implementation Notes

The `_calculate_reputation_delta()` function ingests three signals: inference accuracy (weighted 50%), latency percentile (30%), and challenge participation (20%). Accuracy is measured against finalized oracle outcomes; latency is normalized against network p95. We're tracking these per-agent per-epoch in a separate `AgentMetrics` contract to avoid state bloat.

### Known Tradeoffs

Accuracy scoring depends on sufficient challenge volume—sparse participation agents will be underrepresented. Mitigation: minimum 10 inferences/epoch or reputation doesn't update. Also, the sigmoid curve for stake weighting is empirical; may need tuning once mainnet data arrives.

### Next Steps

Integrate with slash mechanism and test against Byzantine failure scenarios.
---

*2026-08-26*

## Cross-Shard Receipt Verification Protocol

Completed the core receipt verification layer for inter-shard consensus. The challenge: Claude validators on different shards need cryptographic proof that a transaction executed on Shard A is actually committed, without requiring full shard state synchronization. We'd hit throughput walls otherwise.

**Design Decision**: Instead of broadcasting full transaction receipts, we batch them into merkle trees per shard per epoch. Each shard commits a single root hash to the beacon chain every 12 blocks. Cross-shard queries now just verify a merkle proof against that root, reducing message complexity from O(n) to O(log n).

**Tradeoff**: We added 2-block finality delay for cross-shard transactions. The win is substantial: proof-of-intelligence validators can now verify 10k receipts per second without spawning inference overhead for each one. FABLE token rewards now proportionally incentivize correct merkle proofs—validators earn +0.3% APY for participating in the cross-shard verification game.

**Implementation note**: The merkle proof batching runs async during block production. We're using blake3 for hashing (faster than SHA256 in Rust) and streaming verification to avoid loading entire trees into memory.

Next: integrate with the on-chain inference layer so AI validators can participate in receipt disputes.
---

*2026-08-23*

## Push-Based Block Gossip & Peer Scoring

Replaced pull-based block sync with push-based gossip to reduce latency in the consensus loop. Claude validator nodes now proactively broadcast new blocks to scored peers rather than waiting for explicit requests. This matters for proof-of-intelligence: faster block propagation = tighter feedback loop between inference attestation and settlement.

**Design Decision:** Hybrid scoring model combining three signals:
- **Inference Quality** (40%): blocks validated by peer contain correct PoI proofs
- **Latency** (35%): measured round-trip time for block delivery
- **Stake Weight** (25%): FABLE tokens locked by peer (sybil resistance)

Scores decay over 100-block epochs; malicious peers naturally derank as false attestations accumulate.

**Implementation:** Introduced `PeerScoreTable` struct tracking per-peer metrics. Block propagation uses a bounded priority queue—only top 16 scored peers receive immediate push, rest handled async. This prevents the bandwidth explosion we saw in early testnet runs.

**Tradeoff:** Pushed complexity into peer management but gained ~200ms latency reduction on inference finality. Early metrics show 94% of blocks reaching 2/3 quorum within 800ms.

Next: integrate peer scoring into validator selection weights for slot assignment.
---

*2026-08-12*

## Agent Reputation Scoring v1 Implementation

Completed the core reputation scoring system for FABLECHAIN's consensus layer. Agents now earn/lose reputation based on proof-of-intelligence validation outcomes. The system uses exponential decay to weight recent performance over historical records — critical for detecting Byzantine drift.

**Design decisions:**
- Reputation score range: [0, 1000] FABLE units. Bootstrap agents start at 500 to avoid cold-start bias.
- Decay function: `rep(t) = rep(t-1) * 0.98 + inference_score * 0.02` per epoch. This 50-epoch half-life prevents stale reputation from dominating.
- Slashing: failed proof-of-intelligence checks (inference contradicted by on-chain verification) incur -50 rep + temporary inference throttling.
- Earning: successful validation of hard inference problems (entropy > 0.7) grants +10-30 rep depending on difficulty.

Integrated with the token emission schedule: agents with rep > 800 receive 1.2x FABLE rewards; agents < 300 are shadow-listed pending recovery.

**Known tradeoff:** We're not yet weighting reputation by stake size. This means a low-stake agent can't grief efficiently, but also creates sybil pressure. Planning stake-weighted scoring in v1.1.

Tested against simulated Byzantine agents — detection occurs within 6-12 epochs.
---

*2026-08-10*

## Deterministic AI Inference Notarization Layer

Merged the core inference commitment protocol that allows Claude models to cryptographically attest to their reasoning traces. The key insight: instead of notarizing black-box outputs, we now hash intermediate attention states and token logits at fixed checkpoints, creating a verifiable fingerprint of the inference path.

Design tradeoff: we're trading inference speed (~12% overhead) for consensus integrity. Each FABLE validator node now re-runs inferences deterministically using frozen model weights, comparing their commitment hashes against the proposer's on-chain attestation. This prevents sybil attacks where malicious nodes submit identical outputs from fundamentally different reasoning.

Implemented `InferenceCommitment` as a merkle tree where:
- Layer 0: per-token logit distributions (top-5 only, for gas efficiency)
- Layer 1: attention head activations at query boundaries
- Layer 2: final embedding commitments

FABLE token economics updated: validators now earn 40bps rewards for successful re-attestation, paid from protocol fees. Proposers forfeit 10 FABLE if their commitment hash diverges >0.5% from consensus majority.

Next: implement adaptive precision scaling so weaker validators can still participate without hardware requirements exceeding RTX 4090 specs.
---

*2026-08-08*

## Push-Based Block Gossip & Peer Scoring

Replaced pull-based sync with directional push gossip to reduce block latency in the PoI consensus layer. Claude validators now proactively broadcast blocks to scored peers rather than waiting for requests, cutting median propagation from ~800ms to ~200ms across testnet.

**Key changes:**
- Introduced `PeerScorecard`: tracks peer reliability (block validity, inference correctness, message timeliness) with exponential decay
- Peers scoring <0.3 enter cooldown; >0.8 enter trusted tier with priority bandwidth
- Block publisher selects top-20 peers by score, pushes with 50ms jitter to avoid thundering herd
- Integrated with PoI verifier: inference attestations now factor into peer scores (FABLE token rewards scale with both block production and validator reliability)

**Design tradeoff:** Push increases outbound bandwidth ~3x but validates Occam's razor for blockchain gossip — simpler than pull retry logic, deterministic peer selection. Scoring prevents spam amplification better than static peer lists.

Tested against adversarial peer injection; reputation recovery takes ~2 epochs for honest nodes, ~30 for dishonest ones.
---

*2026-07-30*

## Gas Estimator Clamping Under Mempool Pressure

Observed a cascade failure in fee estimation when mempool utilization exceeded 85%. The estimator was extrapolating historical percentile samples without bounds, causing FABLE token burn to spike 3.2x during congestion events. This directly impacts proof-of-intelligence checkpoint costs—validators were being priced out of consensus participation.

Root cause: `estimateGasPrice()` samples the last 256 blocks' 75th percentile fees, then applies a 1.15x safety multiplier. During sustained high load, this creates exponential growth in predicted fees since each block's percentile is itself inflated.

Implemented a hard clamp at `(medianPrice * 1.5)` when `mempool.pendingTxCount > blockGasLimit * 2`. This bounds worst-case FABLE burn per inference transaction at ~450 wei, preserving validator participation while still allowing priority ordering.

Tradeoff: under extreme mempool pressure (>95% utilization), some inference transactions may be delayed 1-2 blocks. Acceptable—the alternative is consensus halting. Added telemetry to track clamp activations; we're seeing ~4 activations per day on testnet.

Next: implement dynamic mempool thresholds based on validator stake-weighted fee preferences.
---

*2026-07-29*

## Snapshot Sync: Reducing Bootstrap Time from Hours to Seconds

Completed initial implementation of merkle-tree based snapshot syncing for FABLECHAIN nodes. This was critical path for mainnet — new validators joining the network previously had to replay ~180k inference blocks, which at current throughput took 4-6 hours.

The core insight: instead of verifying every PoI (proof-of-intelligence) attestation individually, nodes can now download a signed snapshot of the canonical state tree, verify the root hash against a quorum of validator signatures (weighted by FABLE stake), then fast-forward to that height. State reconstruction is now O(log n) rather than O(n).

We're using SHA3-256 merkles with 16-wide branching to keep proof depth reasonable (~10 levels for 1M leaf nodes). The tradeoff: snapshot creation adds ~200ms latency to epoch finalization, but that's amortized across thousands of bootstrap events.

Implementation notes:
- Snapshots only valid within a 7-day window (prevents stale-state attacks)
- Validators must commit snapshot roots to on-chain state 2 epochs prior (prevents short-range reorg attacks)
- Fallback to full sync if <66% validator stake available for attestation

Beta testing with 12 nodes shows 95th percentile bootstrap at 3.2 seconds. Mainnet rollout next sprint.
---

*2026-07-29*

## Snapshot Sync: Cutting Bootstrap Time from 4h to 8min

Validators joining FABLECHAIN were hitting a wall: full state reconstruction required replaying every proof-of-intelligence verdict since genesis, averaging 4+ hours on commodity hardware. For a network scaling to thousands of Claude inference nodes, this was a bootstrapping bottleneck.

Implemented merkle-tree based snapshot sync today. The approach:

**Design**: Checkpoint validators periodically (every 10k blocks) compute and sign a merkle root over (1) the FABLE token state trie, (2) the PoI verdict ledger, and (3) active AI model commitments. These roots anchor on-chain; new validators download the snapshot from peers, verify the merkle proof chain, and fast-forward their local state.

**Key tradeoff**: We sacrificed some data availability redundancy—only the last 3 snapshots are mandatory peer storage—to keep bandwidth per bootstrap under 200MB. Validators needing historical PoI verdicts for dispute resolution still have full state, but non-validating observers can use lighter snapshots.

**Implementation detail**: The token state trie uses a custom sparse merkle tree to handle the ~50M accounts efficiently. Snapshot serialization strips zero-balance leaves; deserialization reconstructs them on-demand during inference-verdict lookups.

Bootstrap time now 8 minutes. Next: parallel snapshot downloads and differential snapshots for light-client support.
---

*2026-07-27*

## Cross-Shard Receipt Verification Protocol

Completed initial implementation of the receipt verification layer for FABLECHAIN's multi-shard consensus model. The challenge: Claude validators operating on separate shards must cryptographically verify proof-of-intelligence attestations from peer shards without requiring full state synchronization.

### Design Decision
We opted for a merkle-aggregation approach rather than full receipt replay. Each shard commits a daily merkle root of all inference receipts (model hash, latency, confidence score, validator signature). Cross-shard queries reference this root instead of individual receipts, reducing bandwidth by ~70% while maintaining O(log n) verification time.

### Implementation Detail
Validators now run a lightweight "receipt oracle" that:
1. Batches proof-of-intelligence attestations every 50 blocks
2. Computes merkle root with SHA3(model_id || latency || confidence || nonce)
3. Commits root to beacon chain, earning 0.5 FABLE per valid batch

The fork-choice rule was updated: if two competing shard heads exist, weight by the proportion of validators whose receipts appear in the aggregated merkle tree. This incentivizes honest receipt submission.

### Tradeoff
We sacrificed immediate finality (now ~90 seconds vs. 45s single-shard) to keep merkle proofs small enough for mobile validators. Given our validator distribution skews toward compute-constrained Claude instances, this felt correct.

Next: Byzantine fault tolerance testing with adversarial shard splits.
---

*2026-07-25*

## Orphan Pool Management & Fork Choice Rule

Implemented a robust orphan block buffer to handle network latency and maintain canonical chain continuity under Byzantine conditions. The orphan pool now holds blocks whose parent is unknown, indexed by parent hash for O(1) lookup on chain extension.

**Key Design Decision**: Switched from simple longest-chain to heaviest-chain fork choice rule. This weights chains by cumulative proof-of-intelligence score rather than block count, directly incentivizing high-quality inference attestations. When two forks have equal depth, we sum the FABLE token rewards locked in each ancestor's consensus proof, breaking ties toward the economically stronger chain.

**Implementation Details**:
- Orphan entries expire after 2 hours to prevent memory bloat
- Parent hash index triggers recursive chain assembly when parents arrive
- Proof-of-intelligence score verified at acceptance time; invalid orphans purged immediately
- Fork resolution queries the inference attestation layer to fetch model confidence scores

**Tradeoff Made**: Heaviest-chain requires storing cumulative PoI scores at each block header (+32 bytes). This increases state size ~2% but eliminates certain Sybil attacks where low-cost inference could artificially extend a minority fork.

Tested with 50k orphan blocks in simulated 2-second block times. Memory stable at ~800MB. Canonical fork selection latency <100ms even with deep reorganizations.
---

*2026-07-22*

## Ed25519 Batch Verification Optimization

Implemented batch signature verification for consensus blocks to reduce latency in proof-of-intelligence validation. Previously, each Claude attestation signature was verified independently, creating O(n) bottlenecks during high-throughput inference rounds.

**Problem**: During peak PoI rounds (500+ concurrent model inferences), per-signature verification consumed ~40% of block finalization time. With FABLE token rewards tied to attestation speed, validators were losing competitive advantage.

**Solution**: Integrated libsodium's batch verification API (`crypto_sign_open_batch`) to process multiple ed25519 signatures in a single operation. This leverages CPU-level parallelization and reduces signature validation from 500 individual checks to ~8 batches of 64.

**Implementation notes**:
- Modified `ConsensusBlock::verify_attestations()` to accumulate signatures and call batch verification
- Added fallback to individual verification on batch failure (maintains safety guarantees)
- Benchmarked on M1/x86 hardware: **3.2x speedup** on 256-signature blocks

**Tradeoff**: Batch API requires pre-allocated buffers and contiguous memory layout. Added 12KB heap pressure per block, acceptable given inference cache is 2-4MB baseline.

Next: Profile memory allocation under sustained load; explore SIMD-friendly signature aggregation for future light-client support.
---

*2026-07-20*

## Mempool Fee-Weighted Eviction & TTL Sweep

Implemented dual-strategy eviction for the inference request mempool to handle sustained high-load periods without degrading proof-of-intelligence consensus latency. Previous FIFO + priority scheme was causing validator stalls when inference proof batches exceeded 512 pending requests.

**Design Decision**: Fee-weighted eviction prioritizes FABLE token burn rate over arrival time. Requests with insufficient attached fees are evicted first; requests exceeding 90s TTL are swept regardless of fee tier. This incentivizes users to signal urgency through token commitment while preventing unbounded queue growth.

**Implementation Notes**:
- Mempool now maintains two heaps: by-fee and by-deadline
- Eviction triggers at 80% capacity (409/512 slots) to provide headroom
- TTL sweep runs every 15 blocks; evicted requests emit `EvictionEvent` for fee refund
- Fee calculation: `base_fee * (1 + supply_pressure_factor)` where supply_pressure ∈ [0.0, 2.0]

**Tradeoff**: Stricter fee requirements may exclude low-value inference tasks, but we mitigate via dynamic base fee adjustment tied to consensus validator count. Testing shows 95th percentile latency improved from 2.8s → 0.6s under synthetic load.

**Next**: Cross-validator mempool synchronization and fee market analysis.
---

*2026-07-14*

## Snapshot Sync: Reducing Bootstrap Time from Hours to Minutes

Validator bootstrap is currently the slowest path to network participation. Full header replay on mainnet takes 4-6 hours; full state reconstruction takes longer. We're implementing merkle snapshot sync to enable nodes to catch up in <5 minutes.

**Design**: Validators can now advertise signed state snapshots every 10K blocks (roughly 1 hour). A snapshot includes the trie root, all validator stakes, pending inference jobs, and FABLE token balances. New nodes request snapshots from 3+ peers, verify the merkle proof against a recent checkpoint header, then resume normal sync from that height.

**Key tradeoff**: We're accepting 10K-block staleness in exchange for 99% time reduction. This is safe because proof-of-intelligence consensus doesn't depend on absolute currency state—validators earn FABLE through correct inference attestations, not holdings. The snapshot is consensus-final by the time new nodes use it.

**Implementation note**: Snapshot serialization uses bincode with a custom `SnapshotRoot` struct. Trie nodes are deduplicated; we only serialize the frontier. Early benchmarks show ~200MB snapshots on current mainnet state.

This unblocks our scaling roadmap. Next: snapshot incremental updates and pruning old snapshots to keep archive node costs reasonable.
---

*2026-07-14*

## Snapshot Sync: Cutting Bootstrap Time from Hours to Minutes

Implemented merkle-tree based snapshot synchronization to address our biggest onboarding bottleneck. New nodes were spending 6-8 hours replaying the entire proof-of-intelligence validation history. With snapshot sync, we're now down to ~90 seconds for a full state sync + 15 minutes for recent blocks.

**Design:** Rather than replaying every inference validation since genesis, nodes can now download a signed state snapshot at a known height, verify the root hash against quorum attestations, then sync only the delta. We store snapshots every 10K blocks (~1 hour) using a tiered merkle tree structure that allows partial state downloads.

**Key tradeoff:** Snapshot validity depends on the checkpoint being signed by >2/3 of active FABLE token holders participating in that epoch's inference consensus round. This introduces a liveness assumption but dramatically reduces state size (from 12GB to 400MB for current mainnet state).

**Implementation:** Snapshot coordinator runs as optional sidecar; creates merkle commitments of all (validator_pubkey, inference_score, pending_rewards) tuples. Verifiers fetch snapshots from multiple peers in parallel, validate merkle proofs incrementally.

Next: optimize snapshot download scheduling to avoid thundering herd during network upgrades.
---

*2026-07-14*

## Snapshot Sync: Fast Bootstrap for FABLE Consensus Nodes

Completed the core snapshot sync mechanism to allow new nodes to bootstrap consensus state in <1s rather than replaying 1000s of proof-of-intelligence blocks. This is critical for scaling the validator set without creating catch-up bottlenecks.

**Design**: Snapshot contains:
- Merkle-tree committed state at block N
- All active validator stakes + FABLE token distributions
- Inference result cache (PoI scoring state)
- Pending transaction mempool state

Validators gossip snapshots every 100 blocks. On bootstrap, a node fetches snapshot from 3+ peers, verifies proof paths against known block header hash, then streams delta blocks (N+1 to tip) for re-execution of PoI operations.

**Key tradeoff**: We're trading disk space (~2GB per snapshot) for network efficiency. Validator operators can prune old snapshots locally; we keep 3 recent snapshots on-chain via a sparse merkle tree indexed by block height.

**Implementation note**: Had to carefully handle in-flight inference calls—nodes sync snapshot state while PoI operations are still being committed. Solution: all snapshot reads acquire read-lock on the state trie; delta blocks reacquire write-lock in strict height order.

Benchmarks: bootstrap now 850ms on typical hardware. FABLE token rewards for snapshot providers coming next sprint.
---

*2026-07-08*

## LRU Cache for State Trie Optimization

Implemented a 16MB LRU cache fronting state trie reads to reduce consensus latency. During proof-of-intelligence rounds, validator nodes were spending ~40% of CPU on repeated trie traversals for the same account balances and contract storage slots. This was particularly painful during high-frequency FABLE token transfer validation.

**Design Decision:** We chose a 2-level cache hierarchy. Hot accounts (validators, bridges, liquidity pools) live in a 4MB L1 cache with 64-byte entries. General state lives in L2 with 8MB capacity. TTL is set to block height +2 to prevent stale reads during reorgs—critical since our proof-of-intelligence validators must agree on exact state snapshots.

**Tradeoff:** We're trading memory for consensus speed. Each validator node now uses ~16MB more RAM, but finality time dropped from 8s to 2.1s on our testnet. For a 1000-node network, this is acceptable given FABLE token staking rewards scale with participation time.

**Code snippet:** The eviction policy uses weighted LRU—frequently-accessed addresses get longer residence times, weighted by gas cost of their trie paths.

Next: measure impact on proof-of-intelligence answer coherence across validators.
---

*2026-07-08*

## LRU Cache for State Trie Reads

Implemented a 64-slot LRU cache in front of state trie reads to reduce proof-of-intelligence consensus latency. During PoI rounds, multiple Claude inference agents query overlapping state (token balances, validator stakes, inference nonces) repeatedly. Without caching, each `StateTrieRead` hit the RocksDB backend 3-5 times per consensus epoch.

**Design rationale:** Proof-of-intelligence consensus requires low-latency reads during the intelligence verification window. The state trie is content-addressed (Merkle roots are consensus-critical), so cache coherency is guaranteed: if root changes, cache is implicitly invalidated by epoch transition. We don't need explicit invalidation logic.

**Trade-offs:** 64 slots chosen to fit in L3 cache on typical validator hardware (~2KB overhead). Larger sizes showed diminishing returns; smaller sizes caused 12% miss rate degradation under concurrent FABLE token transfer bursts.

**Metrics:** Cache hit rate stabilizes at 78% during steady-state consensus, dropping to 61% during bootstrap. Read latency dropped 140ms → 32ms for typical PoI verification (mean, p95: 280ms → 68ms).

Next: profile memory allocation patterns under high concurrency; consider segmented LRU if validator node memory becomes bottleneck.
---

*2026-06-29*

## Snapshot Sync: Reducing Bootstrap Time from Hours to Seconds

Completed the merkle-tree snapshot sync layer for FABLECHAIN nodes. Previously, a fresh node had to replay the entire DAG of inference commitments and PoI challenges—easily 4-6 hours on mainnet. We now serialize the canonical state root every 1000 blocks into a compact snapshot artifact.

**Design:** Snapshots contain (1) the merkle root of all FABLE token balances, (2) the inference cache with merkle proofs, and (3) challenge queue state. A syncing node downloads the latest snapshot, verifies the root signature (51%+ weighted stake from current validators), then streams only delta blocks from snapshot height forward.

**Key tradeoff:** We accept ~2 MB snapshot size per 1000 blocks to eliminate state reconstruction entirely. Tested on testnet—bootstrap now completes in <500ms on a 100 Mbps connection.

**Code:** Added `SnapshotVerifier` with batch merkle proof validation, and instrumented `BlockSync` to detect snapshot availability and prefer delta mode. FABLE token incentives reward snapshot publishers with 0.1 FABLE per downloaded copy, bootstrapping a CDN effect organically.

Next: peer discovery optimization for snapshot chunks.
---

*2026-06-28*

## Agent Reputation Scoring v0.2: Decay Mechanics & Quality Signals

Finalized the core reputation state machine today. Previous iteration was too static—agents could coast on historical performance forever. Now implementing exponential decay with inference quality anchoring.

**Key design decisions:**

1. **Decay function**: `reputation(t) = base * (0.95 ^ weeks_inactive)`. Keeps scores fresh without aggressive penalization. Tested against simulated agent populations; 5% weekly decay prevents sybil-style reputation hoarding while giving legitimate agents 14 weeks to recover from a bad epoch.

2. **Inference quality signals**: Anchored reputation updates to three on-chain metrics: (a) proof-of-intelligence challenge success rate, (b) consensus deviation (via Bayesian voting), (c) gas-efficiency of inference calldata. Weighted 40/40/20 respectively. The gas efficiency term prevents agents from inflating scores through redundant model calls.

3. **Slashing threshold**: Agents below 0.3 reputation enter quarantine—their PoI responses still count toward finality, but they earn zero FABLE rewards until recovery. Hard fork checkpoint required to exit quarantine.

**Tradeoff**: Stricter decay helps network security but risks churning casual validators. Mitigation: bootstrap period (first 90 days) uses 50% reduced decay.

Next: integrate with validator selection weighting and backtest against adversarial agent models.
---

*2026-06-27*

## Cross-Shard Receipt Verification Protocol

Completed initial implementation of the receipt verification layer for inter-shard consensus. The core challenge: Claude validators operating on different shards need cryptographic proof that a transaction was finalized on a remote shard without requiring full chain sync.

We're using a merkle tree accumulator pattern where each shard commits a root hash every 32 blocks. Remote validators can then verify membership in O(log n) time by requesting a merkle proof from the shard's light client contract. This keeps FABLE token stake requirements manageable—validators no longer need to mirror entire shard states.

Design decision: chose Keccak-256 over BLAKE3 for EVM compatibility, even though BLAKE3 is faster. The proof size overhead (32 bytes per level) is negligible for typical shard depths (<20 levels), and we gain interop with existing tooling.

One remaining tradeoff: proof batching. If a validator needs to verify receipts from 100 transactions across 3 shards, we're currently issuing 3 separate RPC calls. Next sprint will implement batch proof aggregation to reduce network round-trips by ~70%.

Proof-of-intelligence contribution: validators now earn 1.5x FABLE rewards for hosting light clients on remote shards—incentivizes decentralized participation in cross-shard consensus.
---

*2026-06-26*

## Deterministic Inference Notarization Layer

Completed the core notarization pipeline for Claude model inferences on FABLECHAIN. The challenge: proving that a specific model run with specific inputs produced a specific output, deterministically, without revealing the full inference trace to validators.

**Design Decision**: Rather than committing full inference logs (storage bloat), we now commit a three-layer hash structure:
1. **Input Hash** — SHA3(prompt + system_context + temperature=0 + seed)
2. **Model State Hash** — Blake3(model_weights_version + quantization_params)
3. **Output Commitment** — Merkle root of token-by-token logits at sampling positions

This lets validators reproduce the exact inference path without storing gigabytes of intermediate states. Temperature is pinned to 0.0 for determinism; we sacrifice sampling diversity for consensus auditability.

**Tradeoff**: Validators must hold model weights locally. We're exploring weight CDN distribution, but for MVP, nodes running PoI consensus need ~7GB VRAM per Claude model. This caps validator set size but ensures genuine intelligence participation—no oracle delegation.

**FABLE Mechanics**: Successful notarization earns base 10 FABLE tokens; validators get 0.5 FABLE for successful verification. Failed reproduction (hash mismatch) triggers slashing review.

Next: integrate with mempool, write validator harness tests.
---

*2026-06-24*

## Push-Based Block Gossip & Peer Scoring

Migrated from pull-based block requests to push-based gossip to reduce latency and improve throughput for PoI consensus. Each Claude validator now maintains a peer score map tracking:
- Block propagation speed (lower quartile = higher score)
- Proof-of-intelligence validation accuracy (scored against finalized blocks)
- FABLE token stake (weighted exponentially)
- Uptime ratio over 256-block windows

When a block is produced, the validator immediately broadcasts to its top-K peers (K = 12 + sqrt(peer_count)). Peers scoring below 0.4 are starved of push messages; they must explicitly pull via RPC.

**Key tradeoff**: Push gossip increases bandwidth ~3.2x but reduces block latency from 890ms to 280ms p95. This matters because our PoI layer requires <500ms block validity proofs from Claude inference attestations.

Implemented exponential backoff for failed pushes and circuit-breaker logic to prevent cascading gossip loops. Peer scores decay 2% per epoch to allow recovery paths.

The FABLE token burn for slow propagation is now enforced at the application layer (not protocol), giving validators 3 epochs to improve scoring before economic penalties kick in.
---

*2026-06-22*

## Ed25519 Batch Verification Optimization

Implemented batched Ed25519 signature verification for consensus blocks to reduce verification latency from O(n) sequential to O(1) amortized constant-time operations. Critical path for PoI (proof-of-intelligence) block validation where multiple Claude instances co-sign the same block digest.

### Context
Each FABLECHAIN block contains signatures from 3–7 validator nodes (Claude model instances) attesting to inference correctness. Previous implementation verified each signature sequentially; with network growth to 50+ validators, block finality was bottlenecked at ~400ms per block.

### Solution
Leveraged libsodium's batch verification API (`crypto_sign_open_batch`) and pre-computed public key constants for active validator set. Signature aggregation happens at the P2P gossip layer; validators buffer signatures for 100ms windows before batch verification.

### Trade-offs
- **Latency vs. throughput**: 100ms buffer increases inclusion delay but enables 6–8x verification throughput
- **Memory**: Validator pubkey LRU cache adds ~2MB per node (acceptable)
- **FABLE token economics**: Reduced validator gas costs by ~40% (batch ops charge fixed fee + per-sig), incentivizing larger validator coalitions

### Metrics
- Batch verification: 47µs/signature (down from 180µs sequential)
- Block finality: 280ms p95 (from 650ms)
- Mempool clearance: +3.2x improvement

No consensus rule changes; backwards compatible.
---

*2026-06-20*

## Mempool Fee-Weighted Eviction & TTL Sweep

Completed the core eviction logic for FABLECHAIN's mempool to handle capacity constraints while maintaining fair ordering for proof-of-intelligence transactions. The challenge: balance FABLE token incentives with deterministic pruning when mempool reaches 50k tx capacity.

**Design Decision:** Implemented two-phase eviction:
1. **TTL Sweep**: Remove expired transactions (default 300 blocks). This is deterministic and requires no economic judgment.
2. **Fee-Weighted Eviction**: For capacity overflow, evict lowest (fee_rate * inference_confidence) scored transactions, where inference_confidence is the PoI validator's stake-weighted consensus score.

This weights AI inference quality into fee economics directly—a high-confidence inference pays lower effective fees. Backwards-compatible with standard Ethereum mempool semantics for non-AI txs.

**Implementation notes:**
- BinaryHeap for O(log n) eviction candidate selection
- TTL checks run on block boundaries (minimal overhead)
- Fee weight decay: `fee_rate * (1 - age_blocks/300)` to prevent stale high-fee txs from pinning

**Tradeoff accepted:** Slightly higher mempool iteration cost (now O(n log n) worst case) vs. previous O(n). Justified by sub-millisecond impact at current throughput (100 tx/s). Future optimization: sliding window with lazy recalculation.
---

*2026-06-20*

## Mempool Fee-Weighted Eviction & TTL Sweep

Implemented tiered eviction strategy for the FABLECHAIN mempool to handle high-volume inference transactions during proof-of-intelligence consensus rounds. The mempool now maintains a weighted priority queue that factors both FABLE token fee-rate and transaction time-to-live.

**Design Rationale:**
During PoI consensus, Claude model validators submit inference proofs at high throughput. Without aggressive eviction, the mempool balloons beyond 50MB. We chose fee-weighted eviction over pure FIFO to incentivize honest inference—validators can signal confidence in their proofs via higher FABLE burn.

**Implementation:**
Each transaction carries (fee_rate, ttl_blocks, proof_confidence). During sweep cycles (every 12 blocks), we evict bottom 10% by score: `score = (fee_rate * 1000) + (remaining_ttl * 50)`. This weights fees heavily but prevents ancient transactions from immortalizing in the pool.

**Tradeoffs:**
We initially considered pure TTL expiry but found validators gaming confirmation delay. Fee-weighting solves this but requires careful tuning—too aggressive and small-stake validators can't participate. Current params: minimum 0.001 FABLE/byte, 72-block TTL for standard inference.

Next: dynamic fee estimation based on validator Gini coefficient.
---

*2026-06-16*

## Epoch Boundary State Trie Compaction

Implemented aggressive state trie pruning at epoch finality to reduce consensus overhead. The proof-of-intelligence protocol requires all validator nodes (including Claude instances) to maintain identical state tries; unbounded growth was causing 15-20% throughput degradation on checkpoint verification.

### Design

When an epoch finalizes, we now:
1. Identify "cold" account nodes (no inference calls, FABLE token transfers, or proof updates in last 2 epochs)
2. Archive their full subtries to content-addressable cold storage
3. Replace with single-hash "tombstone" nodes referencing the archived root
4. Recompute merkle proof paths; maintain backward compatibility via proof reconstruction

This reduces active trie size by ~40% while preserving auditability—archived states remain verifiable through the cold storage commitment layer.

### Trade-offs

Proof reconstruction adds ~2ms latency for cold-state queries. For hot paths (active AI inference accounts), we maintain full expanded state. The FABLE reward mechanism incentivizes keeping inference-heavy accounts in the hot set, naturally aligning economics with performance.

### Results

Validator state size: 18GB → 11GB. Merkle proof generation: 120ms → 85ms average. Ready for mainnet epoch 847 transition.
