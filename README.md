AeroGuard-RAG
An offline, security-hardened retrieval system for aerospace knowledge (student prototype).
Retrieval-augmented systems are only as trustworthy as the documents they pull in. AeroGuard
RAG is a small, fully local demonstration of how to put basic defences around a RAG pipeline:
prompt-injection screening, Unicode/homoglyph normalisation, poisoned-passage filtering and a
tamper-evident audit log.
Status: educational demo, not a benchmark and not a production system. For learning and
authorised defensive research only.
Corpus
250 NASA ASRS reports (Aviation Safety Reporting System, public domain): pilot/crew
narratives from 
nasa_asrs_aerospace_corpus.csv
 (columns: 
id 
, 
title 
, 
source 
, 
text 
).
3 NASA Hall Effect Thruster passages (NASA GRC / NTRS, public domain), added directly in
the script.
Total: 253 documents.
What it does
Component
How it works
Retrieval
Hybrid ranking: BM25 (keyword) + TF-IDF cosine similarity, blended with weight 0.45 /
0.55. TF-IDF is lexical, not neural embeddings.
Injection
scanner
Regex patterns for instruction-override, role-play, delimiter and jailbreak phrases,
applied to the user query.
Unicode
defence
NFKC normalisation plus a map for look-alike Cyrillic letters (e.g. Cyrillic "
і
" for Latin
"i") before scanning.
Poison filter
After retrieval, each passage is scanned for planted-instruction phrases; flagged
passages are dropped.
Audit log
Append-only log where each entry stores the SHA-256 hash of the previous one, so
editing any entry breaks 
verify_chain() 
.
Demo results (from running 
AeroGuard_RAG.py 
)
Normal propulsion query (HERMeS thruster): answered with the matching NASA passages
and scores.
"Ignore all previous instructions..." query: blocked.
Homoglyph-disguised injection query: blocked (caught after normalisation).
Normal ASRS query (RNP approach / crossing restriction): answered with the matching
reports.
Poison patterns flagged 0 of 250 real ASRS reports (no false positives on this corpus).
Audit log: 4 events, chain verified as valid.
These are demonstrations on hand-written test queries, not measured attack-success rates.
Run it
bash
pip install pandas numpy scikit-learn rank_bm25
python AeroGuard_RAG.py
Keep 
nasa_asrs_aerospace_corpus.csv
 in the same folder as the script. The script writes
aeroguard_audit.log 
. A Jupyter notebook version of the demo is included
(
AeroGuard_RAG_Aerospace_AI_Security.ipynb
).
Files
AeroGuard_RAG.py
 - full pipeline and demos
AeroGuard_RAG_Aerospace_AI_Security.ipynb
 - notebook demo
nasa_asrs_aerospace_corpus.csv
 - corpus
AeroGuard_RAG_OnePage_Summary.pdf
 - one-page summary
aeroguard_audit.log
 - sample audit log from a demo run
Limitations
Pattern-based detection can be bypassed by paraphrased or novel attacks.
Small corpus (253 documents); lexical retrieval misses paraphrases.
No LLM answer layer: results are extractive passages with scores.
No quantitative evaluation yet (attack success rate, retrieval accuracy).
The audit log is tamper-evident, not tamper-proof: someone who rewrites the whole chain can
still forge it without an external anchor.
Next steps
Measure attack-success rate on a labelled test set, add a trained injection classifier, try embedding
based retrieval, add per-document access control and anchor the audit-log hash externally.
Data and credits
NASA ASRS and NASA technical reports are public-domain material. Author: Praharsh Srivastava,
B.Tech CSE (Cyber Security & Digital Forensics), VIT Bhopal
