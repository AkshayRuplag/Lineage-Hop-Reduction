# Universe-Scope Lineage — Design Proposal

**Status:** DRAFT for approval — no code has been changed.
**Scope:** EDW lineage pipeline (`RSLI-DataLineage-VDI`) → feeds Neo4j GraphRAG knowledge platform; stitched with the Data Lake (DL) lineage.

---

## 1. Why this document

The EDW lineage was built for **hop-reduction optimization**: start at 33 RPT tables and walk *backwards* to the EDW stage tables. That scope was correct for that goal.

The goal has changed. The graph is now a **knowledge platform**: users ask lineage questions from *any* point (any table, column, job), and the pipeline will run **periodically**. Stitching the EDW lineage with the DL lineage exposed gaps that come directly from the RPT-rooted scope.

| Fact (from `edw_join_summary.md` / `edw_join_tables.csv`) | Count |
|---|---|
| Tables the DL writes into EDW | 149 (136 STG, 12 DIM, 1 REF) |
| Distinct STG tables the EDW lineage reads | 89 |
| …of which written by the DL | 71 |
| …of which not written by the DL | 18 |
| DL-written tables not used by the EDW lineage | 71 (65 STG + 5 DIM + 1 REF) |

---

## 2. Current approach (as-is)

```mermaid
flowchart LR
    subgraph IN["Inputs - scoped to the RPT closure"]
        T["TIDAL dump<br/>2,705 jobs"]
        D["DIFW_Query_Results<br/>root_jobs = 33 RPT roots"]
        M["All_Metadata and<br/>Lineage_Expansion_Metadata<br/>PL/SQL only for RPT closure"]
        S["shell_scripts"]
    end

    subgraph ETL["tidal_shell_combiner.py"]
        R["RPT_ROOT_JOBS<br/>33 hardcoded roots"]
        B["Backward BFS<br/>_DL_ jobs skipped"]
        F["Forward BFS<br/>from the same 33 roots"]
        N["attribute_main.xlsx<br/>241 jobs"]
    end

    G[("Neo4j<br/>load_graph.py")]

    T --> R
    D --> R
    R --> B
    R --> F
    M --> B
    S --> B
    B --> N
    F --> N
    N --> G

    DLX["DL lineage<br/>dl_attribute_main.csv<br/>1,361 jobs"] -. "stitch check only" .-> G

    classDef gap fill:#ffd6d6,stroke:#c00,color:#600;
    class R gap;
```

**Key properties of the current design**

* **Filter = RPT roots.** `RPT_ROOT_JOBS` decides which jobs exist in the data.
* **Traversal is done in ETL**, not in the graph (backward BFS, forward BFS from RPTs only).
* **Source code is collected per RPT closure**, so jobs outside it have no PL/SQL on disk.
* **`_DL_` jobs are traversed but dropped**, so the EDW graph ends at the EDW stage.
* **DL is a separate, parallel lineage**; the join is only checked in a script, not built into the pipeline.

---

## 3. Gaps found

```mermaid
flowchart TB
    subgraph DLSIDE["Data Lake lineage - complete to source"]
        DL1["Source"] --> DL2["Landing"] --> DL3["Harmonized"] --> DL4["Conformed"] --> DL5["LoadReady"]
    end

    DL5 -->|"149 EDW tables written"| STG

    subgraph EDWSIDE["EDW lineage - RPT closure only"]
        STG["STG tables"]
        STGIN["89 STG read<br/>71 from DL"]
        STGOUT["65 STG + 5 DIM + 1 REF<br/>written by DL, no EDW reader found"]
        FCT["FCT / DIM"]
        RPT["33 RPT tables"]
        STG --> STGIN --> FCT --> RPT
        STG -.-> STGOUT
        STGOUT -. "GAP 1: no readers" .-> X1["Unknown downstream"]
    end

    EDWDL["EDW_to_Datalake jobs<br/>35 jobs, 57 EDW tables read"] -. "GAP 4: not in EDW graph" .-> FCT
    NODIF["48 of 152 DIFW jobs<br/>not in attribute_main"] -. "GAP 2" .-> STGOUT
    EDWJOB["197 of 419 EDW TIDAL jobs<br/>not in attribute_main"] -. "GAP 3" .-> FCT

    classDef gap fill:#ffd6d6,stroke:#c00,color:#600;
    class STGOUT,X1,EDWDL,NODIF,EDWJOB gap;
```

