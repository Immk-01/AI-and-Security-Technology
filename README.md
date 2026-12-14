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
final/rf/                      Random Forest pipeline (Taeyeong Kim), follows shared_config.json
  01_rf_training_and_permutation.ipynb   Balanced UNSW training (20k per group), RF_full (33) vs RF_artifact (39), predictions, discovery bundle permutation
  02_rf_cross_domain_ton_eval.ipynb      Quick transfer check, constant baselines, PSH / packet-size shift
  03_rf_ablation_and_confirm_eval.ipynb  RF_full / noA / noB / noAB on both samples, confirmation bundle permutation
final/notebooks/                LLM experiments and evaluation (Minkyu Kang)
  01_sampling_and_hint.ipynb   UNSW evaluation sample, artifact-feature check, feature bundles, LLM hint rules
  02_test_prep.ipynb           ToN-IoT test sample, label cleaning (attacker-host normals), site-calibrated thresholds
  03_prompt_build.ipynb        LLM prompts (formats f1–f3, hint conditions, ablations, confirmation prompts)
  04_llm_api.ipynb             Gemini 3.5 Flash-Lite runs (discovery + confirmation)
  05_llm_open.ipynb            Qwen3-8B runs (discovery + confirmation)
  06_eval.ipynb                Cost-weighted evaluation, permutation tests, Feature A/B selection, figures for the demo
demo/                          Streamlit audit console (Taeyeong Kim)
  streamlit_app.py               4 tabs: site compatibility & gate, rule ON/OFF lab, feature deletion stress test, consensus blind spot
  requirements.txt
midterm_eda/                   Midterm EDA of NF-UNSW-NB15-v2 (preliminary exploration)
```

## How to run
1. Download the datasets (below) and put the CSV files in a Google Drive folder.
   The notebooks use `/content/drive/MyDrive/인공지능과 보안기술/`. Change `BASE` in the first cell if your folder is different.
2. Run in Google Colab in this order:
   `final/notebooks/01` → `02` → `final/rf/01` → `final/rf/02` → `final/notebooks/03` → `04` → `05` →
   `final/notebooks/06` (cells 1–14) → `final/rf/03` → `final/notebooks/06` (cells 15–19).
3. **04 (Gemini):** add your own key as a Colab secret named `GEMINI_API_KEY`. No key is stored in this repository.
4. **05 (Qwen3-8B):** needs a GPU runtime.
5. **06:** do **not** re-run cells 13 and 14. They write the pre-registration record (timestamps) into
   `shared_config.json`, and re-running them would overwrite it.

## Running the demo locally
```
pip install -r demo/requirements.txt
streamlit run demo/streamlit_app.py
```
All result tables are embedded in the app. A Gemini key is optional (only for custom packets) and is read from Streamlit secrets or the `GEMINI_API_KEY` environment variable.

## Data
The datasets are not stored in this repository because of their size.
- NF-UNSW-NB15-v2 and NF-ToN-IoT-v2 (NetFlow v2 feature sets, University of Queensland):
  https://staff.itee.uq.edu.au/marius/NIDS_datasets/

## Team
- Minkyu Kang: LLM experiments, evaluation and presentation
- Taeyeong Kim: Random Forest modeling and Streamlit demo
