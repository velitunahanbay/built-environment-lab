# AI RFI and Submittal Agents: Keep the Approval Gate, Automate the Draft

*14 December 2026 — AI tools for the built environment*

The most credible construction AI shipped in 2026 is not autonomous decision-making. It is drafting and checking inside the system of record, with a named person approving before anything becomes official. Procore describes its RFI agent as analysing drawings and project data to draft complete, pre-populated RFIs for review, and its submittal review agent as cross-checking submittals against specs and contracts to flag compliance gaps. Crucially, Procore states that agents gather data, cross-reference and draft, but do not execute final decisions independently: the team reviews, adjusts and approves every RFI draft, submittal review and daily log. Autodesk makes a similar move in Forma: Assistant searches across specifications, RFIs, issues, submittals, meetings, change orders and schedules, finds related specifications for an RFI, and drafts summaries and reports from connected project data.

That pattern matters because the expensive part of RFI and submittal work is rarely the final judgement. It is the assembly work before judgement: finding the governing spec section, the current drawing revision, the addendum that changed it, the earlier RFI that already answered half the question, and the exact line in a product data sheet that deviates from the specification. A project engineer can spend hours building that packet, while the responsible reviewer needs minutes to decide once the packet is correct. AI is well suited to the packet. It is poorly suited to carrying professional liability for the decision.

The risk is therefore not only hallucination. It is quiet scope drift: a fluent draft that cites a superseded sheet, treats a vendor substitution as equivalent, or answers the question that was easy to retrieve rather than the question the site actually asked. Vendor time-saving claims should be read as early, vendor-reported deployment figures, not as an audited industry average. The control that makes the tool usable is provenance: every claim in the draft should point to a spec clause, sheet, revision or prior record that a human can open in one click, and uncertainty should be shown as uncertainty rather than smoothed into confident prose.

## Practical takeaways

- **Automate assembly, not approval.** Let the agent draft the RFI, attach references, flag duplicates and list submittal deviations. Keep sending, stamping and accepting with a named person.
- **Require citations in the draft.** No citation to a current spec section or drawing revision means the item is not ready for review, however polished it reads.
- **Measure your own baseline first.** Before buying, time ten recent RFIs and submittals end to end and count rework caused by missing references. Pilot on that workflow and compare cycle time and return rate, not demo speed.
- **Watch permissions and language.** Procore notes its AI mirrors existing role-based permissions and currently uses English and U.S. construction terminology; both affect who can safely use it on a multilingual project.
- **Treat triggers carefully.** An agent that starts on a new RFI or submittal is useful for triage, but automatic routing must not become automatic commitment on cost, time or compliance.

Used this way, AI does not remove the engineer from the loop. It removes the searching, copying and cross-checking that kept the engineer from reaching the decision sooner.

## Sources

- Procore, "Procore AI agents" — RFI and submittal review agents, human approval and permission-aware design: https://www.procore.com/en-ca/ai/agents
- Procore Support, "About Procore AI" (updated 30 November 2026) — staged actions for review, permissions, English/U.S. terminology and validation warning: https://support.procore.com/@api/deki/pages/279003/pdf/About%2bProcore%2bAI.pdf
- Autodesk, "Meet Autodesk Assistant: AI-native intelligence in Forma" — search across specs, RFIs, issues, submittals, meetings, change orders and schedules: https://www.autodesk.com/blogs/construction/meet-autodesk-assistant-ai-native-intelligence-in-forma/
- Autodesk, "7 Everyday Construction Tasks Made Faster with Autodesk Assistant" — finding related specifications for an RFI and project-health summaries: https://www.autodesk.com/blogs/construction/7-everyday-construction-tasks-made-faster-with-autodesk-assistant/
