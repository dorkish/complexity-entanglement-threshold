# Supporting Data

## scaling_summary.csv

Results from 36 training runs on a toy transformer language model, varying
model size (7 sizes: 1M–350M parameters) and training data ratio (5 levels:
R2–R50, where RN = N tokens per parameter).

**Relevance to the paper:** Neural language models exhibit increasing
architectural specificity with scale — larger models develop attention patterns,
layer specializations, and emergent capabilities that do not transfer cleanly
to smaller architectures. This parallels the substrate-entanglement phenomenon:
above a complexity threshold, the solution (the learned representations) becomes
inseparable from the substrate (the specific architecture). The scaling laws
themselves may be artifacts of this entanglement rather than universal constants.

**Columns include:** architecture type, model size, parameter count,
training tokens, final validation loss, training time, hardware config.

Full analysis and paper: *Scaling Laws as Architectural Artifacts* (Morris, 2026).
