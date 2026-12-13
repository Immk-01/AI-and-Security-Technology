# Before You Deploy: Auditing Transferred AI Intrusion Detectors

Final project for **AI and Security Technology** (Chung-Ang University, Fall 2026).

We train intrusion detectors on one network dataset (NF-UNSW-NB15-v2) and deploy them on another
(NF-ToN-IoT-v2). We compare a Random Forest, an API LLM (Gemini 3.5 Flash-Lite) and an open LLM (Qwen3-8B).
We find which features break when a detector is moved to a new network, and use the findings to
propose a **pre-deployment fitness check** for small and medium-sized companies.

- **Live demo (Streamlit):** https://netflow-nids-audit-console-lyvkdfuaafzexhha3zgnuv.streamlit.app/

## Key findings
- Every transferred detector scored worse than random guessing on a risk-weighted cost
  (Random Forest 1.27 / 1.40, LLMs 1.74–2.03; random guess 1.18).
- **Feature B = TCP flags** and **Feature A = packet size** changed meaning between the two networks.
  These two features were chosen by a rule fixed before the confirmation sample was scored.
- **Port/service information** helps the Random Forest but misleads Gemini. A rule cannot be reused across models without re-checking.
- **Deleting TCP flags** turns the Random Forest into an alarm cannon (96% false alarms on normal traffic).
- When all three detectors say "normal", 71–76% of those flows are high-risk attacks.

## Repository structure
```
final/notebooks/
  01_sampling_and_hint.ipynb   UNSW evaluation sample, artifact-feature check, feature bundles, LLM hint rules
  02_test_prep.ipynb           ToN-IoT test sample, label cleaning (attacker-host normals), site-calibrated thresholds
  03_prompt_build.ipynb        LLM prompts (formats f1–f3, hint conditions, ablations, confirmation prompts)
  04_llm_api.ipynb             Gemini 3.5 Flash-Lite runs (discovery + confirmation)
  05_llm_open.ipynb            Qwen3-8B runs (discovery + confirmation)
  06_eval.ipynb                Cost-weighted evaluation, permutation tests, Feature A/B selection, figures for the demo
midterm_eda/                   Midterm EDA of NF-UNSW-NB15-v2 (preliminary exploration)
```

## How to run
1. Download the datasets (below) and put the CSV files in a Google Drive folder.
   The notebooks use `/content/drive/MyDrive/인공지능과 보안기술/`. Change `BASE` in the first cell if your folder is different.
2. Run the notebooks in order (01 → 06) in Google Colab.
3. **04 (Gemini):** add your own key as a Colab secret named `GEMINI_API_KEY`. No key is stored in this repository.
4. **05 (Qwen3-8B):** needs a GPU runtime.
5. **06:** do **not** re-run cells 13 and 14. They write the pre-registration record (timestamps) into
   `shared_config.json`, and re-running them would overwrite it.

## Data
The datasets are not stored in this repository because of their size.
- NF-UNSW-NB15-v2 and NF-ToN-IoT-v2 (NetFlow v2 feature sets, University of Queensland):
  https://staff.itee.uq.edu.au/marius/NIDS_datasets/

## Team
- LLM experiments, evaluation and presentation: 강민규
- Random Forest modeling and Streamlit demo: (teammate)
