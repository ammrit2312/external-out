# Figma ↔ Component Library Sync System — Full Specification

## Overview

Build a bidirectional sync system between a React component library and Figma, with Bitbucket as the version control platform. The primary direction is **Code → Figma** (keep Figma updated when developers ship), with a secondary **Figma → Bitbucket** flow (auto-create PRs when designers publish changes).

---

## Tech Stack

- **Frontend:** React + TypeScript + Storybook
- **Version Control:** Bitbucket (not GitHub) — use Bitbucket REST API v2 and Bitbucket Pipelines
- **Figma:** Organisation plan (access to Variables API, shared libraries, org-level webhooks, branch mode)
- **Component Library:** Mix of custom components and third-party libraries (e.g. MUI, Radix, shadcn — exact libraries TBD)
- **Serverless:** Vercel Functions or Cloudflare Workers for webhook handling
- **Auth:** Bitbucket App Password (`repository:write`, `pullrequest:write` scopes) stored as encrypted pipeline env vars; Figma Personal Access Token or OAuth

---

## Flow 1: Code → Figma (Primary)

### Trigger
Bitbucket Pipelines on push/merge to `main`, scoped to changes in `src/components/**` or `src/tokens/**`.

### Pipeline Steps

1. **Extract component metadata** using `react-docgen-typescript` + `ts-morph`
2. **Apply extraction strategy** based on component type (see Component Classification below)
3. **Diff** against `figma-sync/snapshot.json` committed in the repo
4. **Call Figma REST API** to upsert components and design tokens in the shared org library file
5. **Commit updated snapshot** back to the repo via the pipeline

### What Gets Synced to Figma

| From Code | To Figma |
|---|---|
| Component name + JSDoc description | Figma component name + description |
| TypeScript prop union types | Figma component properties / variant values |
| Variant combinations from Storybook stories | Figma component sets |
| Design tokens (colors, spacing, radii, typography) | Figma Variables collections |

### Figma API Constraints to Respect

- The REST API **cannot create component visuals/geometry** — only metadata and properties
- New components get created as **stubs** with correct properties; a Figma comment + Slack notification is sent asking a designer to add visuals
- Existing components (prop changes, new variants, token updates) are **fully automated**
- Target a **single shared org library file** — Figma's org library system handles distribution to all projects automatically

---

## Flow 2: Figma → Bitbucket (Secondary)

### Trigger Options (any of these work, preference flexible)
- Figma org-level webhook on `FILE_VERSION_CREATED` or `LIBRARY_PUBLISH` → hits a serverless function
- A "Push to Bitbucket" button inside a custom Figma plugin
- Scheduled Bitbucket Pipeline (nightly/weekly)

### Serverless Function Steps

1. Fetch updated Figma Variables + component metadata via REST API
2. Diff against `figma-sync/snapshot.json` in the repo
3. If diff found → use Bitbucket REST API v2 to:
   - Create a new branch
   - Commit changed token files (`src/tokens/`, `figma-sync/snapshot.json`)
   - Open a Pull Request with a diff summary as the description

---

## Component Classification & Extraction Strategy

The extraction pipeline must handle three categories of components:

### Category 1 — Pure custom components
Full TypeScript source available. Parse directly with `react-docgen-typescript`. Fully automated.

### Category 2 — Wrapped third-party components
Custom component wraps a third-party import internally. Use **JSDoc annotations** as the explicit contract:

```ts
/**
 * @figma-component
 * @figma-variants variant=primary|secondary|ghost, size=sm|md|lg
 * @figma-ignore-props className, sx, style
 * @figma-description Primary action button
 */
export const Button = ({ variant, size, ...props }: ButtonProps) => (
  <MuiButton {...props} />
)
```

The sync script reads these annotations as source of truth, ignoring what the AST parser infers from `...props`.

### Category 3 — Re-exported or extended third-party components
Maintain a manual manifest file committed to the repo. Added once per third-party component, automated after that:

```json
// figma-sync/third-party-manifest.json
{
  "TextField": {
    "source": "@mui/material",
    "figmaComponentId": "123:456",
    "syncedProps": {
      "variant": "outlined | filled | standard",
      "size": "small | medium",
      "disabled": "boolean",
      "error": "boolean"
    },
    "description": "MUI TextField — extended with org tokens"
  }
}
```

For components that extend third-party types (`interface InputProps extends TextFieldProps`), merge parsed own props with manifest inherited props — own props win on conflict.

### CI Guardrail
If a re-exported third-party component is detected that is **not** in the manifest and has no `@figma-component` annotation, the pipeline must **fail with a clear actionable message** rather than silently skip:

