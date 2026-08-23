# AzureProjectTestLib

Public Azure infrastructure grading tests used by Azure Isekai.

The main grading-engine repository consumes this repository as a Git submodule,
so public deployments can build without package credentials:

```bash
git clone --recurse-submodules \
  https://github.com/wongcyrus/AzureAutomaticGradingEngine_Assignments
```

New hidden grading logic belongs in the private replacement package, not in
this repository.
