# Smoke Lab

Sandbox XRift world for trying mechanics, validating scene changes, and testing quick ideas before they become standalone worlds.

## Current State

- Template-derived starter world
- Good place for experiments that should not block the main showcase worlds
- Includes local spec and improvement log for future direction

## Local Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run typecheck
npm run build
```

## Upload To XRift

```bash
xrift login
xrift upload world
```

## Project Notes

- Design/spec: [WORLD_SPEC.md](./WORLD_SPEC.md)
- Iteration log: [IMPROVEMENT_LOG.md](./IMPROVEMENT_LOG.md)
- XRift config: [xrift.json](./xrift.json)

## GitHub Setup

If you also want to manage the sandbox independently on GitHub:

```bash
git remote add origin git@github.com:<your-account>/smoke-lab.git
git push -u origin main
```

