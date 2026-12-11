---
name: kiao-agentic-resources
description: Create, edit, synchronize and publish KIAO skills, MCP packages and agents. Use for Microsoft APM manifests and lockfiles, Git release tags, project resource catalogues, the Agentic resources editor, and runtime package delivery across KIAO services.
---

# KIAO agentic resources

Edit the resource in its own Git repository. Use the project checkout when the resource changes
with the code. Use the manager's checkout when editing from a KIAO instance. Pass commits and
release tags between the checkouts through their shared Git remote.

- For source layouts, dependency references and reproducible installs, read
  [Microsoft APM](references/apm.md).
- For choosing a checkout, publishing with KIAO, updating a project pin or adopting a release in
  an agent, read [KIAO resource lifecycle](references/kiao.md).

- For service responsibilities, package binding and storage audits, read [runtime delivery](references/runtime.md).

A skill or MCP release is available for an agent to adopt. Update the agent's dependency and
publish the agent to deliver that change to new conversations using its new publication.