| # | Gap | Evidence | Root cause in current design |
|---|---|---|---|
| 1 | **DL-written STG/DIM/REF with no EDW reader** | 65 STG + 5 DIM + 1 REF (`DL_ONLY_NOT_IN_EDW`) | Readers are not upstream of any of the 33 RPT roots, so they are never reached by backward BFS |
| 2 | **DIFW jobs missing** | TIDAL has 152 DIFW jobs; 104 are in `attribute_main` | `DIFW_tidal_lineage_query.sql` starts from a hardcoded `root_jobs` list and a recursive `DepChain`. DIFW passes only a job key in TIDAL PARAMS, the `src~tgt` tables live in `ATOMIC.PRCS_GRP_DATAINGESTION_PARAM_R` — so table names cannot be found by searching TIDAL (only 3 of 71 appear by name) |
| 3 | **Non-DIFW EDW jobs missing** | TIDAL has 419 EDW jobs; 197 are not in `attribute_main` | Same RPT-closure filter; PL/SQL was only requested for that closure, so there is nothing to parse (only 1–5 of the 71 tables appear in any local SQL) |
| 4 | **EDW → DL direction missing** | 35 `EDW_to_Datalake` jobs; 57 EDW tables read by them | `_DL_` jobs are skipped; forward BFS starts only at RPTs |
| 5 | **Column mismatches at the join** | 5 tables / 9 columns the EDW reads that the DL does not load (`edw_join_columns.csv`) | Never detected inside the pipeline, only by an ad-hoc script |
| 6 | **"Unused" vs "not analyzed" is ambiguous** | DL-only STG tables look unused in the graph | No coverage property on Table nodes; a Q&A agent would answer "no consumer" when the truth is "not analyzed" |
| 7 | **Not built for periodic refresh** | RPT list and source files are curated by hand | No change detection on the source side, no universe inventory, no QA gate for the join |

---

## 4. Proposed approach — universe scope

**Principle:** extract *facts* for the whole platform; let the graph answer *questions*.

* **Scope by universe, not by target.** Every enabled EDW job in TIDAL + every DL job. RPT roots become a **tag**, not a filter.
* **Emit job → table facts** (reads / writes / column mapping). Backward, forward, and any-point traversal happen in Neo4j at query time.
* **Use systems of record** (TIDAL, the DIFW param table, the Oracle dictionary) instead of per-request file drops.
* **Incremental and self-checking**: hash-based re-parse, change-only graph load, QA gates on the join.

```mermaid
flowchart LR
    subgraph SRC["Systems of record - periodic snapshots"]
        T["TIDAL full export<br/>jobs, deps, CMD, PARAMS, enabled"]
        P["DIFW param table<br/>ALL enabled rows<br/>PRCS_GRP_DATAINGESTION_PARAM_R"]
        O["Oracle dictionary<br/>ALL_SOURCE, ALL_DEPENDENCIES<br/>LAST_DDL_TIME"]
        DLJ["DL job parse<br/>dl_attribute_main.csv"]
    end

    subgraph PIPE["Pipeline - universe mode"]
        INV["1. Inventory<br/>all enabled EDW jobs<br/>plus DL jobs"]
        PARSE["2. Incremental parse<br/>Gudu and LLM<br/>only changed objects by hash"]
        COMB["3. Combine<br/>scope = universe<br/>tags: RPT_TAGS, PLATFORM, LAYER"]
        STITCH["4. Stitch EDW and DL<br/>canonical TABLE id<br/>EDP_DL_EDW jobs as join points"]
        QA["5. QA gates<br/>join report, coverage,<br/>row-count regression"]
    end

    G[("Neo4j<br/>changed-only load<br/>retire disabled jobs")]
    Q["GraphRAG Q and A<br/>any-point lineage"]
    HOP["Hop-reduction stages 8-10<br/>filter SCOPE = RPT<br/>outputs unchanged"]

    T --> INV
    P --> INV
    O --> PARSE
    DLJ --> STITCH
    INV --> PARSE --> COMB --> STITCH --> QA --> G --> Q
    COMB --> HOP

    classDef new fill:#d6f5d6,stroke:#2a7,color:#063;
    class INV,PARSE,COMB,STITCH,QA,P,O new;
```

