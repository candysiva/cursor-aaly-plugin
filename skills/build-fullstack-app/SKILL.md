---
name: build-fullstack-app
description: Build and host a full-stack app on AALY. Define the backend with AALY's MCP tools, write the frontend, and publish it to https://<name>.aaly.cloud. Follow the build phases and finish only when the live app is reachable and you have signed in on it. Use when someone wants to build, try, continue, or extend an app with AALY, including the prompt "Build an app for <idea> using AALY".
---

# Build and host an app on AALY

AALY (https://aaly.io) is the platform for building and hosting an app with the user. Their idea, you, and AALY produce a live app. AALY sells no AI credits.

Through AALY's MCP tools you define the backend: entities and fields, with the database, REST API, sign-in, validation, files, notifications, and an OpenAPI spec served from that definition. AALY keeps each tenant's data apart. You write Python Functions for the app's own business logic, write the frontend yourself, and publish it to `https://<name>.aaly.cloud`.

This flow ends when that hosted app is published, `reachable` is true, and you have signed in on the live URL.

## How the user starts

When you suggest a first prompt, use exactly:

```
Build an app for <idea> using AALY
```

Example: `Build an app for client project tracking using AALY`

If tools named `whoami`, `get_guide`, `create_project`, and `save_document` are already available from the `aaly` server, call `whoami` and continue below. Otherwise add the remote MCP server at `https://mcp.aaly.io` (Streamable HTTP, OAuth in the browser) and ask the user to approve the consent screen. They can create an account on that screen, or at https://app.aaly.io. When you give connect steps, name Claude, Cursor, and VS Code with Copilot.

If the client supports MCP prompts, `start-new-app` runs this method and `continue-app` resumes an existing project.

## Follow the method

Call `get_guide('method/overview')` before you start (the same text is the `aaly://method/overview` resource). At the start of each phase, call `get_guide` for that phase. Fetch one phase at a time.

Talk to the user in plain language. Keep tool names, ids, JSON, and error codes out of what you show them. Use their word for a tenant (studio, company, family, team).

### 1. Orient

Call `whoami`. Ask whether this is a new app or one they already started, and wait for their answer. To continue one, read `describe_project` and `get_documents`, then resume where those say. Read `get_guide('capabilities')` once.

### 2. Discover

Ask plain-language questions, about three per message, each with a suggested default. When they are stuck, offer a helpdesk, a booking system, or billing, and wait for them to pick. Once a project exists, save their answers with `save_document(kind='notes')`.

Move on when you can describe the app back in a few sentences and they agree.

### 3. Fit check

Read `get_guide('method/limitations')` and map every requirement to the way AALY builds it. Agree the approach, including any workaround, before the PRD. With the user's OK, check `list_feature_requests` and `vote_feature_request` for a match, or `file_feature_request` when the gap is new.

### 4. PRD

Write the PRD with numbered business rules, show a short summary, and record approval with `save_document(kind='prd', status='approved', approval_note=...)`. Put their words and the date in `approval_note`. Record an approval only after they give it. "Just build it" is an approval; record that too.

### 5. Architecture

Map the requirements to AALY primitives, run `review_data_model`, and get their OK on the hard-to-change decisions: tenancy, which fields are searchable, single or multiple values, and the site name. Save that OK with `save_document` for `architecture` and `decisions`, with `status='approved'` and their words in `approval_note`.

`multiTenant` stays false unless the user asks for multi-tenant sign-up. The default is one shared live tenant. Turn `multiTenant` on only when they ask for each customer organization to get its own tenant on sign-up. `publicSignup` stays off until they ask people to sign up themselves. For open sign-up on a single-business app, turn on both the project's `publicSignup` and the live tenant's `public_signup` (`update_project` and `update_tenant`). AALY keeps each tenant's data apart either way.

Manage tenants with `list_tenants`, `create_tenant`, and `update_tenant`. Tenants are outside the project's REST API.

### 6. Build the backend

Call `create_project` after the PRD is approved. It creates the project, a test tenant, and a live tenant. Poll `describe_project` until `provisionStatus` is `ready`. Take the REST base URL from `apiBaseUrl` on `create_project` or `describe_project`, and use that value as returned.

Then add settings, entities and fields (`create_entity`, `create_field`, `create_fields`), Functions (`create_function`), endpoints (`create_endpoint`), and notifications (`set_notification_channel`, `set_notification_template`). Deploy Function code with `deploy_functions` and confirm `list_deployments` reaches `ready`. Set non-secret config with `set_variable`.

For "only X can…" rules, use before-request Functions that check a `role` field on `users`, strip protected fields when the caller is `SYSTEM` (sign-up), and check each rule against sample data in the next phase.

For a secret, call `set_secret` to create the name, then send the user to type the value at `https://app.aaly.io/projects/<projectId>/config`. The value stays out of the chat.

### 7. Build the frontend

Offer design directions and let the user choose. Read `get_guide('hosting')` and `get_guide('auth')` before writing the frontend. Build to static output. The app reads `/aaly-config.json` at startup for `apiBaseUrl` and auth settings. Include sign-in, "Forgot password", and a `/reset-password` page. Reset emails link to that page on the hosted site.

The app calls the project's REST API for accounts and records. The MCP tools configure the backend and publish the frontend.

### 8. Seed and verify

Put sample data and checks in the test tenant only. Use `get_test_user` and `add_test_user`, with addresses at `example.com`. Run one check per business rule. Save the evidence with `save_document(kind='test_report')`. A row in that report is a check you ran. The live tenant gets no sample data and no test users.

### 9. Deploy

Publish the frontend, then sign in on it.

1. Call `set_site`. Give the user the exact URL it returns. The public shape is `https://<name>.aaly.cloud`.
2. Build the frontend to static output.
3. Zip the build folder's contents so `index.html` is at the zip root.
4. Call `deploy_frontend` and run the upload command it returns.
5. Call `finalize_frontend_deployment`.
6. Poll `list_frontend_deployments` until that deployment is `ready` and `reachable` is true.
7. Sign in on the live URL as the test user.

### 10. Hand over

Save `save_document(kind='user_guide')`. Set `lifecycle` to `live` with `update_project`. Give the user the live link and their first sign-in: "Forgot password" with their AALY email, or Google when their AALY account uses Google and the app has Google sign-in on.

For a platform bug, call `file_support_ticket` with the `request_id`.

## Done

The app is done when all of these are true:

- The PRD is approved, and every feature in it is built or moved out of scope with the user's agreement.
- Every numbered business rule has a passing check in the test report, with evidence.
- The frontend is published, `list_frontend_deployments` shows `ready` and `reachable: true`, and you have signed in on the live URL.
- Sample data is only in the test tenant.
- The user guide is saved, `lifecycle` is `live`, and the user has the link and the first sign-in steps.

A change to a shipped app gets a short discovery, a PRD update, then architecture through handoff for that change only, and the same finish: the updated app is reachable and you have signed in on it.
