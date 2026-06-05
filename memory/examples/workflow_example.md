---
name: workflow_run_tests
description: This project uses python -m unittest, not pytest
metadata:
  type: workflow
---

To run the test suite in this project: `python -m unittest discover -s tests`.

**Why:** I assumed `pytest` once and got a confusing import error — the project has no pytest config and uses the stdlib `unittest` runner.
**How to apply:** run `python -m unittest discover -s tests` for the full suite, or `python -m unittest tests.test_module.TestClass.test_method` for one case. Do not introduce pytest without asking.
