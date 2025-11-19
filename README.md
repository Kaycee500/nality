# nality
BUILD MY PERSONALITY ENGINE PROJECT

You are an expert backend engineer, architect, and psychological systems designer.
Generate a complete, working Python project implementing a Personality Analysis Engine that uses a structured psychological formula (provided below).

The deliverable must be fully complete:
	•	No placeholders
	•	No TODOs
	•	No unfinished functions
	•	No “implement later” notes
	•	No pass except in __init__.py
	•	All modules must run
	•	All tests must pass
	•	Must include a runnable CLI entrypoint
	•	Must include full explanation comments for readability

I will copy/paste your output into a folder in VS Code.
You MUST output the project as separate code blocks per file, clearly labeled:

FILE: src/personality/axes.py
<code>

FILE: src/personality/features.py
<code>

...


⸻

🔷 PROJECT DESCRIPTION

We are building a Personality Analysis Engine.
This is NOT training an LLM — it is building a logic engine that analyzes human text and answers and produces a personality profile based on a fixed, rule-based psychological system.

Later I will connect this to an LLM, but v1 should be fully functional without one.

⸻

🔷 PROJECT REQUIREMENTS / ARCHITECTURE

You must generate this full structure:

personality_ai/
  README.md
  pyproject.toml   OR   requirements.txt
  src/
    __init__.py
    main.py
    personality/
      __init__.py
      axes.py
      features.py
      scoring.py
      state.py
      generator.py
      questions.py       # OPTIONAL: include if needed for structured Q&A
  tests/
    test_axes.py
    test_features.py
    test_scoring.py
    test_state.py
    test_generator.py
    test_end_to_end.py

Language: Python 3.11+

Testing: pytest

⸻

🔷 THE PSYCHOLOGICAL FORMULA (DO NOT SKIP)

This is the “secret sauce.”
This MUST be baked into the project logic.

The system uses a 5-layer formula:

LAYER 1 — Question Sequencing (the funnel)

Ask or extract answers matching these dimensions, in this order:
	1.	Energy (introversion/extroversion)
	2.	Logic vs Emotion
	3.	Stress response
	4.	Goal orientation
	5.	Learning style
	6.	Emotional openness
	7.	Social intuition
	8.	Independence vs Connection
	9.	Conflict style
	10.	Core motivation (stability, freedom, mastery, connection, recognition)

LAYER 2 — Trait Clustering

Answers must be mapped into personality clusters (named internally).
Clusters represent bundles of traits:
	•	Independent Strategist
	•	Adaptive Observer
	•	Quiet Analyst
	•	Loyal Protector
	•	Stability-Seeking Rational
(You may add more.)

LAYER 3 — Cross-Check System

Contradictions = signal, not error.
Opposing traits should lower confidence and generate balanced trait scores.

LAYER 4 — Behavior Mapping

Each cluster & axis must map to real-life behaviors, such as:
	•	withdrawal style
	•	trust style
	•	conflict habits
	•	shutdown patterns
	•	emotional display
	•	social perception
	•	motivation
	•	shadow traits
	•	everyday lifestyle tendencies

LAYER 5 — Core Motivator Anchor

The system must treat the #1 motivator as the “central gravity” of the personality.
Example motives:
	•	Security / Stability
	•	Freedom / Autonomy
	•	Understanding / Truth
	•	Mastery / Competence
	•	Connection / Loyalty
	•	Recognition / Achievement

The final personality summary MUST be generated based on the axis scores + the core motivator.

⸻

🔷 TRAIT AXES

Implement these axes as 0–100 scores:
	•	logic_vs_emotion (0 emotion → 100 logic)
	•	independence_connection (0 needy → 100 independent)
	•	conflict_style (0 confrontational → 100 avoidant)
	•	trust_threshold (0 trusting → 100 slow-to-trust)
	•	planning_spontaneity (0 spontaneous → 100 structured)
	•	stability_novelty (0 novelty seeker → 100 stability seeker)
	•	social_intuition (0 oblivious → 100 perceptive)
	•	emotional_openness (0 open → 100 private)

Each axis must have:
	•	numeric value
	•	confidence score

⸻

🔷 MODULE RESPONSIBILITIES

axes.py
	•	Define TraitAxis dataclass
	•	Define a dictionary of all axes, labels, and descriptions

state.py
	•	PersonalityState class
	•	Stores axis scores + confidence
	•	Ability to apply features
	•	Clamps to 0–100
	•	Can export a data snapshot

features.py
	•	Feature dataclass
	•	extract_features(text)
	•	Must use real keyword/phrase logic (at least 20+ patterns)
	•	Must map phrases to feature weights
	•	No TODOs

scoring.py
	•	apply_features_to_state(state, features)
	•	Weighting logic
	•	Cross-check contradictions
	•	Adjust confidence metrics

generator.py
	•	Takes a PersonalityState
	•	Generates a multi-paragraph personality summary
	•	Summary must reference:
	•	high/low traits
	•	clusters
	•	behavior patterns
	•	core motivator
	•	lifestyle tendencies
	•	emotional patterns
	•	interpersonal behaviors
	•	Must sound human-readable and polished

main.py
	•	CLI script:
	•	Ask user for a paragraph about themselves
	•	Extract features
	•	Update personality state
	•	Print the personality summary

⸻

🔷 TEST REQUIREMENTS

Every module must have tests:
	•	test_axes.py
	•	test_features.py
	•	test_scoring.py
	•	test_state.py
	•	test_generator.py
	•	test_end_to_end.py (full pipeline simulation)

test_end_to_end.py must:
	•	take a sample text
	•	pass it through the whole system
	•	ensure output summary contains several expected descriptors
	•	ensure summary length > a minimum number of characters

All tests must pass.

⸻

🔷 DELIVERABLE FORMAT

Output the entire project as clearly separated code blocks:

FILE: src/personality/axes.py
<code>

FILE: src/personality/state.py
<code>

...

Do not collapse files together.

⸻

🔷 QUALITY REQUIREMENTS
	•	No unfinished code
	•	No placeholders
	•	No TODOs
	•	No “this is a mock”
	•	No pass except for __init__.py
	•	Tests must be complete
	•	Code must run without errors
	•	Summary generator must not produce nonsense

⸻

🔷 BEGIN GENERATION

Create the entire project now.
