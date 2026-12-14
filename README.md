# ALIBI ZERO

![Project illustration](docs/media/banner.svg)

**A terminal detective game. Four suspects. One impossible journey.**

Python · Randomized logic puzzles · pytest

[Watch the gameplay demonstration](https://youtu.be/v_LyXsfG9vw)

## The investigation

A diamond has disappeared from a fictional museum. Four suspects give accounts of their movements. One claims to have completed a journey faster than the museum's recorded minimum travel time. Compare the evidence, consult the map, and identify the inconsistent statement.

Every generated round is designed to have exactly one logically inconsistent journey. A contradiction identifies an unreliable alibi under the game rules, not necessarily the thief.

## The deduction engine

```mermaid
flowchart LR
    A[Room routes and minimum times] --> B[Random case generator]
    B --> C[Validate exactly one contradiction]
    C --> D[Player examines evidence]
    D --> E[Compare claimed and required time]
    E --> F[Explain result and update score]
```

The game separates time parsing, route lookup, alibi checking and case generation. The original museum data stays intact while the generator creates new investigations.

For example, a claimed five-minute journey along an eight-minute route is inconsistent by three minutes. Correct answers award 100 session points; incorrect answers award zero.

## Play locally

From the repository root, using Python 3:

```bash
python project.py
```

Select **Start Investigation**, examine the statements, consult the map and submit your accusation. You can replay after the explanation.

## Development and tests

```bash
python -m pip install -r requirements.txt
python -m pytest test_project.py -v
```

| File | Responsibility |
|---|---|
| `project.py` | Game loop, time validation, case generation and scoring |
| `data/cases.json` | Museum routes and case data |
| `test_project.py` | Automated regression checks |

The initial suite recorded 21 passing tests; run the current suite to establish the result for your checkout.

## Scope

Journeys use same-day, 24-hour timestamps and predefined routes rather than arbitrary shortest-path calculations. Scores are session-only. The runtime uses the Python standard library.

Built as a final project for Harvard's CS50 Introduction to Programming with Python (CS50P), with an emphasis on understandable logic and repeatable tests.
