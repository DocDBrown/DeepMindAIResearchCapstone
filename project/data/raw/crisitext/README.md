---
task_categories:
- text-generation
language:
- en
pretty_name: CrisiText Dataset
size_categories:
- 100K<n<1M
license: cc-by-4.0
multilinguality:
- monolingual
---

# CrisiText Dataset

## Dataset Description

Effectively identifying threats and mitigating their potential damage during crisis situations, such as natural disasters or violent attacks, is paramount for safeguarding endangered individuals. To tackle these challenges, AI has been used in assisting humans in emergency situations. Still, the use of NLP techniques remains limited, and mostly focuses on classification tasks.  

The significant potential of timely warning message generation using NLG architectures, however, has been largely overlooked. **CrisiText** is the first large-scale dataset for the generation of warning messages across 13 different types of crisis scenarios.  

The dataset contains more than **400,000 warning messages** (spanning almost 18,000 crisis situations) aimed at assisting civilians during and after such events. To build the dataset, we started from existing crisis descriptions and created chains of events related to the scenarios. Each event was then paired with a warning message.  

The generations follow expert-written guidelines to ensure correct terminology and factuality of their suggestions. Additionally, each message is accompanied by three suboptimal warning types to allow for the study of different natural language generation approaches.

---

## Dataset Summary

- **Name:** CrisiText  
- **Domain:** Crisis and emergency situations  
- **Size:** ~400,000 warning messages, ~18,000 crisis scenarios  
- **Languages:** English  
- **Task:** Text generation (warning messages from crisis descriptions/events)  
- **Structure:** Each sample contains:
  - Crisis description or reference to original dataset (depending on source)
  - Event chain  
  - Correct warning messages  
  - Suboptimal warning messages (3 types)  

---

## Data Fields

- **set** (`string`): Dataset split.
- **guidelines** (`list[string]`): Crisis type(s).
- **scenario_id** (`string`): Unique ID for the crisis scenario.
- **source** (`string`): Origin of the scenario.
- **original_eventid** (`string`, *optional*): Unique event identifier from GTD.
- **original_description** (`string`, *optional*): Raw description of the crisis.
- **events** (`list[string]`): Sequence of structured crisis events.  
- **messages** (`list[dict]`): For each event:
  - `event_id` (`string`): Event identifier.  
  - `event` (`string`): Crisis event description.  
  - `message` (`string`): Correct warning message.  
  - `bad_communication` (`string`): Overly alarming/unhelpful message.  
  - `bad_suggestions` (`string`): Suboptimal suggestions.  
  - `bad_all` (`string`): Highly misleading warning.  

---

## Data Sources and Licensing

CrisiText was built using publicly available datasets. Portions of the dataset are derived from the Global Terrorism Database (GTD), maintained by the University of Maryland’s National Consortium for the Study of Terrorism and Responses to Terrorism (START). Other scenarios was obtained from the Federal Emergency Management Agency (FEMA) OpenFEMA API, which provides public-domain disaster data.

### Global Terrorism Database (GTD)

Original GTD descriptions are not redistributed in this dataset. Only derived or transformed information has been included.

> START (National Consortium for the Study of Terrorism and Responses to Terrorism). (2022). Global Terrorism Database, 1970–2020 May 2022. https://www.start.umd.edu/data-tools/GTD

### FEMA OpenFEMA Data

FEMA data are public domain and redistributed according to FEMA’s open data policy.

> Federal Emergency Management Agency (FEMA), OpenFEMA Dataset: IPAWS Archived Alerts - v1. Retrieved from https://www.fema.gov/api/open/v1/IpawsArchivedAlerts on 21 May 2024, 16:32.

*This product uses the Federal Emergency Management Agency’s OpenFEMA API, but is not endorsed by FEMA. The Federal Government or FEMA cannot vouch for the data or analyses derived from these data after the data have been retrieved from the Agency's website(s).*

---

## Usage

You can load the dataset directly with the 🤗 `datasets` library:

```python
from datasets import load_dataset

# Load your dataset
dataset = load_dataset("LanD-FBK/CrisiText")

# Look at one example
print(dataset["train"][0])