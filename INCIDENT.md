# Linkwatch Incident Audit - Seed 19

## Fault 1: Incorrect device name

Symptom: The tests showed up or down instead of the actual switch name.

Cause: The device field was reading the same column as the state field.

Fix: I changed parts[2] to parts[1] for the device field in linkwatch.py.

Prevent: Test the device names returned by the parser whenever the log format changes.
