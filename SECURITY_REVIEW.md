# Security Code Review: mcp-server-datadog

**Date:** 2026-02-12
**Scope:** Full codebase review
**Overall Risk:** Low to Medium

## Summary

This is a legitimate MCP server implementation for Datadog API integration. The codebase demonstrates good security practices overall, with a few areas for improvement.

---

## Findings

### HIGH Severity

#### 1. Query Injection in RUM Waterfall Tool

**File:** `src/tools/rum/tool.ts:178`

```typescript
filterQuery: `@application.name:${applicationName} @session.id:${sessionId}`
```

`applicationName` and `sessionId` are interpolated directly into a Datadog query string without sanitization or escaping. A malicious input like `* OR @type:error` as `applicationName` could bypass intended filters and return unintended data.

**Recommendation:** Quote or escape input values, or use the Datadog API's parameter-based filtering where available.

#### 2. No Confirmation Mechanism for Write Operations

**Files:** `src/tools/hosts/tool.ts`, `src/tools/downtimes/tool.ts`

Mutating operations (`mute_host`, `unmute_host`, `schedule_downtime`, `cancel_downtime`) modify Datadog state without any confirmation step. An LLM could inadvertently invoke these tools and affect production monitoring.

**Recommendation:** Consider adding a confirmation mechanism or separating read and write tools with different permission levels.

---

### MEDIUM Severity

#### 3. Full Request Arguments Logged in Error Handler

**File:** `src/index.ts:109`

```typescript
log('error', `Request: ${request.params.name}, ${JSON.stringify(request.params.arguments)} failed`, error.message, error.stack)
```

Full request arguments (query strings, hostnames, etc.) are written to stderr. If collected by a logging system, sensitive information could be unintentionally persisted.

**Recommendation:** Filter or truncate arguments before logging.

#### 4. Docker Container Runs as Root

**File:** `Dockerfile:30-39`

The final stage has no `USER` directive. The container runs with root privileges, increasing risk in case of container escape vulnerabilities.

**Recommendation:** Add a non-root user:

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```

#### 5. Missing `.dockerignore`

The builder stage `COPY . .` copies everything including `.git/`, tests, and configuration files into the build context. This could leak sensitive information during the build process.

**Recommendation:** Add a `.dockerignore` file excluding `.git`, `tests`, `coverage`, `node_modules`, `.env*`, etc.

#### 6. Full API Response Returned to Client

**Files:** Multiple tool handlers

Many handlers return `JSON.stringify(response.data)` or `JSON.stringify(response)`, sending the complete API response to the client. This could include internal metadata or PII from the Datadog account.

**Recommendation:** Map API responses to return only necessary fields.

---

### LOW Severity

#### 7. Query String Concatenation in Traces Tool

**File:** `src/tools/traces/tool.ts:38-42`

```typescript
query: [query, ...(service ? [`service:${service}`] : []),
  ...(operation ? [`operation:${operation}`] : [])].join(' ')
```

`service` and `operation` are concatenated into the query without sanitization. Similar injection risk as the RUM waterfall issue, but read-only impact reduces severity.

#### 8. Host URL Not Encoded

**File:** `src/tools/hosts/tool.ts:148`

```typescript
url: `https://app.datadoghq.com/infrastructure?host=${host.name}`
```

`host.name` is not URL-encoded. Special characters in hostnames could produce malformed URLs.

**Recommendation:** Use `encodeURIComponent()`.

#### 9. GitHub Actions Version Pinning

**Files:** `.github/workflows/ci.yml`, `.github/workflows/publish.yml`

Actions are pinned to major versions (e.g., `actions/checkout@v4`). SHA pinning (e.g., `actions/checkout@<sha>`) provides stronger supply chain protection.

#### 10. Lazy Validation of `DATADOG_STORAGE_TIER`

**File:** `src/tools/logs/tool.ts:17-29`

The `DATADOG_STORAGE_TIER` environment variable is validated only at tool invocation time. Invalid values silently fall back to `undefined`. Startup-time validation would catch misconfigurations earlier.

---

## Good Practices Observed

| Practice | Details |
|----------|---------|
| **Input validation** | All tools use Zod schemas for runtime validation |
| **Credential management** | Environment variables, `.gitignore` excludes `.env`, startup check for required keys |
| **stdio transport** | No HTTP server, no network exposure |
| **TypeScript strict mode** | `strict: true` in `tsconfig.json` |
| **Dependency locking** | `--frozen-lockfile` in CI and Docker |
| **npm provenance** | `--provenance` flag in publish workflow |
| **Install scripts disabled** | `--ignore-scripts` in Docker builds |
| **Least privilege** | CI workflow permissions are properly scoped |
| **Vite security fix** | `pnpm.overrides` forces `vite >=6.3.4` |
| **Error log isolation** | Logs to stderr, not interfering with stdio transport |