---

## 5. How the proposal closes each gap

```mermaid
flowchart LR
    subgraph GAPS["Gaps today"]
        G1["1. DL-only STG/DIM<br/>no readers"]
        G2["2. 48 DIFW jobs missing"]
        G3["3. 197 EDW jobs missing<br/>no PL/SQL on disk"]
        G4["4. EDW to DL direction"]
        G5["5. Column mismatches"]
        G6["6. Unused vs not analyzed"]
        G7["7. Manual, not periodic"]
    end

    subgraph FIX["Universe design"]
        F1["Universe inventory<br/>no root filter"]
        F2["Unscoped DIFW export<br/>from param table"]
        F3["Bulk ALL_SOURCE pull<br/>plus hash-based re-parse"]
        F4["Stop dropping _DL_ and EDW_to_Datalake jobs<br/>emit as normal Job rows<br/>no ontology change"]
        F5["Join QA gate<br/>column-level check each run"]
        F6["Table.lineage_coverage<br/>COMPLETE, WRITER_ONLY,<br/>READER_UNKNOWN"]
        F7["Snapshots, change detection,<br/>changed-only graph load"]
    end

    G1 --> F1
    G2 --> F2
    G3 --> F3
    G4 --> F4
    G5 --> F5
    G6 --> F6
    G7 --> F7
    F1 --> OUT["Complete, queryable graph<br/>with explicit coverage"]
    F2 --> OUT
    F3 --> OUT
    F4 --> OUT
    F5 --> OUT
    F6 --> OUT
    F7 --> OUT

    classDef gap fill:#ffd6d6,stroke:#c00,color:#600;
    classDef fix fill:#d6f5d6,stroke:#2a7,color:#063;
    class G1,G2,G3,G4,G5,G6,G7 gap;
    class F1,F2,F3,F4,F5,F6,F7,OUT fix;
```

### Before / after on the same question

> *"Where is `STG_CENSUS_DETAIL_R` used?"*

| | Current | Proposed |
|---|---|---|
| Graph answer | Table exists (from DL), no reader → "not used" | Reader job found via DIFW param table → FCT/DIM → RPT (if any) |
| If truly unused | Same wrong-looking answer | `lineage_coverage = COMPLETE`, zero consumers → "confirmed unused" |
| If reader code not yet received | Same as above | `lineage_coverage = READER_UNKNOWN` → "analysis pending", with package names to request |

---

## 6. Design details

### 6.1 Scope modes (combiner)

| Mode | Behaviour | Use |
|---|---|---|
| `--scope rpt` (default, today) | Identical to current: 33 roots, backward + forward | Hop-reduction stages 8–10; regression baseline |
| `--scope universe` | Seeds = every enabled EDW job; BFS only to compute depth/tags, not to filter | Graph load |

* `RPT_ROOT_JOBS` stays; it drives the `RPT_TAGS` column (a job may belong to several RPTs).
* `attribute_main` already de-duplicates across `ROOT_JOB`/`RPT_TABLE`, so universe rows map onto the same 13-column grain with no loader change beyond new optional properties.
* Output goes to **separate files** in universe mode (`*_universe.*`); existing 33-RPT outputs are not overwritten.

### 6.2 New / changed inputs

| Input | Change | Owner |
|---|---|---|
| `DIFW_tidal_lineage_query.sql` → **new unscoped variant** | Remove `root_jobs`/`DepChain`; read all `F_ENABLE_FLAG_R='Y'` rows from `ATOMIC.PRCS_GRP_DATAINGESTION_PARAM_R`; join to TIDAL via `p_job_name` + source system; columns from `ALL_TAB_COLUMNS` as today | You run, export to `input/` |
| TIDAL export | Full dump incl. `ENABLED(Yes/No)`; keep the dated snapshot | You |
| PL/SQL source | One bulk extract of `ALL_SOURCE` (+ `LAST_DDL_TIME`, `ALL_DEPENDENCIES`) for group schemas, replacing per-request drops | You / DBA |
| DL lineage | `dl_attribute_main.csv`, `dl_tidal_dependency.csv` as-is | Existing |

