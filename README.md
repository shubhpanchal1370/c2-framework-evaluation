\# C2 Framework Evaluation — MITRE ATT\&CK Evidence Repository



This repository contains the experimental evidence supporting the research project \*\*"Empirical ATT\&CK Capability Comparison of Modern C2 Frameworks."\*\*



The study evaluates four open-source Command and Control (C2) frameworks against a selected set of MITRE ATT\&CK Enterprise techniques in a controlled Windows laboratory environment.



\## Evaluated C2 Frameworks



The following frameworks were evaluated:



\- Adaptix

\- Mythic with the Apollo Windows agent

\- Sliver

\- Havoc with the Demon Windows agent



\## Evaluation Scope



The final evaluation consists of:



\- \*\*71 MITRE ATT\&CK technique entries\*\*

\- \*\*4 C2 frameworks\*\*

\- \*\*284 framework–technique evaluation cases\*\*



Each case was assigned one of four outcome classifications:



| Classification | Meaning |

|---|---|

| \*\*B\*\* | Built-in capability successfully demonstrated |

| \*\*E\*\* | Extension, BOF, module, or comparable extension capability successfully demonstrated |

| \*\*F\*\* | Capability was actually attempted but execution failed |

| \*\*N\*\* | Framework does not support the evaluated technique |



The distinction between \*\*F\*\* and \*\*N\*\* is important. An \*\*F\*\* result represents an observed execution failure after an actual attempt. An \*\*N\*\* result represents lack of framework support and is not interpreted as an unsuccessful test.



\## Evidence



The experimental evidence is organized according to the ATT\&CK tactical areas used during the evaluation.



The current evidence documents are:



| Evidence Document | Scope |

|---|---|

| `Execution.docx` | Execution techniques |

| `Persistence.docx` | Persistence techniques |

| `Privilege escalation.docx` | Privilege escalation techniques |

| `Defense evasion.docx` | Defense evasion techniques |

| `Credential access.docx` | Credential access techniques |

| `Discovery.docx` | Discovery techniques |

| `Lateral movement.docx` | Lateral movement techniques |

| `Collection.docx` | Collection techniques |

| `Command \& control.docx` | Command and Control techniques |

| `Exfiltration.docx` | Exfiltration techniques |



The Word documents contain the experimental notes, command outputs, screenshots, observations, and supporting evidence collected during the evaluation.



\## Evidence Interpretation



Evidence was collected during controlled experiments using a common Windows endpoint and a separate Kali Linux C2 host.



For successful capabilities, evidence was used to verify that the relevant functionality was executed successfully.



For extension-based capabilities, the evidence identifies the relevant extension, BOF, module, or comparable mechanism used to provide the capability.



For failed cases (\*\*F\*\*), the evidence records the attempted operation and the observed failure. These cases are intentionally distinguished from unsupported cases (\*\*N\*\*).



For unsupported cases (\*\*N\*\*), the classification represents the absence of framework support for the evaluated technique rather than an unsuccessful execution attempt.



\## Experimental Environment



The primary target environment consisted of a Windows endpoint used as the common evaluation platform.



The C2 infrastructure was hosted on a Kali Linux system. Framework-specific communication mechanisms and agent implementations were retained rather than artificially standardizing the C2 architecture across frameworks.



The evaluated configurations were:



| Framework | Agent | C2 Configuration |

|---|---|---|

| Adaptix | Adaptix agent | HTTP |

| Mythic | Apollo | HTTP |

| Sliver | Sliver implant | HTTP / mTLS / DNS |

| Havoc | Demon | HTTPS |



Detailed environment and framework configuration information is documented in the associated thesis.



\## Relationship to the Thesis



This repository serves as the \*\*experimental evidence repository\*\* for the thesis.



The thesis presents the methodology, consolidated evaluation matrix, comparative analysis, discussion, and conclusions. The repository provides the underlying experimental artifacts supporting those results.



Because the complete evidence set contains a large number of screenshots and command outputs, the thesis does not reproduce every screenshot. Instead, the thesis provides selected representative evidence and references this repository for the complete supporting material.



The repository therefore provides an evidence-traceability path:



```text

MITRE ATT\&CK Technique

&#x20;       |

&#x20;       v

Framework Evaluation

&#x20;       |

&#x20;       v

B / E / F / N Classification

&#x20;       |

&#x20;       v

Experimental Evidence

&#x20;       |

&#x20;       v

Evidence Document / Screenshot / Output

```



\## Reproducibility



The evidence in this repository is intended to support verification and reproducibility of the experimental evaluation.



The evaluation was performed in a controlled laboratory environment. Framework versions, agent versions, communication configurations, and experimental procedures are documented in the thesis.



The evidence repository should be considered together with the methodology described in Chapter 3 and the experimental environment described in Chapter 4 of the thesis.



\## Research Scope



The results in this repository should not be interpreted as a complete measurement of all capabilities of the four C2 frameworks.



The evaluation is limited to the selected 71 MITRE ATT\&CK technique entries and the controlled experimental environment used in the study.



Accordingly, an \*\*N\*\* result means that the evaluated framework did not support the selected technique within the defined evaluation scope. It does not imply that the framework has no functionality in related areas.



Similarly, the successful capability counts represent coverage within the selected evaluation scope rather than an overall ranking of C2 frameworks.



\## Repository Contents



```text

c2-framework-evaluation/

|

├── README.md

├── c2\_attck\_coverage.csv

|

├── Collection.docx

├── Command \& control.docx

├── Credential access.docx

├── Defense evasion.docx

├── Discovery.docx

├── Execution.docx

├── Exfiltration.docx

├── Lateral movement.docx

├── Persistence.docx

└── Privilege escalation.docx

```



\## Citation



This repository accompanies the research project:



\*\*Empirical ATT\&CK Capability Comparison of Modern C2 Frameworks\*\*



The repository is maintained as supporting experimental material for academic research at the National Forensic Sciences University.



\## Disclaimer



All experiments were conducted in a controlled laboratory environment for academic cybersecurity research and evaluation purposes.



The artifacts in this repository are provided to support research reproducibility, capability analysis, and defensive security understanding.

