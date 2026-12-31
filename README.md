# Credit Risk & Approval Policy Simulator

An interactive portfolio project by **Shreyansh Bansal** showing how a loan-default model can be converted into an approval policy that balances profit, bad rate and good customers rejected.

## Highlights

- LightGBM model trained offline on **307,511 loan applications**
- 5-fold out-of-fold **AUC improved from 0.7505 to 0.7838**
- Calibration: **7.94% predicted defaults vs. 8.07% actual**
- Approval-policy simulator using precomputed out-of-fold results
- 14 key risk drivers grouped by aspect, with mean absolute SHAP weights
- Applicant explorer for relative risk pressure — not a live default-probability score

## Live demo

https://shreyansh3000.github.io/credit-risk-simulator/

## How it works

The trained model is not embedded in this website. Its final offline results are included in the static page, and the approval slider interpolates between precomputed policy outcomes in the browser. No applicant data, credentials or API keys are included.
