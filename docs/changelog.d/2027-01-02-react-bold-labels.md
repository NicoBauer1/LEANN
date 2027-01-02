## 2027-01-02: Read ReAct labels written in Markdown bold

- `leann react` lost the answer when the model wrote its labels in bold. A reply with
  `**Action:** Final Answer: ...` returned the model's reasoning and dropped the answer, and
  `**Action**: leann_search("...")` ended the run without a search.
- The agent now reads `Thought:`, `Action:` and `Final Answer:` in bold as well, with the colon
  inside or outside the asterisks.
