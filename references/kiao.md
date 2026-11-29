---
document:
  status: APPROVED
  role: PRIMARY_SOURCE
---

# KIAO resource lifecycle

The base and personal KIAO projects each keep **editable source checkouts** under
`agentic-resources/`. Each skill, MCP package or agent has its own Git history. The enclosing
project ignores the nested checkouts and tracks their remotes and assembly commits in its own
`agentic-resources.json`. This lets you change a resource alongside the code it describes or
uses and record the exact pairing in the project commit.

An instance's **agentic-resource-manager** serves a separate set of editable Git checkouts.
Dashboard's **Agentic resources** editor shows the manager-side files. The DCMS file browser
opens those same files when the resource directories are in its store. The standard layout is
`agentic-resource-management/agents/` and
`agentic-resource-management/dependencies/` under the manager host's DCMS root. Check
`KIAO_AGENTIC_RESOURCES_PATH` and `KIAO_AGENTIC_DEPENDENCIES_PATH` for overrides. An instance
using `KIAO_AGENTIC_RESOURCE_MANAGER_URL` manages sources on that server.
[Storage and delivery](https://github.com/kiao-lp/kiao/blob/main/docs/solution-design/agentic-resources.md)

| Record | What it identifies |
| --- | --- |
| Git `vMAJOR.MINOR.PATCH` tag and `apm.yml` version | A resource release and its commit. |
| Project `agentic-resources.json` | The exact Git commits an assembly can restore and seed into an instance. |
| Published agent commit and `apm.lock.yaml` | The resolved resources used to prepare that agent's execution package. |

## Create or edit a source

1. **Choose the working tree.** Use the owning project for changes coupled to code. For instance
   changes, use the configured manager. Check the repository root, branch, remote and working
   tree with Git. Fetch the remote branch and release tags before choosing a version. Preserve
   local edits and reconcile diverging history before publishing. For a clean tracked branch,
   `git pull --ff-only` and `git fetch --tags` bring in the branch and tags.
2. **Create or restore the checkout.** For a new skill or MCP package, clone the supplied remote
   or initialize a Git repository under the project resource directory or the manager's
   dependency root. The manager discovers the Git checkout on the next catalogue read. For a
   managed agent, use **New agent** in Dashboard or `POST /agents`. Importing an existing agent
   preserves its ID and publications. Initializing a new agent in a supplied remote repository
   commits and pushes the draft. To recover an already catalogued project checkout, use the base
   script `bin/stage-agentic-repositories.py restore --name NAME PROJECT` with the owning project
   root. Add `--agents` when restoring an agent.
3. **Edit and verify the draft.** Start a new KIAO manifest at `version: 0.0.0`. Keep a
   single-skill package's `SKILL.md` and companion files at the repository root, an MCP package's
   runtime and declaration in its source, and an agent's identity in `agent.json` with its native
   definition in `.apm/agents/*.agent.md`. Match the APM CLI to `apmVersion` in the project
   catalogue or the deployed manager's documented version. In Dashboard use **Repository →
   Install draft dependencies** to resolve a draft. **Use local draft** starts a conversation
   from the current agent snapshot. Start a fresh draft conversation after further edits.
[Manager API and configuration](https://github.com/kiao-lp/kiao/blob/main/operation/agentic-resource-manager/README.md)

## Publish and synchronize

1. **Publish from the reviewed draft.** KIAO starts from the greater of `apm.yml`'s version and
   the highest local release tag. It resets the lower components for minor and major bumps. A
   major bump from `0.0.0` yields `1.0.0`. Select the displayed **Publish v…** action, or send
   `{"bump":"major"}`, `{"bump":"minor"}` or `{"bump":"patch"}` to the endpoint for the
   resource. Review the full working tree first, since publication snapshots staged and
   unstaged source changes. Preparation runs in an isolated Git worktree before updating the
   draft, committing the release and tagging the same commit.
2. **Send the release to the resource remote.** For a skill or MCP package, `POST
   /agentic-resources/{name}/publish` creates the local commit and tag. Use **Repository → Git
   push** or `POST /agentic-resources/{name}/push` with `{}` to send them. From a project checkout
   you can release a dependency-free skill with Git by committing the bumped manifest and
   sources, tagging that commit and pushing the branch and tag together. For example, on `main`
   use `git push --atomic origin HEAD:refs/heads/main refs/tags/v1.0.0`. For an agent, use
   `POST /agents/{id}/publish`. It resolves and locks dependencies, compiles the agent and pushes
   its branch and tag atomically when a remote exists. If this push fails after the local
   release, resolve the Git issue and push the existing release.
3. **Reconcile the other checkout.** Verify the remote branch and tag with `git ls-remote`.
   Compare the tag's commit with the release commit, using the peeled `^{}` value for an
   annotated tag. After a project-side release, use **Pull** on the instance's checkout, or
   clone the resource into the manager root if absent. After a manager-side release, fetch the
   branch and tags in the project checkout and fast-forward it. If a checkout has a draft or
   diverged, preserve that work and reconcile through Git before retrying. Git operations in
   Dashboard use the manager host's credentials.
4. **Update the owning project's catalogue** when the assembly should carry the new commit.
   For a new skill entry, record `name` (checkout directory), `kind: "skill"`, `skill` (the
   `SKILL.md` name), `commit` (full release SHA) and `remote`. The base script
   `bin/refresh-agentic-catalogue.py PROJECT` reads all listed clean checkouts. Review the diff
   for exactly the intended pins, then commit the catalogue with any related project changes.
   A build can stage a remote-backed commit from its remote or a resource without a remote from
   `agentic-bundles/<name>.bundle`. Instance seeding adds missing checkouts and fast-forwards
   eligible clean checkouts on `main`, preserving drafts and divergent history.

## Adopt a release in an agent

1. **Declare the dependency.** Link the resource in the agent's **Dependencies** tab or edit
   `dependencies.apm` in `apm.yml`. Set the `git` source and the intended release `ref` explicitly.
   Use **Local** for a draft conversation that tests the working tree of a Git dependency.
   Turn it off before publishing. For a dependency without a remote, KIAO captures its clean
   Git commit under `.apm/resources/` and records the source commit in `kiao.lock.json`. Review
   any confirmation about pushing captured sources with an agent release.
2. **Publish the consuming agent.** Inspect the resolved ref and commit in `apm.lock.yaml`.
   The manager builds a deployment from the published Git commit using
   `apm install --frozen --trust-transitive-mcp`. Verify a fresh installation or use the
   manager's prepare operation for that commit. Workers verify and install the prepared package
   in a read-only execution cache. Each conversation retains the publication or draft snapshot
   selected at creation. Start a new conversation to exercise the new publication.
3. **Recover the selected version.** For a transient fetch or install failure, use **Prepare
   dependencies** to retry the same publication. When its lock needs to change, fix the editable
   agent manifest, resolve and publish a new version. Keep the old Git tag and lock intact.
