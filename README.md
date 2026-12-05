# Beyond spirantization: data and code

Data and analysis code for:

Arróniz, S. Beyond spirantization: Acoustic evidence for post-/s/ fricativization of /b d ɡ/ in Western Andalusian Spanish. *Journal of Phonetics* (in revision).

## Files

- `beyond_spirantization_data.csv`: acoustic measurements of the 3,972 /b d ɡ/ tokens analyzed in the paper, one row per token.
- `beyond_spirantization_analysis.ipynb`: Python code for the statistics, tables and figures in the paper and the supplementary material.

The recordings are not shared, so the notebook can't redo Figure 1 (spectrograms) or the articulation-rate check in Supplementary Section S4.2. Everything else runs from the CSV.

## About the data

The tokens come from 26 speakers of Western Andalusian Spanish from the province of Seville (17 women and 9 men, aged 18 to 40), recorded in a sentence-completion task (*[Name] ha pedido [product]*). Each /b d ɡ/ is either intervocalic (*una vaca*) or comes after an aspirated or deleted /s/ (*unas vacas*, *Carlos Benítez*). Tokens with a full [s] were left out. Speaker IDs are anonymized, and the only information about the speakers is sex and age.

| Column | Description |
|---|---|
| `token_id` | Token ID (T0001 to T3972) |
| `speaker` | Speaker ID (S01 to S26) |
| `sex`, `age` | Speaker's sex and age |
| `word` | Word or words with the target, e.g. `una_vaca`, `carlos_benitez` |
| `position` | Position in the word: `initial` or `internal` |
| `phoneme` | `b`, `d` or `g` |
| `type` | Context: `approximant` = intervocalic, `fricative` = after reduced /s/. It refers to the context, not to how each token sounds |
| `previous` | Vowel before the target (or before the /s/) |
| `following` | Vowel after the target |
| `tonicity` | Whether the syllable with the target is `stressed` or `unstressed` |
| `duration` | Duration of the consonant interval, in seconds |
| `mean_intensity_ratio` | Minimum intensity ratio (called that in the paper) |
| `spectral_centroid` | Spectral centroid, in Hz |
| `spectral_spread` | Spectral spread, in Hz |
| `zcr` | Zero-crossing rate, in crossings per second |
| `mean_hnr` | Harmonics-to-noise ratio, in dB |
| `percent_unvoiced` | Percentage of frames in the interval with no F0 |

The values are raw. Section 2 of the paper explains how each measure was taken. The models use z-scores computed over the whole dataset.

## Running the notebook

Keep the CSV and the notebook in the same folder and run the cells in order. You need Python 3 with numpy, pandas, scipy, statsmodels, scikit-learn, matplotlib and seaborn. With a different version of scikit-learn, a few Random Forest values may change in the last decimal.

## Terms of use

I'm sharing the data and code so that the results in the paper can be checked and reproduced. You're welcome to download them and rerun the analyses for that purpose. Please don't use the data for other studies or publications without asking me first.

© 2026 Santiago Arróniz. All rights reserved.

Questions: Santiago Arróniz (sarroniz@unr.edu)
