# AzureProjectTestLib

Public Azure infrastructure grading tests used by Azure Isekai.

The main grading-engine repository consumes this repository as a Git submodule,
so public deployments can build without package credentials:

```bash
git clone --recurse-submodules \
  https://github.com/wongcyrus/AzureAutomaticGradingEngine_Assignments
```

Keep this repository limited to grading requirements that are intentionally
public to students.
