# Intake Workflow: Architecture Diagrams

This file shows the **CMS intake workflow** as architecture diagrams, one part at a time, in the order the work happens.

| Part | What it covers |
|---|---|
| [Part 1](#part-1) | Start, Stage 1 hand-over, fetcher Phase 0 (setup) |
| [Part 2](#part-2) | Fetcher Phase 1: Fetch |
| [Part 3](#part-3) | Fetcher Phase 1b: Enrich |
| [Part 4](#part-4) | Fetcher Phase 2: Reflect, and the summary sent back |
| [Part 6](#part-6) | Stage 2: Review the parsed ticket |
| [Part 7](#part-7) | Stages 3 and 4 (skipped) and Stage 5: Completeness check |

*Part 5 (the intake manager's acceptance check) has no diagram in this file; it is summarised in the checks table at the end.*

### Colour key (used in every diagram)

| Colour | Means |
|---|---|
| 🔵 Blue | AI step |
| 🟠 Orange | Script (no AI) |
| 🟣 Purple | Parse-ticket check |
| 🟢 Green | Saved file / folder |
| ⚪ Grey | External system / settings / user / screen |
| 🔴 Red | Stop / failure |

---

<a id="part-1"></a>

# Intake Architecture Diagram: Part 1 (Detailed Version)

## Start, Stage 1 Hand-over, and the Fetcher's Phase 0 (Setup)

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (intake manager, or fetcher worker on Haiku) |
| 🟠 Orange | Script (no AI) |
| 🟣 Purple | Parse-ticket check *(none in Part 1)* |
| 🟢 Green | Saved file / folder |
| ⚪ Grey | External / settings / user / screen |
| 🔴 Red | Stop |

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    USER(["User types<br/>intake CMS-12345"])
    TRIAGE(["OR triage workflow<br/>starts intake automatically"])

    subgraph MGR["Intake manager - AI - main conversation"]
        direction TB
        M1["1. Load intake-workflow<br/>instructions"]
        M2[["2. skill_ledger.py start<br/>intake-workflow"]]
        M3["3. Create 6 tasks<br/>one per stage"]
        M4["4. Stage 1: hand over<br/>ticket key + exact work folder"]
        M1 --> M2 --> M3 --> M4
    end

    TASKS[("Task list<br/>live progress")]
    ACT[("Activity record<br/>per-machine")]

    subgraph WRK["Fetcher worker - AI - Haiku - foundation-haiku-worker"]
        direction TB
        W1["5. Start<br/>follow phases 0, 1, 1b, 2 in order"]
        W2[["6. skill_ledger.py start<br/>jira-issue-fetcher"]]
        W3["7. Phase 0: read<br/>phase_0_setup.md"]
        W4[["8. setup.py<br/>3 checks"]]
        WQ{"9. All 3<br/>passed?"}
        W5[["10. load_session_context.py<br/>output-root"]]
        W1 --> W2 --> W3 --> W4 --> WQ
        WQ -- "Yes" --> W5
    end

    ENV[(".env token<br/>exists? email:token?<br/>never read by AI")]
    CFG[("config/defaults.yaml<br/>readable? valid?<br/>required keys?")]
    OUT[("outputs/jira-issue-details/<br/>created if missing")]

    STOP(["STOP<br/>setup message shown<br/>intake tells user"])
    NEXT(["Go to Part 2<br/>Phase 1 Fetch"])

    USER --> M1
    TRIAGE -.-> M1
    M2 -.-> ACT
    M3 -.-> TASKS
    M4 --> W1
    W2 -.-> ACT
    ENV -.-> W4
    CFG -.-> W4
    WQ -- "No" --> STOP
    W5 --> OUT --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef script fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238
    classDef stop fill:#FFEBEE,stroke:#E53935,color:#B71C1C

    class M1,M3,M4,W1,W3,WQ ai
    class M2,W2,W4,W5 script
    class OUT data
    class USER,TRIAGE,TASKS,ACT,ENV,CFG ext
    class STOP stop
```

### The steps in order

| # | Step | Done by | What happens | Saves to |
|---|---|---|---|---|
| **1** | Load instructions | 🔵 Intake manager | Recognises "intake CMS-12345" (or triage starts it) and loads the `intake-workflow` instructions | — |
| **2** | Start activity record | 🟠 `skill_ledger.py` | "Intake started". Best-effort: on error, continue. | ⚪ Activity record |
| **3** | Create tasks | 🔵 Intake manager | One task per stage (6), plus a one-line status after each stage | ⚪ Task list |
| **4** | Hand over | 🔵 Intake manager | Sends the **ticket number** and the **exact work folder** to the fetcher. The fetcher **must** run as a separate **Haiku** worker. | — |
| **5** | Worker starts | 🔵 Fetcher (Haiku) | Follows its instructions **exactly**, phases **0 → 1 → 1b → 2** in order | — |
| **6** | Start activity record | 🟠 `skill_ledger.py` | "Fetcher started" (before the setup check) | ⚪ Activity record |
| **7** | Read Phase 0 | 🔵 Fetcher | Opens `phase_0_setup.md`: "run `setup.py` before any other work" | — |
| **8** | Setup check | 🟠 `setup.py` | Checks: **1.** `.env` exists; **2.** token in `email:token` form; **3.** settings file readable, valid, required keys. Reports **yes/no only**; **never shows the token**. | Nothing (changes nothing) |
| **9** | Decision | 🔵 Fetcher | All passed? **No** → 🔴 stop and show the message; intake tells you. | — |
| **10** | Find output folder | 🟠 `load_session_context.py output-root` | Finds the output folder, **creates it if missing**, and **refuses** if it points inside the skill's own install folder | 🟢 `outputs/jira-issue-details/` |

### Parse-ticket and completeness checks in Part 1

**None.** Part 1 only **sets up** the run. The parsed ticket **doesn't exist yet**; it's created in **Part 2**.

---

<a id="part-2"></a>

# Intake Architecture Diagram: Part 2 (Detailed Version)

## Fetcher Phase 1: Fetch (Download Everything)

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (fetcher worker, Haiku) |
| 🟠 Orange | Script (no AI) |
| 🟣 Purple | Parse-ticket check |
| 🟢 Green | Saved file |
| ⚪ Grey | External system / settings / user |
| 🔴 Red | Stop |

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    START(["From Part 1<br/>output folder ready"])

    subgraph AI1["Fetcher worker - AI - Haiku"]
        direction TB
        A1["1. Read phase_1_fetch.md"]
        A2["2. Find ticket number<br/>pattern LETTERS-NUMBERS"]
        A2Q{"One ticket<br/>number?"}
        A1 --> A2 --> A2Q
    end

    USER(["User<br/>picks one"])

    subgraph FETCH["fetch_issue.py - Script - no AI"]
        direction TB
        S1["3. Download ticket data<br/>comments, extra fields,<br/>severity, customer details,<br/>links, parent, epic"]
        S2["4. Download and sort attachments<br/>processed / deferred / skipped /<br/>oversized over 50 MB / failed"]
        S3["5. Save files<br/>stamp format labels"]
        S4["6. Auto-create parsed ticket<br/>service-desk only"]
        S5{{"7. PARSE CHECK 1<br/>verify own output"}}
        S1 --> S2 --> S3 --> S4 --> S5
    end

    JIRA[("Jira REST API")]
    ENV[(".env token<br/>read inside script")]
    CFG[("config/defaults.yaml<br/>Jira address, field IDs,<br/>attachment rules, 50 MB")]

    subgraph STORE["Work folder - outputs/jira-issue-details/KEY/"]
        direction LR
        FJ[("fields.json")]
        IJ[("index.json<br/>+ parsed ticket")]
        AF[("attachments/")]
        LJ[("logs.json")]
    end

    subgraph AI2["Fetcher worker - AI - Haiku"]
        direction TB
        R{"8. Result<br/>code 0?"}
        LQ{"Log files<br/>attached?"}
        G["10. Gather log results"]
        CARD["11. Summary card<br/>optional"]
        R -- "Yes" --> LQ
        LQ -- "No" --> CARD
        G --> CARD
    end

    PL[["9. parse_logs.py<br/>one per log file"]]
    STOP(["STOP<br/>show error line<br/>never hand-write files"])
    NEXT(["Go to Part 3<br/>Phase 1b Enrich"])

    START --> A1
    A2Q -- "No" --> USER --> A2
    A2Q -- "Yes" --> S1
    ENV -.-> S1
    CFG -.-> S1
    S1 <-.-> JIRA
    S2 <-.-> JIRA
    S2 --> AF
    S3 --> FJ
    S4 --> IJ
    S5 --> R
    R -- "No: code 2, 3, 4, 5, 7, 56" --> STOP
    LQ -- "Yes" --> PL
    AF -.-> PL
    PL --> G
    G --> LJ
    CARD --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef script fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef check fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238
    classDef stop fill:#FFEBEE,stroke:#E53935,color:#B71C1C

    class A1,A2,A2Q,R,LQ,G,CARD ai
    class S1,S2,S3,S4,PL script
    class S5 check
    class FJ,IJ,AF,LJ data
    class JIRA,ENV,CFG,USER ext
    class STOP stop
```

### The steps in order

| # | Step | Done by | What happens | Saves to |
|---|---|---|---|---|
| **1** | Read instructions | 🔵 AI | Opens `phase_1_fetch.md` | — |
| **2** | Find ticket number | 🔵 AI | Letters-dash-numbers. More than one → **ask you**. | — |
| **3** | Download ticket data | 🟠 `fetch_issue.py` | Uses the **token** and **settings**; downloads ticket, comments, extra fields (by project type), severity (`customfield_10407`, never Priority), customer details, linked tickets, parent, epic from **Jira** | — |
| **4** | Download and sort attachments | 🟠 `fetch_issue.py` | Sorted into 5 groups; over **50 MB** = link only, not downloaded | 🟢 `attachments/` |
| **5** | Save files | 🟠 `fetch_issue.py` | Through the save functions, which stamp the **format labels** | 🟢 `fields.json` |
| **6** | Create parsed ticket | 🟠 `fetch_issue.py` | **Automatic** when `index.json` is saved (service-desk only) | 🟢 `index.json` |
| **7** | **Parse check 1** | 🟣 `fetch_issue.py` | Checks its **own output** right after saving | — |
| **8** | Read result code | 🔵 AI | **0** → continue; **2, 3, 4, 5, 7, 56** → 🔴 stop | — |
| **9** | Summarise logs | 🟠 `parse_logs.py` | Only if log files are attached; once per log file | — |
| **10** | Gather log results | 🔵 AI | Combines all log summaries | 🟢 `logs.json` |
| **11** | Summary card | 🔵 AI | Optional; never blocks | — |

### Parse-ticket and completeness checks in Part 2

| Check | Here? | In short |
|---|---|---|
| 🟣 **Parse check 1** | ✅ Yes (step 7) | Done **by `fetch_issue.py` itself**, **right after** creating the parsed ticket. Catches a **bad save**. Fails with **code 7**. |
| **Completeness check** | ❌ No | Field completeness is in **Part 4**; the 12-field checklist is in **Part 7** |

---

<a id="part-3"></a>

# Intake Architecture Diagram: Part 3 (Detailed Version)

## Fetcher Phase 1b: Enrich (Make Sense of the Ticket)

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (fetcher worker, Haiku) |
| 🟠 Orange | Script (no AI) |
| 🟣 Purple | Parse-ticket check |
| 🟢 Green | Saved file |
| ⚪ Grey | External / settings |
| 🔴 Red | Stop |

**Note:** Phase 1b **never contacts Jira**. It only works with the files saved in Part 2.

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    START(["From Part 2<br/>files downloaded and saved"])

    subgraph AI1["Fetcher worker - AI - Haiku"]
        direction TB
        A1["1. Read phase_1b_enrich.md"]
    end

    subgraph CHK["Parsed ticket check - Scripts - no AI"]
        direction TB
        C1{{"2. PARSE CHECK 2<br/>parse_ticket.py KEY --verify-shape"}}
        CQ{"Result?"}
        C2[["3. parse_ticket.py KEY<br/>full parse - rebuild"]]
        C3{{"4. verify-shape again"}}
        C1 --> CQ
        CQ -- "Not 0" --> C2 --> C3
    end

    subgraph CACHE["Attachment memory - Script - no AI"]
        direction TB
        K1[["5. apply_enrichment_cache.py KEY<br/>match by file name + size"]]
        KQ{"6. NEEDS_VISION<br/>list?"}
        K1 --> KQ
    end

    subgraph AI2["Fetcher worker - AI - Haiku - the real thinking work"]
        direction TB
        V1["7. Review ONLY listed files<br/>images: look - text: read<br/>unreadable: flag for manual review<br/>never guess"]
        V2["8. Service-desk images:<br/>screenshot facts<br/>only what is visible"]
        V1 --> V2
    end

    subgraph MRG["Merge - Script - no AI"]
        direction TB
        M1[["10. merge_enrichment.py KEY<br/>--review file"]]
    end

    CFG[("config word lists<br/>client codes, systems,<br/>environment words")]

    subgraph STORE["Work folder"]
        direction LR
        IJ[("index.json<br/>+ parsed ticket")]
        AF[("attachments/")]
        EN[(".enrichment.json<br/>memory of summaries")]
        RV[("9. attachment_review_KEY.json<br/>temporary")]
    end

    NEXT(["Go to Part 4<br/>Phase 2 Reflect"])

    START --> A1 --> C1
    IJ -.-> C1
    CQ -- "0, or software ticket: skip" --> K1
    C3 --> K1
    CFG -.-> C2
    C2 --> IJ
    IJ -.-> K1
    EN -.-> K1
    K1 --> IJ
    KQ -- "none" --> NEXT
    KQ -- "files listed" --> V1
    AF -.-> V1
    V2 --> RV --> M1
    M1 --> IJ
    M1 --> EN
    M1 --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef script fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef check fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238

    class A1,V1,V2 ai
    class C2,K1,M1 script
    class C1,C3,CQ check
    class KQ ai
    class IJ,AF,EN,RV data
    class CFG ext
```

### The steps in order

| # | Step | Done by | What happens | Reads | Saves to |
|---|---|---|---|---|---|
| **1** | Read instructions | 🔵 Fetcher | Opens `phase_1b_enrich.md` | — | — |
| **2** | **Parse check 2** | 🟣 `parse_ticket.py --verify-shape` | Confirms the parsed ticket **exists** and is **correctly built** | `index.json` | Nothing (check only) |
| — | Decision | — | **0**, or a **software** ticket (prints "skip") → step 5. **Not 0** → step 3. | — | — |
| **3** | Rebuild | 🟠 `parse_ticket.py` (full parse) | Builds the parsed ticket **for real**, using the settings word lists. **Never by hand.** | Ticket files + word lists | `index.json` |
| **4** | Check again | 🟣 `--verify-shape` | Confirms the rebuild worked | `index.json` | — |
| **5** | Reuse memory | 🟠 `apply_enrichment_cache.py` | Matches attachments by **name + size**; copies **saved summaries** (and screenshot facts) back in | `index.json`, `.enrichment.json` | `index.json` |
| **6** | NEEDS_VISION list | 🟠 (printed by the script) | Lists attachments **not** in memory (new or changed). **"(none)"** → skip to Part 4. | — | — |
| **7** | Review files | 🔵 Fetcher | **Only the listed files.** Images → look; text/logs → read; unreadable → "binary file, manual review". **Never guess from the file name.** | `attachments/` | — |
| **8** | Screenshot facts | 🔵 Fetcher | Service-desk images only, during the **same look**: what it shows, exact error text, visible IDs, environment, system. **Only what's visible.** | — | — |
| **9** | Review file | 🔵 Fetcher | Writes the summaries and facts into a **temporary** file | — | 🟢 `attachment_review_KEY.json` |
| **10** | Merge | 🟠 `merge_enrichment.py` | Adds summaries into `index.json`; adds screenshot facts and IDs into the parsed ticket (no duplicates, never overwrites text-parse values); **updates the memory** | Review file, `index.json` | 🟢 `index.json`, `.enrichment.json` |

### Parse-ticket and completeness checks in Part 3

| Check | Here? | In short |
|---|---|---|
| 🟣 **Parse check 2** | ✅ Yes (steps 2 and 4) | Run by the **fetcher worker** at the **start** of Phase 1b, **before** anything is added to the parsed ticket. **Guards against:** Phase 1's parsing **not really happening** (on **CMS-9016**, a worker skipped it but reported success). **Differs from check 1:** check 1 is the **download program checking its own save**; check 2 is the **worker confirming** the result before **building on it**, and it can **rebuild** if wrong. |
| **Completeness check** | ❌ No | Field completeness is in **Part 4**; the 12-field checklist is in **Part 7** |

*Not stated in the files: what happens if the check **still** fails after the rebuild. Phase 2 (Part 4) checks again and marks the fetch as **failed** if it's still wrong.*

---

<a id="part-4"></a>

# Intake Architecture Diagram: Part 4 (Detailed Version)

## Fetcher Phase 2: Reflect (Self-Check) and the Summary Sent Back

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (fetcher worker, Haiku) |
| 🟠 Orange | Script (no AI) |
| 🟣 Purple | Parse-ticket check |
| 🟢 Green | Saved file |
| ⚪ Grey | External system / activity record / intake manager |
| 🔴 Red | Failure marked |

**Note:** Phase 2 does **not** contact Jira, except for **one** download retry when attachment files are missing.

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    START(["From Part 3<br/>parsed ticket enriched"])

    subgraph AI1["Fetcher worker - AI - Haiku"]
        direction TB
        A1["1. Read phase_2_reflect.md"]
        A2{"2. Format labels<br/>correct?"}
        A3[["3. Re-save same content<br/>save_fields / save_index<br/>forces correct label"]]
        A1 --> A2
        A2 -- "No" --> A3 --> A2
    end

    subgraph CHK["Parsed ticket check - Scripts - no AI - service-desk only"]
        direction TB
        C1{{"4. PARSE CHECK 3<br/>parse_ticket.py KEY --verify-shape"}}
        CQ{"Result?"}
        C2[["5. parse_ticket.py KEY<br/>full parse - rebuild"]]
        C3{{"6. verify-shape again"}}
        C1 --> CQ
        CQ -- "Not 0" --> C2 --> C3
    end

    subgraph REF["Fetcher worker - self-checks"]
        direction TB
        R1["7. FIELD COMPLETENESS<br/>of fields.json<br/>required / recommended / optional"]
        R2["8. Attachment integrity<br/>file exists + size matches<br/>processed, deferred, skipped"]
        RQ{"Problem?"}
        R4["10. Description text sanity<br/>under 20 chars = soft warning"]
        R5["11. Write reflection section<br/>passed = true or false"]
        R1 --> R2 --> RQ
        RQ -- "None" --> R4
        R4 --> R5
    end

    RT[["9. download_jira_attachments.py<br/>KEY --overwrite<br/>ONE retry"]]

    subgraph END["Fetcher worker - finish"]
        direction TB
        E1["12. Report result<br/>present fields.json, index.json,<br/>logs.json"]
        E2[["13. skill_ledger.py finish<br/>ok, or error if passed = false"]]
        E3["14. FINAL MESSAGE<br/>short summary sent back"]
        E1 --> E2 --> E3
    end

    JIRA[("Jira REST API")]
    ACT[("Activity record")]
    FAIL(["passed = false<br/>reasons recorded<br/>never hand-fix"])

    subgraph STORE["Work folder - outputs/jira-issue-details/KEY/"]
        direction LR
        FJ[("fields.json")]
        IJ[("index.json<br/>+ parsed ticket<br/>+ reflection")]
        AF[("attachments/")]
    end

    NEXT(["Go to intake manager<br/>acceptance check, then Part 6"])

    START --> A1
    A2 -- "Yes" --> C1
    CQ -- "0, or software ticket" --> R1
    C3 -- "0" --> R1
    C3 -- "still not 0" --> FAIL
    FAIL -.-> R1
    A2 -.- FJ
    C1 -.- IJ
    C2 --> IJ
    R1 -.- FJ
    R2 -.- AF
    RQ -- "Files missing" --> RT
    RT <-.-> JIRA
    RT --> AF
    RT -- "fixed, or still missing = fail" --> R4
    RQ -- "Size mismatch: fail,<br/>no retry" --> R4
    R5 --> IJ
    R5 --> E1
    E2 -.-> ACT
    E3 --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef script fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef check fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238
    classDef stop fill:#FFEBEE,stroke:#E53935,color:#B71C1C

    class A1,A2,R1,R2,RQ,R4,R5,E1,E3 ai
    class A3,C2,RT,E2 script
    class C1,C3,CQ check
    class FJ,IJ,AF data
    class JIRA,ACT ext
    class FAIL stop
```

### The steps in order

| # | Step | Done by | What happens | Reads / Saves to |
|---|---|---|---|---|
| **1** | Read instructions | 🔵 Fetcher | Opens `phase_2_reflect.md` | — |
| **2** | Check format labels | 🔵 Fetcher | `fields.json` must say `jira-issue-fetcher fields-v1`; `index.json` must say `jira-issue-fetcher index-v1` | Reads `fields.json`, `index.json` |
| **3** | Fix labels | 🟠 `save_fields` / `save_index` | Wrong label → re-save the **same content** through the save functions, which force the correct label → check again. **Never finish with a wrong label.** | 🟢 `fields.json`, `index.json` |
| **4** | **Parse check 3** | 🟣 `parse_ticket.py --verify-shape` | Service-desk tickets only. **The result code is the check.** 0 (or software ticket) → step 7. | Reads `index.json` |
| **5** | Rebuild | 🟠 `parse_ticket.py` (full parse) | Not 0 → build the parsed ticket **for real**. Never by hand. | 🟢 `index.json` |
| **6** | Check again | 🟣 `--verify-shape` | Still not 0 → 🔴 `passed = false`, reasons recorded, **never hand-fixed** | — |
| **7** | **Field completeness** | 🔵 Fetcher | Checks `fields.json`. **Required** (issue key, summary, status, issue type, reporter, created, description): missing/empty = fail. **Recommended** (acceptance criteria, priority): warning only. **Optional** (root cause, fix summary, test steps, assignee, sprint, parent, epic, linked issues, comments): information only. | Reads `fields.json`; result goes into `index.json` → reflection → completeness |
| **8** | Attachment integrity | 🔵 Fetcher | For processed, deferred and skipped files: **file exists** at its path and **size matches** | Reads `attachments/`; result goes into reflection (expected, downloaded, size_mismatch, missing_on_disk) |
| — | Decision | — | **None** → step 10. **Size mismatch** → fail, **no retry** (likely still uploading in Jira). **Files missing** → step 9. | — |
| **9** | One retry | 🟠 `download_jira_attachments.py --overwrite` | Downloads again from **Jira, once**. Fixed → continue. Still missing → fail; user told "Downloaded N of M … download the missing files manually from the Jira issue page". | 🟢 `attachments/` |
| **10** | Description sanity | 🔵 Fetcher | Formatted description had content but plain text is empty or under 20 characters → **soft warning** (review `adf_utils.py`). **Not a failure.** | — |
| **11** | Write reflection | 🔵 Fetcher | `passed = false` if a required field is missing, or any attachment is missing or the wrong size | 🟢 `index.json` → reflection |
| **12** | Report result | 🔵 Fetcher | Passed → "Fetched KEY successfully. N downloaded, M deferred, K skipped. All required fields present." Failed → lists failures + fixes from `error_handling.md`. Presents the files. | — |
| **13** | Close activity record | 🟠 `skill_ledger.py finish` | `--status ok`, or `--status error` when `passed = false` | ⚪ Activity record |
| **14** | Final message | 🔵 Fetcher | The **only** thing a separate worker can send back: ticket key, summary, status, folder path + `fields.json`/`index.json`, attachment counts (processed / deferred / skipped), parsed ticket written?, attachment summaries added?, self-check passed / failed. Worker ends. | → Intake manager |

### Parse-ticket and completeness checks in Part 4

| Check | Here? | In short |
|---|---|---|
| 🟣 **Parse check 3** | ✅ Yes (steps 4 and 6) | Run by the **fetcher worker** at the **end**, **after** Phase 1b has **changed** the parsed ticket. Together with step 2, it also checks the **format labels** on all tickets. **Differs from check 2:** check 2 confirms the ticket **before** building on it; check 3 confirms it is **still correct after** the changes. If it still fails, the fetch is **marked failed** (not hand-fixed). |
| **Field completeness check** | ✅ Yes (step 7) | Checks the **raw Jira fields** in **`fields.json`** (required / recommended / optional). Answers: **"Did the download bring back the fields Jira should have?"** |
| **12-field checklist** | ❌ No | That is a **different** check, in **Part 7** (Stage 5). |

*After Part 4, the **intake manager** runs its own check (**Parse check 4**, the acceptance check, Part 5, not drawn here). It **does not trust** the worker's message; it checks the files on disk again. If that fails, it retries the fetcher **once**, then **stops**.*

---

<a id="part-6"></a>

# Intake Architecture Diagram: Part 6 (Detailed Version)

## Stage 2: Review the Parsed Ticket

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (intake manager, main conversation) |
| 🟢 Green | Saved file |
| ⚪ Grey | User / task list |

**Note:** Stage 2 does **no parsing** and runs **no scripts**. It only **reviews** what Stage 1 produced.

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    START(["From the acceptance check<br/>Stage 1 accepted"])

    subgraph MGR["Intake manager - AI - main conversation"]
        direction TB
        M1["1. Mark Stage 2<br/>in progress"]
        M2["2. Read the parsed ticket<br/>key details, identifiers,<br/>screenshot facts"]
        MQ{"3. Environment AND<br/>organisation present?"}
        M4A["4a. Print ONE line<br/>do NOT wait<br/>parsed: env=UAT, org=CAAF,<br/>7 identifiers - say fix parse"]
        M4B["4b. PAUSE<br/>ask for missing<br/>environment / organisation"]
        M5["5. Edit the parsed ticket<br/>in place and re-save"]
        M6["6. Mark Stage 2 done"]
        M1 --> M2 --> MQ
        MQ -- "Yes" --> M4A
        MQ -- "No" --> M4B
        M4B --> M5 --> M6
        M4A --> M6
    end

    USER(["User<br/>gives missing values,<br/>may correct other fields"])
    USER2(["User may say<br/>fix parse"])
    TASKS[("Task list")]

    subgraph STORE["Work folder"]
        direction LR
        IJ[("index.json<br/>parsed ticket")]
    end

    NEXT(["Go to Part 7<br/>Stages 3, 4, 5"])

    START --> M1
    M1 -.-> TASKS
    M2 -.- IJ
    M4B <--> USER
    USER2 -.-> M4A
    M5 --> IJ
    M6 -.-> TASKS
    M6 --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238

    class M1,M2,MQ,M4A,M4B,M5,M6 ai
    class IJ data
    class USER,USER2,TASKS ext
```

### The steps in order

| # | Step | Done by | What happens | Reads / Saves to |
|---|---|---|---|---|
| **1** | Start Stage 2 | 🔵 Intake manager | Marks the Stage 2 task **in progress** | ⚪ Task list |
| **2** | Read the parsed ticket | 🔵 Intake manager | Reads the key details (`extracted`), `identifiers` and `screenshot_facts` | Reads `index.json` → `parsed` |
| **3** | Decision | 🔵 Intake manager | Are **environment** and **organisation** both present? (These two "gate Stage 3".) | — |
| **4a** | Both present | 🔵 Intake manager | Prints **one line** and **does not wait**, e.g. "parsed: env=UAT, org=CAAF, 7 identifiers — say 'fix parse' to correct". The user may still say "fix parse". | — |
| **4b** | Something missing | 🔵 Intake manager | **Pauses** and asks you for the missing environment / organisation. You may also correct any other misread field. Example: bare-title tickets with an empty Organisations field (some BNPP tickets). | ⚪ User |
| **5** | Save corrections | 🔵 Intake manager | Edits the parsed ticket **in place** and re-saves | 🟢 `index.json` (read later by Stage 5 and triage) |
| **6** | Finish Stage 2 | 🔵 Intake manager | Marks Stage 2 **done** → Part 7 | ⚪ Task list |

### Parse-ticket and completeness checks in Part 6

| Check | Here? | In short |
|---|---|---|
| 🟣 **Parse-ticket check** | ❌ No | No `--verify-shape` here. Stage 2 is a **content review**, not a shape check. The **shape** (is it built correctly?) was already confirmed in Parts 2, 3, 4 and the acceptance check. Stage 2 asks a different question: **"Are the right values filled in?"** (environment and organisation). |
| **Completeness check** | ❌ No | But Stage 2 **feeds** it: corrections saved here are what the **Part 7** completeness check reads. |

*Not stated in the files: what happens after a user says "fix parse", and how the Stage 2 pause behaves when the **triage** workflow starts intake.*

---

<a id="part-7"></a>

# Intake Architecture Diagram: Part 7 (Detailed Version)

## Stages 3 and 4 (Not Built, Skipped) and Stage 5: Completeness Check

### Colour key

| Colour | Means |
|---|---|
| 🔵 Blue | AI step (intake manager, main conversation) |
| 🟠 Orange | Script (no AI) |
| 🟢 Green | Saved file |
| ⚪ Grey | Not built / skipped / screen |
| 🔴 Red | Stop |

**Note:** Stage 5 is **script only**: zero AI judgment, no separate worker, and no activity-record entry of its own.

### Diagram (GitHub Mermaid)

```mermaid
flowchart TD
    START(["From Part 6<br/>Stage 2 done"])

    subgraph SKIP["Not built yet - skipped"]
        direction TB
        S3["Stage 3: Pull logs<br/>planned: cms-log-retriever<br/>+ logs-grafana"]
        S4["Stage 4: Reproduction steps<br/>planned: step replicator"]
        S3 --> S4
    end

    NOFILE[("No enriched_logs_KEY.json<br/>No grafana_logs_KEY.json")]

    subgraph MGR1["Intake manager - AI"]
        direction TB
        M1[["1. resolve_dep_root<br/>cms-enrichment<br/>finds ENRICH_ROOT"]]
    end

    subgraph CHK["run_completeness_check.py KEY --pass 1 - Script - no AI"]
        direction TB
        K1["2. Read parsed ticket<br/>with Stage 2 corrections"]
        K2["3. Check 12 fields<br/>critical / important / informational"]
        K3["4. Build summary<br/>critical_missing, important_missing,<br/>passed"]
        KQ{"Result code?"}
        K1 --> K2 --> K3 --> KQ
    end

    subgraph STORE["Work folder"]
        direction LR
        IJ[("index.json<br/>parsed ticket")]
        CL[("5. intake_checklist_KEY_pass1.json<br/>label checklist-v1")]
    end

    subgraph MGR2["Intake manager - AI"]
        direction TB
        M6["6. Read the saved checklist"]
        M7["7. Show table<br/>Field, Importance, Status, Detail<br/>+ N critical missing,<br/>M important missing, pass/fail"]
        M6 --> M7
    end

    STOP(["Code 2: no parsed ticket<br/>Run jira-issue-fetcher first"])
    USAGE(["Code 1: no ticket number<br/>usage help"])
    NEXT(["Go to Stage 6<br/>confirmation"])

    START --> S3
    S3 -.-> NOFILE
    S4 --> M1
    M1 --> K1
    K1 -.- IJ
    KQ -- "0" --> CL
    KQ -- "1" --> USAGE
    KQ -- "2" --> STOP
    CL --> M6
    M7 --> NEXT

    classDef ai fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef script fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef data fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ext fill:#ECEFF1,stroke:#78909C,color:#263238
    classDef stop fill:#FFEBEE,stroke:#E53935,color:#B71C1C

    class M6,M7 ai
    class M1,K1,K2,K3,KQ script
    class IJ,CL data
    class S3,S4,NOFILE ext
    class STOP,USAGE stop
```

### The steps in order

| # | Step | Done by | What happens | Reads / Saves to |
|---|---|---|---|---|
| — | Stage 3: Pull logs | ⚪ Not built | **Skipped.** Planned: `cms-log-retriever` (what to search) + `logs-grafana` (runs Grafana/Loki searches). Today: no `enriched_logs_KEY.json` or `grafana_logs_KEY.json`. | — |
| — | Stage 4: Reproduction steps | ⚪ Not built | **Skipped.** Planned: a step replicator using the parsed ticket + Stage 3 logs. | — |
| **1** | Find the script folder | 🟠 `resolve_dep_root cms-enrichment` | Finds `ENRICH_ROOT` (versioned or direct install) | — |
| **2** | Read the parsed ticket | 🟠 `run_completeness_check.py KEY --pass 1` | Uses the parsed ticket **including Stage 2 corrections** | Reads `index.json` → `parsed` |
| **3** | Check 12 fields | 🟠 Script | **Critical:** description (empty → missing; too short → partial), environment, issue type. **Important:** customer reference ID, affected system, organisation, cross-references. **Informational:** attachments (counts by type), log files, incident ID, contact person, feature flags. | — |
| **4** | Build summary | 🟠 Script | `critical_missing` = critical fields missing **or** partial; `important_missing` = important fields missing; `passed` = true **unless a critical field is completely missing** | — |
| — | Result code | 🟠 Script | **0** → saved. **1** → no ticket number → usage help. **2** → no parsed ticket → "Run jira-issue-fetcher first". | — |
| **5** | Save checklist | 🟠 Script | Saves the result (also printed, with "Saved to <path>") | 🟢 `intake_checklist_KEY_pass1.json` (label `cms-incident-intake-checklist#checklist-v1`) |
| **6** | Read checklist | 🔵 Intake manager | Opens the saved file | Reads the checklist |
| **7** | Show result | 🔵 Intake manager | Table **Field / Importance / Status / Detail** + "N critical missing, M important missing, pass/fail". **Numbers come from the script's summary; the AI never recalculates them.** → Stage 6 | — |

### Parse-ticket and completeness checks in Part 7

| Check | Here? | In short |
|---|---|---|
| 🟣 **Parse-ticket check** | ❌ No | No `--verify-shape` in Stage 5. Code **2** only means the parsed ticket **is missing**; it does not check its shape. |
| **12-field completeness check** | ✅ Yes (steps 2 to 5) | Reads the **parsed ticket** (cleaned + Stage 2 corrections), **not** the raw `fields.json`. Answers: **"Does the ticket have enough information to investigate?"** |

**How this differs from the Part 4 completeness check:**

| | Part 4 (fetcher, Phase 2) | Part 7 (Stage 5) |
|---|---|---|
| Who runs it | Fetcher worker (Haiku) | `run_completeness_check.py` (script only) |
| Reads | `fields.json` (raw Jira fields) | `index.json` → parsed ticket |
| Checks | Required / recommended / optional Jira fields | 12 investigation fields (critical / important / informational) |
| Question | "Did the download work?" | "Is there enough information to investigate?" |
| Saves to | `index.json` → reflection | `intake_checklist_KEY_pass1.json` |
| Used by | Intake acceptance check | Stage 6, pass 2, triage Wave 1 |

---


# Summary: All Parse-Ticket Checks and Completeness Checks in Intake

### Parse-ticket checks (`parse_ticket.py KEY --verify-shape`)

All of them ask the same question: **"Is the parsed ticket built correctly (by the script, not by hand)?"** They differ in **who runs them**, **when**, and **what they guard against**.

| # | Where | Run by | When | Guards against |
|---|---|---|---|---|
| 1 | Part 2, Phase 1 | `fetch_issue.py` itself | Right after saving | A **bad save**. Fails with code **7**. |
| 2 | Part 3, Phase 1b | Fetcher worker | **Before** adding to the parsed ticket | Parsing **not really happening** (CMS-9016). Can **rebuild**. |
| 3 | Part 4, Phase 2 | Fetcher worker | **After** Phase 1b changes | The ticket going wrong **during enrichment**; also checks **format labels** on all tickets. Still failing → `passed = false`. |
| 4 | Part 5, acceptance check | Intake manager | After the worker's message | A worker **hand-writing** the parsed ticket and **reporting success** (CMS-9015, CMS-8978). Retry **once**, then **stop**. |

**Stage 2 (Part 6)** is **not** a shape check. It is a **content review**: are **environment** and **organisation** filled in?

### Completeness checks

| | Field completeness (Part 4) | 12-field checklist (Part 7) |
|---|---|---|
| Run by | Fetcher worker | `run_completeness_check.py` (script only) |
| Reads | `fields.json` (raw Jira fields) | Parsed ticket in `index.json` |
| Question | "Did the download work?" | "Is there enough information to investigate?" |
| Saves to | `index.json` → reflection | `intake_checklist_KEY_pass1.json` |
