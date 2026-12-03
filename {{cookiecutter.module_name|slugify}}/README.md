# {{cookiecutter.inmanta_module_name}} module

{{cookiecutter.module_description}}

<!--
This README is the page of the module in the product documentation, for the people who use the module. Fill in each
section, or remove it when it doesn't apply. Put more user pages in docs/ and link them from here. Developer
documentation (tests, lab setup, design notes) goes in dev-docs/, which is not published.
-->

<!-- What the module manages, and the API or protocol it uses to reach it. -->

## Supported versions

<!-- The devices, platforms or software versions the module is tested against. -->

## Setup

<!--
What the orchestrator needs to reach the target: network access, the credentials and how to pass them (environment
variables or secrets, never literal values), and the permissions they need.
-->

## Example

<!-- A minimal model that compiles. Use documentation addresses (192.0.2.0/24, example.com), no lab or customer data. -->

```inmanta
import {{cookiecutter.inmanta_module_name}}

std::print({{cookiecutter.inmanta_module_name}}::hello("world"))
```

```{toctree}
:maxdepth: 1
autodoc.rst
```
