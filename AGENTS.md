# Workshop authoring guide

This repository is a small Antora starter for hands-on OpenShift workshops.
Write participant-facing content in plain English. Use official Red Hat and
provider documentation for supported features, commands and version requirements.

## Build the participant journey

- Start with the outcome, who participates, the expected duration and the
  environment they need. Check the installed platform version, permissions
  and required services before creating resources.
- Use the assigned lab. Keep RHDP ordering and account preparation in
  facilitator instructions. Show participants how to open their environment,
  choose the correct account and identify their project.
- Start each lab with what participants will do and why it matters. Identify
  the role and terminal before runnable blocks. Use the cluster-terminal or
  Dev Spaces partial where appropriate.
- Comment each shell command with its purpose. Use direct CLI commands and
  checked-in manifests for routine setup. Use a short helper for dynamic
  discovery or multi-step API calls when it makes the lab easier to follow.
- Show a concrete expected result for each exercise. Mark waits with an
  estimate and a maximum. Explain how to diagnose a timeout or denied request.
  Use the UI to confirm results and include focused captures if navigation
  would be difficult to find.

## Keep the lab portable

- Discover names, regions, projects and routes from the assigned environment.
  Keep provider-specific steps in the labs that need them.
- Use the smallest role each persona needs. Keep provider credentials on the
  platform and give developers scoped access. Keep secrets, kubeconfigs and
  lab-specific state out of Git, shared URLs and captures.
- Make commands safe to retry. Wait for readiness before dependent commands.
  Format JSON with jq and preserve upstream failures in pipelines.
- For generated apps, provide a short application contract, known API
  endpoints and acceptance checks. Keep deployment manifests and tests
  available in the starter. Have the developer exercise the running app.
- Use simple diagrams with accurate boundaries and labels. Keep lab history
  and internal debugging details out of the participant instructions.

## Verify the change

- Run `npm ci` and `npm run docs`. Review the rendered pages and links.
- Test changed commands in a compatible assigned lab under the intended role.
  Verify the expected result and the handoff to the next lab. Keep local
  checks and live validation results distinct.
- Review rendered changes from the PR branch. Record the tested environment,
  checks and blockers in the PR before merging.
