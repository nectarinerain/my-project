#### So far, at the Experimental Compulational Linguistics Ensemble (ECOLE) Lab, I worked on a research project focused on extracting numerical expressions (especially proportions and quantities) from natural language text. The goal was to build a preprocessing pipeline that could support downstream tasks like risk modeling, interpretability, and linguistic pattern analysis.

✅ My Contributions

Hedge Layer Design:
Implemented logic to detect linguistic hedges surrounding numerical expressions (e.g., almost, around, at least, fewer than), inspired by works like Dubois (1987) and Crystal (1988).

Span-Based Extraction:
Developed functions to locate numerical expressions and expand their spans based on nearby modifiers, using tokenization and pattern matching.

Regex + Token Approach:
Built _attach_hedge and related helper functions to connect expressions to their modifying context rather than capturing numbers in isolation.

Edge Case Planning:
Began addressing issues like eliminating time/measurement expressions from extraction (e.g., "3pm" or "2 hours") to improve precision.

🛠 Methods & Tools

Python (regex, string span logic)

Custom tokenization utilities

Annotation-driven debugging & iterative testing

🔍 Research Goal

To enhance NLP pipelines by linking numerical claims in text to the degree of certainty or approximation communicated by surrounding language—leveraging linguistic theory and computational methods.
