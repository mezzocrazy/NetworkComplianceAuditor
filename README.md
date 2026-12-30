# Network Configuration Compliance Auditor

This is a modular Python command-line program for auditing Cisco IOS device configurations against a YAML or NetBox source-of-truth using Netmiko and Jinja2. 
> Progress: Phase 1 development

# Overview

This is a network automation tool meant to replace manual network device configuration checks to prevent human error, slowness, and configuration drift. This program will run either as an automated task or a manual CLI, and will concurrently connect to target devices listed in either a YAML or NetBox source of truth solution, load expected configurations at different scope from a compliance standards YAML file, and reports incorrect configurations to the user.

# Architecture

```
|-- main.py                       # Minimal CLI entrypoint and command dispatch
|-- configs/                      # Holds the device inventory and compliance standards YAML files
|-- modules/                      # Holds the modules that hold the command files to be imported into main.py
|   |-- command.py                # Python file that defines the command class to create objects from
|   |-- {Other module files}      # Other python files that create command objects when imported by main.py, allowing them to be run in the CLI
|   |-- resources/                # Holds companion files (Jinja2 script templates, YAML, etc.) for modules in the parent directory
|-- .github/workflows/            # CI pipeline
```

# Roadmap
Development
- [ ] Phase 1: Initial README, CI pipeline, and repository structure
- [ ] Phase 2: YAML source-of-truth schema, command.py file/command dataclass structure, main.py
- [ ] Phase 3: Compliance standards YAML schema, Jinja2 template show configuration templates, audit module

Post-release feature additions
- [ ] Remediation module and Jinja2 templates
- [ ] NetBox API addition and auto detection of source-of-truth technology
- [ ] Non-manual detection and execution mode
