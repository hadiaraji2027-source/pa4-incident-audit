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

## Fault 4: Different Docker image tags

Symptom: I noticed that the build and run commands were using different image tags.

Cause: The image was built with the seed tag, but the run command was looking for latest.

Fix: I changed the run command in ci.yml to use the same tag as the build command.

Prevent: Check that both commands use the same image tag.

## Fault 5: Wrong Python environment

Symptom: I noticed Jenkins was running pytest outside the virtual environment.

Cause: Pytest was installed inside .venv, but the test command was not using it.

Fix: I updated the test command in Jenkinsfile to use Python from .venv.

Prevent: Use the same environment to install packages and run tests.

## Fault 6: Missing log file

Symptom: When I checked the Dockerfile, I noticed the log file was not being copied.

Cause: The Dockerfile only copied the Python files.

Fix: I added a COPY line for data/links.log.

Prevent: Check that the Docker image contains all the files the program needs.

## Fault 7: Wrong build folder

Symptom: The Compose file was pointing to an app folder that does not exist.

Cause: The Dockerfile is in the main project folder, not in a separate app folder.

Fix: I changed the build context from ./app to . in compose.yaml.

Prevent: Check the location of the Dockerfile before setting the build path.

## Fault 8: Wrong template filename

Symptom: The playbook was looking for a template that was not in the templates folder.

Cause: The name in the playbook did not match the actual file.

Fix: I replaced bytown.env.j2 with linkwatch.env.j2 in ansible/site.yml.

Prevent: Double-check the template filename before running Ansible.

## Optional

R1: I noticed that the HTTP service was using a different host name. I changed it to bytown-web-19 to match the host in the configuration.

R2: Line 20 had single quotes, which made the JSON invalid. I replaced them with double quotes and checked that all the lines were valid.
