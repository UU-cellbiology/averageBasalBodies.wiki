## 0.0.3

- added automated estimation of the diameter of extraction (per cell) in batch mode;
- for the per-cell averaging, the volumes are padded with zeros to have the same Z size while preserving the origin (0,0,0). This should help with initial average template estimation;   
- fixed zero slice [Y-coordinate detection](https://github.com/UU-cellbiology/averageBasalBodies/commit/2761a18fb8d9235f82f92fcf38085d40d7794658) for correlation calculation;

## 0.0.2

- initial version corresponding to the data published in [the original manuscript](https://pubmed.ncbi.nlm.nih.gov/42019505/);