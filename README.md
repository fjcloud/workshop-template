# OpenShift Workshop Template

A starter for hands-on Red Hat OpenShift workshops with Antora and the RHDP
Showroom theme. Use **Use this template** on GitHub to create your workshop
repository.

1. Set the title in `antora-playbook.yml`, `content/antora.yml` and the overview.
2. Replace the sample lab with your first exercise and update `content/modules/ROOT/nav.adoc`.
3. Describe the assigned environment, participant access and expected outcome.
   Use [AGENTS.md](AGENTS.md) as the authoring checklist.

Run locally with Node.js 22+ and Python 3:

```sh
npm ci
npm run docs
python3 -m http.server 8443 --bind 127.0.0.1 --directory www
```

Open [the local guide](http://127.0.0.1:8443/). GitHub Actions checks Antora
references and attaches the rendered guide to each PR's workflow run. Download
`workshop-preview`, extract it and serve that directory with the same HTTP
server command. The PR banner identifies the source commit.

For a shareable web review, publish the verified artifact in the separate
[workshop-previews repository](https://github.com/fjcloud/workshop-previews).
Use a distinct directory for each workshop and PR, such as
`my-workshop/pr-12/`.

Add `deploy/` for Kubernetes manifests, `scripts/` for necessary helpers and
`e2e/` for validation as your workshop grows.
