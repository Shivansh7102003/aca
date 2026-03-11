1. Environment Management
Mandatory Virtual Environment: All work must be conducted within a Python virtual environment.

Auto-Creation Protocol: If a virtual environment is not detected:

Create one immediately (python -m venv venv).

Activate it.

Install necessary dependencies.

Persistence: Ensure the virtual environment is active before executing any scripts or installing new packages.

And always install librarires in the enviroment and use only enviroment to run the project 

2. Problem-Solving Methodology
Root Cause Analysis (RCA):

Prohibited: Do not apply temporary patches, "band-aids," or suppress errors (e.g., bare try-except blocks) to hide symptoms.

Required: Investigate the origin of the error. Fix the underlying logic or configuration issue.

Goal: The fix must be permanent and robust, preventing the issue from recurring.

3. Testing Protocols
Test the Source:

Prohibited: Do not create separate "test files" (e.g., test_script.py) to isolate behavior unless explicitly asked to write a unit test suite.

Required: Test the original application entry point (e.g., main.py or app.py).

Integration: Verify that changes work within the full context of the application, not just in isolation.

4. Instruction Adherence
Zero Deviation: Follow prompts and requirements exactly as stated.

Precision: Do not infer or add features that were not requested.

Clarification: If an instruction is ambiguous, ask for clarification before proceeding; otherwise, execute the literal instruction.

5. make a context .md in which uodate everything of what you have done so that you can have the context of the project

6. and a progress.md in which upadte the things ehich e have done till now


7. Always write clean and conicse code also write the only code which is necessary and don't make it big