# Data Card
## Data Card template

Input vs. Output 
    What are users inputting (for example, audio, text, images)? 
    What are the outputs or labels your model will predict or generate?  

Classification problem
    What is the classification task, if any? 
    What categories or classes are you working with, and why?  

Labeling 
    Where do your labels come from—domain experts, community members, crowd workers, AI-generated sources? 
    How will you check for consistency and accuracy?

Data creation
    How will you collect your data? 
    Will it come from direct sources (like interviews or recordings), or will you synthesize data in low-resource settings (e.g., for under-resourced languages)?  

Web collection ethics
    Do you plan to source data from the web? 
    If yes, which sites or platforms? 
    What tools will you use - AI tools, human workers, or both? 
    Have you addressed issues of consent, copyright, and privacy?

Bias and representation
    Who might be left out of your dataset?
    How will you ensure that the dataset reflects the diversity of the community and includes underrepresented voices?  

Values and community alignment
    How does your dataset design reflect the values you identified in 01 Build Your Own Small Language Model
    How will your community benefit from this dataset, and how will you ensure accountability to them?

## My data card

# Data Card: Offline Disaster Guidance SLM (first aid, cyclone and flood safety)

Yes, you're right. The data card should name those datasets and say what each one is used for. One correction to the list first: **HandsOnAid is not a dataset**. It's a reference study whose method and evaluation approach you're borrowing. Its 41-pair evaluation bank was reviewed by a medical professional, but the paper doesn't say whether it is released, so it can't be listed as a data source. There's also a small number mismatch: the HandsOnAid paper puts FirstAidQA at 5,550 pairs (4,441 train, 556 validation, 553 test), while the original paper says 5,500. Check the Hugging Face copy for the actual count.

Here's the full revised data card with the datasets worked in:

---

<!-- data_card.md -->
# Data Card: Offline Disaster Guidance SLM (first-aid prototype, v0.1)

*This card describes the dataset as currently built by `data_generation.ipynb` and `prepare_data.ipynb`. Fill in the `[n]` counts from the notebook outputs.*

## Dataset inventory

| Dataset | Status | Role |
|---|---|---|
| **FirstAidQA** (i-am-mushfiq/FirstAidQA) | Downloaded and used | Main fine-tuning data (synthetic Q&A generated from the *Vital First Aid Book*, 2019) |
| **belvisk/First-Aid-Dataset** (MIT licence) | Downloaded and used | Extra fine-tuning data (hand-written Q&A from US and Indian health sources) |
| **CrisiText** (LanD-FBK/crisitext) | Downloaded, not yet used | Planned for the style of cyclone and flood messages |
| **HumAID** (Firoj/HumAID) | Downloaded, not yet used | Planned for an urgency classifier |

**Output files:**
- `data/processed/first_aid_chat_with_meta.jsonl`: all examples, with metadata
- `data/final/cleaned_with_meta.jsonl`: the cleaned dataset, with metadata
- `data/final/conversational_training_data.jsonl` and `conversational_test_data.jsonl`: `{"input","output"}` format
- `data/mlx/train.jsonl`, `valid.jsonl` and `test.jsonl`: MLX chat format

**Target model:** `mlx-community/Llama-3.2-1B-Instruct-4bit`, fine-tuned with LoRA on an Apple M3 with 8 GB of memory.

---

## Input vs. Output

- **Input:** A first-aid question in English text, taken from the user turn of each example.
- **Output:** A first-aid answer from the source dataset, with these additions:
  - Every response starts with: *"If you can, call 000 (or 112 from a mobile) now."* (unless it already mentions 000)
  - Critical topics end with: *"Keep trying to reach emergency services and stay with the person."*
- **System prompt:** One fixed system prompt on every example. It sets the role as an Australian offline emergency assistant giving short, numbered, plain-language steps based on ANZCOR.

---

## Classification problem

The data has no trained classifier yet. Instead, a **keyword-based topic tag** is assigned to each example, and the urgency level is derived from that topic.

- **Topics (13 plus a fallback):**
  - CPR / unresponsive
  - Severe bleeding
  - Burns
  - Fractures and sprains
  - Bites and stings
  - Drowning
  - Choking
  - Shock
  - Heat and cold
  - Electric shock
  - Head and spinal injuries
  - Breathing and allergy
  - Poisoning
  - `general_first_aid` (the fallback when nothing matches)
