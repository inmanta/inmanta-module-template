# Inmanta module template

A cookiecutter template to create a new Inmanta module.

# Install dependencies

```bash
pip install cookiecutter
```

# Usage

```bash
cookiecutter https://github.com/inmanta/inmanta-module-template.git
```

The command prompts for the template parameters.

### Parameters

| Template parameters | Default value    | Description                                                          |
| ------------------- | ---------------- | -------------------------------------------------------------------- |
| module_name         | test_module      | The name of the new Inmanta module.                                  |
| module_description  |                  | The one-line description in the module overview. Set it.             |
| docs_category       | adapter          | The docs section of the module: adapter, base, utility or product.   |
| author              | Inmanta          | The author of the module.                                            |
| author_email        | code@inmanta.com | The e-mail address of the author.                                    |
| license             | ASL 2.0          | The license of the module.                                           |
| copyright           | ${year} Inmanta  | The owner of the copyright of the module.                            |

# Documentation of a module

The documentation of a module has two audiences, kept in separate places:

| Where                | What                                                                   | Published |
| -------------------- | ---------------------------------------------------------------------- | --------- |
| `README.md`          | The page for users: purpose, versions, setup, example, API reference.  | yes       |
| `docs/`              | More pages for users, such as guides and worked examples.              | yes       |
| `CHANGELOG.md`       | The release notes.                                                     | yes       |
| `dev-docs/README.md` | The entry point for developers: how to run the tests.                  | no        |
| `dev-docs/`          | Pages for developers: design notes, lab setup, generator guides.       | no        |

The product documentation publishes `README.md`, `CHANGELOG.md` and `docs/` of each module, and never `dev-docs/`.
