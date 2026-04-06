---
description: Integrate ProtoWall origin secret verification into this project
---

Integrate ProtoWall origin secret verification into this project. ProtoWall is a reverse proxy that protects prototypes with authentication and NDAs. This command adds a middleware check that rejects requests not coming through the ProtoWall proxy.

Follow these steps:

1. Detect the project's framework by reading package.json, requirements.txt, pyproject.toml, Gemfile, go.mod, or other dependency files. Also look at the project structure to confirm.

2. Fetch the integration guide from ProtoWall's repository. Use WebFetch to read:
   https://raw.githubusercontent.com/protowall/integrate/main/AGENTS.md

3. Find the matching framework section in the guide and apply the integration:
   - Add the middleware code in the correct location for the detected framework
   - Add PROTOWALL_SECRET to .env.example or equivalent template file (with a placeholder value, not a real secret)
   - If a .env or .env.local file exists, add PROTOWALL_SECRET with a placeholder comment

4. After making changes, tell the user:
   - Which framework was detected
   - Which file(s) were modified
   - That they need to set PROTOWALL_SECRET with the value from their ProtoWall project dashboard
   - How to test: requests without the header should get 403

Do not ask the user which framework to use. Detect it automatically. If multiple frameworks are present (e.g. a monorepo), ask which one to integrate.