- **Urgency:**
  - `critical`: CPR, bleeding, drowning, choking, breathing/allergy, electric shock
  - `urgent_or_info`: all other topics
- **Why:** The tags balance the topic distribution, set the escalation wording, and let results be reported by topic.
- **Limitation:** Simple string matching can mis-tag examples. Fuzzy or TF-IDF matching is a planned improvement.

---

## Labeling

- **Source of labels:** Questions and answers come from FirstAidQA (AI-generated) and belvisk (hand-written by people). Topic and urgency tags are rule-based.
- **ANZCOR status:** Every example has an `anzcor_status` field:
  - `unchecked`: the default
  - `needs_review`: set automatically when an answer mentions 911 or 999 (non-Australian emergency numbers)
- **Checks so far:**
  - Exact duplicates removed
  - Empty rows removed
  - The 000 prefix verified on every file (target: 0 missing)
  - Train/test group overlap verified (target: 0)
- **Not yet done:** Expert ANZCOR review and double labelling.

---

## Data creation

1. **Download:** FirstAidQA and belvisk were downloaded from Hugging Face with `snapshot_download` and loaded from parquet, CSV or JSON files.
2. **Standardise:** The question and answer columns were mapped automatically, the text was trimmed, and empty or duplicate rows were dropped.
3. **Tag:** Topic and urgency were assigned using keyword matching.
4. **Format:** Examples were built as chat records (system, user and assistant turns), with the safety prefix and the critical suffix added.
5. **Clean:**
   - HTML tags and entities removed
   - Emojis and other non-text symbols removed (keeping `°`, maths and currency symbols)
   - Whitespace normalised
   - "Answer:" style labels stripped
   - The original text kept in `*_original` columns
6. **Length check:** Approximate token counts were compared with the 512-token training limit. `[n]` examples are over the limit.
7. **Split:** Examples are grouped by a hash of each answer's first 120 characters, so paraphrases stay together. 80% goes to train and 20% to test, then 10% of train becomes validation (with `random_state=42`).

**Counts:** Total `[n]`, train `[n]`, validation `[n]`, test `[n]`, needs review `[n]`.

---

## Web collection ethics

- **Sources:** Only the published Hugging Face datasets listed above. No scraping of websites or social media, and no personal data collected.
- **Tools:** Python scripts in JupyterLab. No LLM was used to generate or label data at this stage.
- **Licences:** belvisk is MIT. For FirstAidQA, CrisiText and HumAID, check the licence on each dataset card before any release. FirstAidQA comes from a copyrighted book.
- **Privacy:** HumAID is not used yet. If it is used later, usernames, handles, URLs and locations will be removed.

---

## Bias and representation

- **Source bias:** FirstAidQA comes from one book. belvisk uses US and Indian sources, so answers may not match ANZCOR or Australian emergency numbers. Only 911 and 999 are flagged so far.
- **Coverage gaps:**
  - English only
  - Formal phrasing, with little of the slang or panicked typing real users would produce
  - No cyclone or flood content yet
  - No Australian-specific hazards (for example marine stingers or snakes covered to ANZCOR's pressure immobilisation technique)
- **Topic balance:** Shown by the distribution report and the topic-by-split table. Under-represented topics need more data.
- **Not yet done:** Community co-design and community-written questions.

---

## Values and community alignment

- **Safety:** Every answer includes 000 escalation, critical topics get stronger escalation wording, and answers mentioning non-Australian emergency numbers are flagged for review.
- **Offline access:** The data is sized and formatted for a 1B, 4-bit model that runs on modest hardware.
- **Transparency:** The original text, metadata, ANZCOR status and a reproducible split (fixed seed) are all kept.
- **Integrity of evaluation:** The grouped split prevents paraphrase leakage, so test results aren't inflated.
- **Accountability (planned):** Expert ANZCOR review of flagged and unchecked rows before any public use. The system is a research prototype, not a medical device.

## Next steps

- ANZCOR review of `needs_review` and a sample of `unchecked` rows
- Cyclone and flood Q&A built from official Australian guidance
- Community-written question set
- Improved topic tagging