```
⚠️  Found re-export of '@radix-ui/react-dialog' (Dialog)
    Not in third-party-manifest.json and has no @figma-component annotation.
    Add it to the manifest or annotate the wrapper before Figma sync can proceed.
```

---

## Extraction Pipeline Logic

```
src/components/
      │
      ▼
 react-docgen-typescript + ts-morph
      │
      ├── @figma-component annotation? → use annotated props
      ├── Pure own component? → use parsed props
      ├── Extends third-party? → merge parsed props + manifest inherited props
      └── Pure re-export with no annotation? → fail CI with actionable error
      │
      ▼
 Merge with third-party-manifest.json
      │
      ▼
 Diff against figma-sync/snapshot.json
      │
      ▼
 Figma REST API upsert (components + variables)
      │
      ▼
 Commit updated snapshot.json back to repo
```

---

## Repo File Structure

```
/figma-sync/
  snapshot.json              ← last known Figma state, committed to repo (diff source of truth)
  component-map.json         ← maps React component name → Figma node IDs
  third-party-manifest.json  ← manually maintained registry of third-party components

/scripts/
  extract-components.ts      ← parses component metadata
  sync-to-figma.ts           ← calls Figma REST API
  figma-to-bitbucket.ts      ← webhook handler logic (Figma → Bitbucket PR)

bitbucket-pipelines.yml      ← CI pipeline definition
```

---

## Key Libraries

| Purpose | Library |
|---|---|
| Component parsing | `react-docgen-typescript`, `ts-morph` |
| Figma API | `@figma/rest-api-spec` + raw fetch |
| Design token transformation | `style-dictionary` |
| Bitbucket API | Bitbucket REST API v2 (raw fetch or `bitbucket` npm package) |
| PR/branch creation | Bitbucket REST API v2 |
| Webhook handler runtime | Vercel Functions or Cloudflare Workers |

---

## Bitbucket Pipelines Config (skeleton)

```yaml
pipelines:
  branches:
    main:
      - step:
          name: Sync components to Figma
          trigger: automatic
          condition:
            changesets:
              includePaths:
                - "src/components/**"
                - "src/tokens/**"
          script:
            - npm ci
            - npx ts-node scripts/extract-components.ts
            - npx ts-node scripts/sync-to-figma.ts
            - git config user.email "ci@yourorg.com"
            - git config user.name "Figma Sync Bot"
            - git add figma-sync/snapshot.json figma-sync/component-map.json
            - git commit -m "chore: update figma snapshot" || echo "No changes to commit"
            - git push
```

---

## Bitbucket PR Creation (skeleton)

```ts
async function createBitbucketPR({ workspace, repo, branch, title, description, files }) {
  const base = `https://api.bitbucket.org/2.0/repositories/${workspace}/${repo}`
  const headers = {
    "Authorization": `Bearer ${process.env.BITBUCKET_TOKEN}`,
    "Content-Type": "application/json"
  }

  // 1. Create branch from main
  await fetch(`${base}/refs/branches`, {
    method: "POST", headers,
    body: JSON.stringify({ name: branch, target: { hash: "main" } })
  })

  // 2. Commit changed files to branch
  await commitFilesToBitbucket({ workspace, repo, branch, files, headers })

  // 3. Open PR
  await fetch(`${base}/pullrequests`, {
    method: "POST", headers,
    body: JSON.stringify({
      title,
      description,
      source: { branch: { name: branch } },
      destination: { branch: { name: "main" } },
      close_source_branch: true
    })
  })
}
```

---

## What Is and Isn't Automated

| Task | Automated | Manual (once) |
|---|---|---|
| Design tokens (colors, spacing, typography) synced to Figma Variables | ✅ | — |
| Existing component prop/variant updates | ✅ | — |
| New component stub creation in Figma | ✅ | Designer adds visuals after stub is created |
| Figma → Bitbucket PR on publish | ✅ | — |
| Wrapped third-party component sync | ✅ after annotation | Add `@figma-component` JSDoc once |
| Re-exported third-party component | ✅ after manifest entry | Add to `third-party-manifest.json` once |
| Component visual/pixel design in Figma | ❌ API limitation | Always designer-owned |

---

## Build Order

1. `extract-components.ts` — parse own + wrapped + manifest components into unified metadata shape
2. `sync-to-figma.ts` — upsert components and variables to Figma org library via REST API
3. `bitbucket-pipelines.yml` — trigger on main, run extract + sync, commit snapshot
4. Figma webhook handler + `figma-to-bitbucket.ts` — diff and open Bitbucket PR
5. (Optional) Figma plugin with "Push to Bitbucket" button as alternative trigger for Flow 2
