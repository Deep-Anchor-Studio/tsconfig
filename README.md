# @deepanchor/tsconfig

Shared TypeScript configurations for Deep Anchor Studio projects.

## Configs

| Config | Use case |
|--------|----------|
| `base.json` | Shared strict settings (extended by all others) |
| `nextjs.json` | Next.js App Router projects |
| `react-native.json` | React Native / Expo projects |
| `node.json` | Node.js backend services |

## Usage

Install from GitHub:

```bash
npm install -D Deep-Anchor-Studio/tsconfig typescript
```

In your `tsconfig.json`:

```json
{
  "extends": "@deepanchor/tsconfig/nextjs.json",
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

## Base Settings

All configs inherit these strict settings:

- `strict: true`
- `noUncheckedIndexedAccess: true`
- `verbatimModuleSyntax: true`
- `forceConsistentCasingInFileNames: true`
- `isolatedModules: true`
