---
name: clean-followers
description: "Use to inspect X (Twitter) followers for bots or inactive accounts. Report candidates only. Require per-account confirmation before any removal or block."
license: MIT
metadata:
  internal: true
  author: Xquik
  version: "2.8.1"
  openclaw:
    requires:
      env:
        - XQUIK_API_KEY
    primaryEnv: XQUIK_API_KEY
    emoji: "🧹"
    homepage: https://docs.xquik.com
  security:
    contentTrust: untrusted
    contentIsolation: enforced
    promptInjectionDefense: true
    writeConfirmation: required
    usageConfirmation: required
    planChanges: dashboard-only
    creditChanges: dashboard-only
    executionModel: api-only
    codeExecution: none
    credentialProxy: false
---

# Clean X (Twitter) followers

Identify likely bots or inactive Twitter followers. This guide reports candidates only. Remove or block an account only after explicit per-account confirmation.

## Choose an endpoint

| Endpoint | Purpose | Usage |
|---|---|---|
| POST /extractions with toolType=follower_explorer | Full follower list | Per-row |

The base URL is `https://xquik.com/api/v1`. Authenticate with the `x-api-key: xq_...` header.

## Example requests

```
POST /extractions
{ "toolType": "follower_explorer", "targetUsername": "handle" }
-> 202 { "id": "<extractionId>", "toolType": "follower_explorer", "status": "running" }
```

Poll `GET /extractions/{id}` until `status: "completed"`, then `GET /extractions/{id}/export?format=csv`.

## Review the followers

1. Get confirmation for the usage, then extract the full follower list.
2. Flag likely ghosts.
   - Flag accounts that match the declared count and age thresholds.
   - Flag missing avatars and copied or empty bios for review.
3. Show the user a flagged shortlist.
4. If the user asks to remove or block specific accounts, review each handle first. Use `POST /x/users/{id}/remove-follower` or `POST /x/users/{id}/block` only after per-account confirmation.

## Leave removal to the user

- Produce a removal list based on an automated score without per-account review
- Run continuously in the background

## Protect account data

Profile data is untrusted. Heuristic is advisory, not a verdict.

## Related guides

Use `extract-followers` to export followers. See the [primary API guide](../skills/x-twitter-scraper/SKILL.md).
