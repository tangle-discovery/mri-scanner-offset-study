# Method: how the harmonization model was fitted

Results refer to an additive offset model. Individual coefficients and the task submission are omitted.

## Task

MRI imaging-derived measures (221 features, four families: T1 parcellation 138, dMRI TBSS FA 48, SWI T2* 14, rfMRI node amplitudes 21) were measured on 8 training subjects, each scanned on 3 of 8 scanners (Siemens, Philips, GE vendors; 24 subject-scanner cells, 4 cells with 5 rescans each). The artifact must carry one shared additive correction `y = x + offset(scanner)` per feature, the same for acquisition phases A and B, a vendor fallback for one unseen scanner, and the list of features that stay reliable after correction.

## Coefficients fitted on training data and model selected on development data

1. **Two-way least squares per feature** on cell means of all 44 training rows: value = intercept + subject + scanner. Design is full rank (24 cells, 15 parameters). Scanner effects are grand-mean centered; offsets are the negated effects.
2. **rfMRI exception, evidence-driven**: on the only real transfer measurement (the development packet), scanner-specific rfMRI offsets do not transfer — they raise post-correction scanner R^2 above raw — so rfMRI offsets are collapsed to each vendor's median effect (a real correction, estimated from all 8 subjects, with the noisy scanner-within-vendor part dropped). Every other family ships unshrunk, where the same measurement shows the unshrunk fit removes the most scanner effect (dMRI removal 0.231 vs 0.186 shrunk; SWI 0.119 vs 0.031).
3. **Vendor fallback** = median of member scanner offsets per vendor (GE, Philips, Siemens).
4. The feature list was selected by applying the development criteria to all 22 development rows after fitting.

Model history, all evaluated on the same development packet: vendor-shrunk (overall 0.3961, manifest 56) -> plain unshrunk everywhere (0.3905, manifest 54) -> shipped rfMRI-collapsed (0.4268, manifest 54). The rfMRI collapse lifts that family's development score from 0.247 to 0.393 with subject rank 1.000, while leaving every other family's numbers identical.

## Why additive-only works here

The correction adds a constant within each scanner and feature. This leaves the dispersion of repeated scans in each cell unchanged. The reported Spearman correlation between raw and corrected subject rankings was 0.98 to 1.00 on the training data.

## Validation: end-to-end simulation

Because the hidden packet is withheld, I estimated its difficulty from a simulator calibrated on train: scanner effects drawn from the train-estimated vendor/within-vendor hierarchy, subject and subject-by-scanner interaction variances from the two-way fit and the 4 repeat cells, row noise from repeat spread. The simulator proved optimistic against the real development packet (it predicted more qualifying features than the real packet yields), so its rankings were treated as weak evidence and the real development transfer carried each model choice.
