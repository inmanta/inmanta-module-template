# Developing the {{cookiecutter.inmanta_module_name}} module

Documentation for the people who work on this module. Unlike README.md and docs/, this folder is not published in the
product documentation. Add design notes, lab setup and guides as pages in this folder and link them here.

## Running tests

1. Set up a new virtual environment and install the module in it:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -e . -c requirements.txt -r requirements.dev.txt
   ```

2. Run the tests:

   ```bash
   pytest tests
   ```