### 6.3 Graph model additions (optional properties; no new node types)

| Node | New property | Values |
|---|---|---|
| Job, CodeUnit, Table | `platform` | `EDW`, `DL` |
| Job, Table | `layer` | DL layer label, or EDW layer (STG/DIM/FCT/RPT/REF) |
| Job | `source_system`, `status` | from DL / TIDAL enabled flag |
| Job, Table | `rpt_tags` | list of RPT tables the object contributes to |
| Table | `lineage_coverage` | `COMPLETE`, `WRITER_ONLY`, `READER_UNKNOWN`, `NO_CODE` |
| all | `last_seen_run` | run id/date (for retiring stale nodes) |

Table identity stays `TABLE|<UPPER_NAME>` (schema stripped) on both platforms so DL and EDW nodes merge naturally; `EDP_DL_EDW_*` jobs are the explicit join points.

### 6.4 Incremental refresh

1. Snapshot inputs with a run id.
2. Hash each PL/SQL object / SQL file (DL already has `SQL_FILE_SHA256`); skip Gudu + LLM for unchanged hashes (the LLM stage is the cost driver).
3. Build `changed_objects` (already supported by `load_graph.py` `read_changed_objects` / `delete_changed_objects`) and reload only those.
4. Mark jobs absent from TIDAL or `ENABLED=No` as retired; remove or flag nodes whose `last_seen_run` is stale.

### 6.5 QA gates (fail the run or warn)

* Join report (`edw_join_tables.csv` logic) each run: `DL_ONLY_NOT_IN_EDW` and `EDW_ONLY_NOT_FROM_DL` counts must not increase unexplained.
* Column-level check (`edw_join_columns.csv` logic): EDW-read columns the DL does not load.
* Row-count regression for the 33-RPT subset: must equal the current baseline.
* Coverage summary: tables per `lineage_coverage` value.

---

## 7. Phased rollout

| Phase | Deliverable | Changes code? | Gate |
|---|---|---|---|
| **0** | This design (approval) | No | Sign-off |
| **1** | Unscoped DIFW SQL (new file) + reader-report script (read-only): per seed table → reader jobs → `DIFW_READER` / `NEEDS_PLSQL_REQUEST` / `NO_READER_FOUND`; 18 EDW-only tables reported separately | New files only | Report reviewed |
| **2** | Combiner `--scope universe` + `RPT_TAGS`; separate output files; 33-RPT regression check | `tidal_shell_combiner.py`, `run_pipeline.py`, `config.py` | Regression identical for `--scope rpt` |
| **3** | Bulk PL/SQL extract ingestion + hash-based incremental parse | Stage 2/4 wrappers | Re-run cost drops on second run |
| **4** | Stitch stage + QA gates + coverage property | New stage script | Join report in CI of each run |
| **5** | Graph loader (GraphRAG repo): new properties, retire stale nodes, merge DL files | `load_graph.py` | Cypher spot checks |

---

## 8. Risks and trade-offs

| Risk | Mitigation |
|---|---|
| More objects → more Gudu/LLM cost | Hash-based incremental parse; first full run is the one-time cost |
| Larger `attribute_main` / Neo4j load time | Measure on first universe run; changed-only loads afterwards |
| Name-based matching of non-DIFW readers is weak | Prefer `ALL_DEPENDENCIES` / parsed code over job-name heuristics; label confidence |
| DL and EDW name collisions (same STG in several source systems) | Keep `source_system` on Job; table identity stays name-based |
| Hop-reduction outputs accidentally change | `--scope rpt` stays default; regression gate in phase 2 |

## 9. Decisions needed from you

1. Approve **universe scope** as the target (RPT = tag).
2. Confirm phase 1 first (new unscoped DIFW SQL + reader report; you run the SQL).
3. Confirm separate `*_universe.*` output files in phase 2 (existing outputs untouched).
4. Confirm bulk `ALL_SOURCE` pull is feasible (or who to ask) for phase 3.
5. Confirm graph-loader changes (GraphRAG repo) are deferred to phase 5.
