# DREX: Disaster Relation Extraction Corpus

DREX is a human-annotated corpus of English tweets from 19 natural disasters (hurricanes, wildfires, cyclones, earthquakes and floods) across 11 countries. It labels what happened, where, who or what was affected and how severely, and links these pieces of information to each other.

DREX extends [DILC](https://github.com/masseygeoinformaticscollaboratory/DILC), which labels impacts and impacted locations only. Both use the same tweets; however, tweet labels for impacts and impacted locations are modified to build correct relations.

<p align="center">
  <img src="Entities_Relation_Annotation.png" alt="Tweet Annotation Example" width="800"/>
  <br>
  <em>Example of a tweet annotated with the four entity types and three relation types.</em>
</p>

## Annotations

| Entity | Meaning |
|---|---|
| `Impact` | Disaster event or its direct consequence |
| `Impacted_Location` | Most specific named place where an impact occurs |
| `Item_Affected` | Physical object or human group directly harmed |
| `Severity` | Numeric or descriptive scale of an impact |

| Relation | Head | Tail |
|---|---|---|
| `Severity_Impact_Rel` | `Severity` | `Impact` |
| `Item_Affected_Impact_Rel` | `Item_Affected` | `Impact` |
| `Impact_Location_Rel` | `Impact` | `Impacted_Location` |

## Data release

This dataset is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode).

The data is in `data/DREX.jsonl`. Each line is one tweet with these fields:

- `tweet_id`: the ID of the tweet, stored as text.
- `entities`: a list of the labelled entities. Each one has:
  - `id`: its number within the tweet, such as `E1`.
  - `type`: one of the four entity types above.
  - `text`: the labelled words as they appear in the tweet.
  - `start` and `end`: their character positions in the tweet text, counted from 0. `end` is not included.
- `relations`: a list of the links between entities. Each one has:
  - `id`: its number within the tweet, such as `R1`.
  - `type`: one of the three relation types above.
  - `head` and `tail`: the IDs of the two linked entities.

A tweet without annotations has empty lists. Data example (spread over several lines to make it easier to read):

```json
{
  "tweet_id": "798759186456662016",
  "entities": [
    {"id": "E1", "type": "Severity", "text": "Several", "start": 0, "end": 7},
    {"id": "E2", "type": "Impacted_Location", "text": "Wellington", "start": 8, "end": 18},
    {"id": "E3", "type": "Item_Affected", "text": "CBD buildings", "start": 19, "end": 32},
    {"id": "E4", "type": "Impact", "text": "unsafe", "start": 40, "end": 46}
  ],
  "relations": [
    {"id": "R1", "type": "Severity_Impact_Rel", "head": "E1", "tail": "E4"},
    {"id": "R2", "type": "Item_Affected_Impact_Rel", "head": "E3", "tail": "E4"},
    {"id": "R3", "type": "Impact_Location_Rel", "head": "E4", "tail": "E2"}
  ]
}
```

Note:

- The original tweet text contains some broken emojis. Repairing them, or changing the text in any other way, will shift the index position.
- Excel rounds long numbers, so import `tweet_id` as text.

## Getting the tweet text

DREX uses the same tweets as DILC, so please follow the steps in the [DILC repository](https://github.com/masseygeoinformaticscollaboratory/DILC#getting-the-tweet-text) to retrieve the text, then match it to DREX by `tweet_id`.

## Source

The tweets are the same as in [DILC](https://github.com/masseygeoinformaticscollaboratory/DILC#source), which gives their original source and licence. We added our own annotations, linked to the tweet IDs. The tweets remain subject to [X's developer terms](https://docs.x.com/developer-terms/agreement-and-policy).

## Citation

If you use this repository, code, annotations, or derived data, please cite:

Hameed, S. N., Stock, K., Prasanna, R., Ranathunga, S., & Jones, C. B. *Joint Extraction of Disaster Impact Entities and Relations from Social Media Using Large Language Models, with LLM-as-Judge Verification*. To appear in ECIR 2027.

Please also cite [DILC](https://github.com/masseygeoinformaticscollaboratory/DILC#citation), which DREX extends.

Hameed, S. N., Ranathunga, S., Prasanna, R., Stock, K., & Jones, C. B. (2025). *Extracting Disaster Impacts and Impact Related Locations in Social Media Posts Using Large Language Models*. arXiv preprint arXiv:2511.21753. https://arxiv.org/abs/2511.21753

> Note: The related paper is currently under review. In the meantime, please cite the arXiv version above.

## Acknowledgements

This project was partially supported by QuakeCoRE, a New Zealand Tertiary Education Commission-funded Centre of Research Excellence, and by Massey University.
