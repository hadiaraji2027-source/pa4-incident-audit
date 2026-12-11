# Linkwatch Incident Audit - Seed 19

## Fault 1: Incorrect device name

Symptom: The tests showed up or down instead of the actual switch name.

Cause: The device field was reading the same column as the state field.

Fix: I changed parts[2] to parts[1] for the device field in linkwatch.py.

Prevent: Test the device names returned by the parser whenever the log format changes.

## Fault 2: Incorrect management port

Symptom: Device 3 returned port 10903 instead of 9193.

Cause: The seed was multiplied by 100 instead of 10.

Fix: I corrected the calculation inside mgmt_port in linkwatch.py.

Prevent: Run the port calculation tests after changing the formula.

## Fault 3: Wrong HTTP response

Symptom: An unknown URL returned HTTP 200 instead of 404.

Cause: The server was returning a successful status even when the requested page did not exist.

Fix: I changed the fallback response in server.py from 200 to 404.

Prevent: Keep a test for invalid URLs to make sure they return the correct error.
