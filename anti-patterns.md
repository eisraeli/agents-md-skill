# AGENTS.md Anti-Patterns

15 common mistakes that make AGENTS.md files ineffective or actively harmful. Each includes a bad example and how to fix it.

---

## 1. Restating the obvious

Duplicating what agents can already discover from the code (Layer 1). Every redundant line wastes tokens and can reduce task success.

**Bad:**
```markdown
This is a Node.js application using Express for the web framework and PostgreSQL for the database.
```

**Good:** Omit entirely. The agent can read `package.json` and `docker-compose.yml`.

---

## 2. Directory tree dumps

Pasting a full file tree that duplicates `ls -R`. These go stale immediately and agents can read the filesystem themselves.

**Bad:**
```markdown
## Project Structure
src/
├── controllers/
│   ├── auth.ts
│   ├── users.ts
│   └── orders.ts
├── models/
│   ├── user.ts
...
```

**Good:** Only mention files the agent wouldn't find or understand on its own (see the Key Files section in [template.md](template.md)).

---

## 3. Including secrets

API keys, tokens, passwords, or credentials in the file. AGENTS.md is committed to version control.

**Bad:**
```markdown
## Auth
API_KEY=sk-proj-abc123def456
DATABASE_URL=postgres://admin:s3cret@db.internal:5432/app
```

**Good:**
```markdown
## Boundaries
**Never:** Commit secrets or API keys. Credentials are in `.env` (loaded via direnv). Ask the team lead for access.
```

---

## 4. Vague instructions

Generic platitudes that produce zero behavioral change in agents. Research confirms these are ignored entirely.

**Bad:**
```markdown
- Follow best practices
- Keep code clean and maintainable
- Use good naming conventions
- Write readable code
```

**Good:**
```markdown
- Error handling: wrap with context (`fmt.Errorf("creating user: %w", err)`), never swallow silently.
- Naming: use `userID` not `uid`, `httpClient` not `client`. See `src/api/handler.go:12` for the pattern.
```

---

## 5. Ambiguous directives

Qualifiers like "where possible", "gracefully", "when appropriate" are not actionable constraints. Agents can't evaluate "appropriate."

**Bad:**
```markdown
- Handle errors gracefully where possible
- Use caching when appropriate
- Optimize performance where it makes sense
```

**Good:**
```markdown
- Always return errors to callers. Only log at the top-level handler.
- Cache external API responses in Redis with a 5-minute TTL.
- No performance optimization without a benchmark showing the bottleneck.
```

---

## 6. Contradictory priorities

Listing conflicting goals without explicit ordering. Agents have no way to resolve tradeoffs.

**Bad:**
```markdown
- Prioritize code readability
- Minimize lines of code
- Add comprehensive error handling for all edge cases
```

**Good:**
```markdown
Priority order: correctness > readability > performance > brevity.
```

---

## 7. Excessive length

Files over 150 lines without companion files. Every unnecessary line multiplies cost across every agent session. Research shows diminishing returns past ~60 lines.

**Bad:** A 300-line AGENTS.md that covers architecture, API design, deployment, team structure, and coding standards all in one file.

**Good:** Keep AGENTS.md at 40-80 lines. Move detailed references to [BOOKMARKS.md](template.md#7-bookmarksmd-companion-file).

---

## 8. Pasted code snippets

Inline code blocks copied from the codebase. These go stale the moment someone edits the source file.

**Bad:**
```markdown
Follow this error handling pattern:
\```go
func CreateUser(ctx context.Context, req CreateUserReq) (*User, error) {
    if err := validate(req); err != nil {
        return nil, fmt.Errorf("validating request: %w", err)
    }
    // ... 20 more lines
}
\```
```

**Good:**
```markdown
Error handling pattern: see `internal/api/user.go:34`. Wrap errors with context, return to caller, log only at the handler level.
```

---

## 9. Time-sensitive instructions

Temporary instructions with no expiry mechanism. They accumulate and become misleading.

**Bad:**
```markdown
Until March 2025, use the v1 API endpoint. After that, switch to v2.
```

**Good:**
```markdown
Use the v2 API endpoint (`/api/v2/`). The v1 endpoint is deprecated and will be removed.
```

If a temporary instruction is truly needed, add a date and a TODO:

```markdown
<!-- TODO: remove after 2025-06-01 --> Use `--legacy-peer-deps` flag until npm 11 migration is complete.
```

---

## 10. README confusion

Mixing user-facing setup instructions (how to install, configure, run) with agent behavior rules. These serve different audiences.

**Bad:** AGENTS.md that starts with "Welcome to ProjectX! To get started, clone the repo and run `npm install`..."

**Good:** AGENTS.md contains agent-specific instructions only. Setup steps live in README.md. If both need the same commands, AGENTS.md lists them for the agent; README.md explains them for humans.

---

## 11. Describing code

Explaining what functions or modules do. This is Layer 1 -- agents can read the code and understand it. AGENTS.md should explain what agents *can't* infer: constraints, gotchas, non-obvious relationships.

**Bad:**
```markdown
The `UserService` class handles user CRUD operations. The `create` method validates input, hashes the password, and stores the user in the database.
```

**Good:**
```markdown
`UserService.create` triggers an async welcome email via the event bus. Tests must mock `events.Publish` or they'll hit the real email service.
```

---

## 12. Missing boundaries

No explicit "Always/Ask first/Never" section. Without boundaries, agents make their own judgment calls about destructive operations.

**Bad:** An AGENTS.md with Commands, Environment, and Conventions sections but no mention of what's off-limits.

**Good:** See the Boundaries section in [template.md](template.md#4-boundaries).

---

## 13. Cramming org context

Architecture decisions, cross-repo API contracts, team structure, and ADRs stuffed into a per-repo AGENTS.md. This is Layer 3 content -- it belongs in an architecture repo or shared documentation, not in individual repos.

**Bad:**
```markdown
## Architecture
Our platform consists of 12 microservices. The Order Service communicates with the Payment Service via gRPC. The User Service uses REST. All services must follow ADR-007 (event sourcing) and ADR-012 (circuit breakers)...
```

**Good:**
```markdown
For cross-service architecture and ADRs, see the [architecture repo](https://github.com/org/architecture).
```

Or use BOOKMARKS.md to reference specific ADRs that affect this repo.

---

## 14. Cargo-cult copying

Pasting another team's AGENTS.md without customizing it. Every repo has different tools, conventions, and boundaries. A copied file contains instructions that don't apply and misses instructions that do.

**Bad:** Copy-pasting a teammate's AGENTS.md and changing the project name.

**Good:** Use a skill or template to scaffold the file, then customize every section for this specific repo. Delete anything that doesn't apply.

---

## 15. Trusting auto-generated output

Accepting an LLM-generated AGENTS.md without review. Research (ETH Zurich 2026) shows auto-generated context files reduce task success by 2-3% and increase costs by 20%+ when they duplicate discoverable information. The problem isn't generation -- it's the redundancy that generation produces.

**Bad:** Running a tool to generate AGENTS.md and committing the output as-is.

**Good:** Use generation as a scaffold. Review every line. Delete anything the agent can discover from the code. The final file should be shorter than the generated one.
