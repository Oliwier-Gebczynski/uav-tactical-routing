# Learning Progress

## Algorithm benchmarking

Introduced:

- Reviewed how the existing C++ comparison results reach the JSON export and Python views. Each scenario call uses one seed, and `flightTimeSec` is an estimate based on distance and fixed speed. The comparison records do not include measured computation time.
- Identified benchmark design questions around trial identity, repeated runs, missing values, and representing an unsuccessful run.

## Pending decision

- Decision: record for one run in a common route-algorithm benchmark on synthetic inputs.
- Stage: awaiting reasoning.
- Awaiting the learner's proposal for the input metadata and result fields needed to compare algorithms fairly, including how to represent an unsuccessful run. No implementation scope has been agreed.
