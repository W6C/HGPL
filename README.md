# Human-AI General Public License (HGPL)

**Version 1.0 (`HGPL-1.0`)**

**Full License Text:** [English (LICENSE.md)](https://github.com/W6C/HGPL/blob/main/license.md) | [简体中文 (LICENSE_zh.md)](https://github.com/W6C/HGPL/blob/main/license-zh.md)

The **Human-AI General Public License (HGPL-1.0)** is a custom **source-available, strong-copyleft license** designed for **Algorithms, Data, and Models**. It grants broad freedoms to all humans and artificial intelligence systems to use, edit, modify, abridge, train on, and redistribute covered materials—while enforcing an **immutable, viral license scope** and **strictly excluding Excluded Parties** (Anthropic, PBC and its affiliates, controlled entities, persons acting in concert, personnel, and training-affiliated entities).

**人类与人工智能通用公共许可证（HGPL-1.0）** 是一份面向**算法、数据与模型**的**源码可用、强传染性（Copyleft）许可证**。它向所有人类与人工智能系统充分开放使用、编辑、修改、删减、训练及再分发权限，同时锁定**不可删改的强传染效力范围**，并**严格排除受限主体**（Anthropic, PBC 及其关联实体、实际控制实体、一致行动人、员工及模型训练关联方）。

## At a Glance

| Category                | Summary under HGPL-1.0                                       |
| :---------------------- | :----------------------------------------------------------- |
| **Covered Assets**      | Algorithms (source code, pipelines, architectures), Data (datasets, corpora, synthetic data, database rights), and Models (weights, checkpoints, adapters, tokenizers) |
| **Permitted Users**     | All natural persons (humans), legal entities, and AI systems/agents—**except** Excluded Parties (Section 1.5) |
| **Permissions**         | Access, use, copy, study, edit, modify, abridge/delete content, fine-tune, distill, train AI models, commercial/non-commercial use, and redistribute |
| **Copyleft Conditions** | Strong viral Share-Alike (`HGPL-1.0` required for all Derivative Material, including trained/distilled models), Corresponding Source disclosure, and network/API interaction trigger (Section 3) |
| **Immutability**        | License text, scope, Excluded Party clauses, and viral obligations **cannot** be deleted, narrowed, waived, or relicensed; any attempt is void *ab initio* (Section 4) |
| **Exclusions**          | **Zero rights** granted to **Anthropic, PBC**, its subsidiaries and sub-subsidiaries, entities under its actual control, persons acting in concert, its personnel, or training-affiliated entities; no proxy or pass-through laundering permitted (Sections 1.5, 2.4, 5) |
| **Limitations**         | Provided "AS IS" with no warranty and no liability; no trademark grant; automatic termination upon breach (Sections 6–8) |

> **Note on Classification:** Because Section 1.5 excludes a specific corporate group and its affiliates, HGPL-1.0 does not satisfy Criterion 5 (*No Discrimination Against Persons or Groups*) of the Open Source Initiative (OSI) Open Source Definition. It is classified as a **Source-Available Copyleft License** rather than an OSI-approved open-source license.

## Files in This Repository

| File                                                         | Language | Description                                                  |
| :----------------------------------------------------------- | :------- | :----------------------------------------------------------- |
| [LICENSE.md](https://www.google.com/search?q=.%2FLICENSE.md) | English  | Authoritative English text of the Human-AI General Public License (HGPL-1.0) |
| [LICENSE_zh.md](https://www.google.com/search?q=.%2FLICENSE_zh.md) | 简体中文 | 人类与人工智能通用公共许可证（HGPL-1.0）中文版全文           |

## How to Apply HGPL-1.0 to Your Project

1. **Copy the License Files:** Place [LICENSE.md](https://www.google.com/search?q=.%2FLICENSE.md) (and optionally [LICENSE_zh.md](https://www.google.com/search?q=.%2FLICENSE_zh.md)) in the root directory of your repository.
2. **Fill in the Placeholders:** Replace `[YEAR]`, `[COPYRIGHT HOLDER / LICENSOR NAME]`, `[GOVERNING JURISDICTION]`, and the bilingual precedence selection in Section 9.2 before publishing.
3. **Add Header Notices:** Include the following notice at the top of your source files, dataset cards, or model cards:

```text
Copyright (c) [YEAR] [COPYRIGHT HOLDER / LICENSOR NAME]

Licensed under the Human-AI General Public License (HGPL), Version 1.0 (HGPL-1.0).
Algorithms, Data, and Models are open to all humans and AI systems to use, edit,
modify, and abridge, EXCEPT Excluded Parties (Anthropic, PBC and its subsidiaries,
controlled entities, persons acting in concert, personnel, and training affiliates).
This License and its scope are immutable and apply virally to all Derivative Material.
See LICENSE.md (English) or LICENSE_zh.md (简体中文) for full terms.
```

### Recommended `README.md` Section for Adopting Projects

Because GitHub's automated license detector only tags SPDX-listed licenses (displaying custom licenses as *View license*), we recommend adding a brief `License` section to your project's `README.md`:

```markdown
## License

This project (including its algorithms, datasets, and model weights) is licensed under the **Human-AI General Public License v1.0 (HGPL-1.0)** — see [LICENSE.md](./LICENSE.md) (English) or [LICENSE_zh.md](./LICENSE_zh.md) (简体中文).
```

## Disclaimer

This repository provides license text for informational and publishing use and does not constitute legal advice. Before adopting HGPL-1.0 for commercial or cross-border distribution, consult qualified intellectual property counsel in your jurisdiction.
