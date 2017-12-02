# Threat stories

Threat stories are provided as Gherkin feature files in the following directory layout:

`features/PROVIDER/SERVICE/threats/ocst_ID_NAME.feature`

# Control stories

Control stories are provided as Gherkin feature files in the following directory layout:

`features/PROVIDER/SERVICE/controls/ocsc_ID_NAME.feature`

# Proof of concept tools

Proof-of-concept attack tools etc. are provided in the following directory layout, although not all services have tools:

`features/PROVIDER/SERVICE/tools`

# Project tools

Tools and scripts are kept in the `scripts` directory. Some of the scripts are wrappers around the Python BDD tool behave, and the feature files and steps for the project tools are kept in the following directory layout:

```
features/NAME.feature
features/steps/STEPS.py
```