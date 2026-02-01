# CLAUDE.md - AI Assistant Context for n8n_laurazini

> This file provides context and guidelines for AI assistants working on this repository.

## Project Overview

**n8n_laurazini** is an n8n-related automation project. n8n is a workflow automation platform that allows connecting various services and automating tasks.

### Repository Status

This repository is in its initial setup phase. As the project evolves, this document should be updated to reflect the actual structure and conventions.

---

## Project Structure

```
n8n_laurazini/
├── .git/                    # Git repository
├── CLAUDE.md                # This file - AI assistant context
├── README.md                # Project documentation (to be created)
├── package.json             # Node.js dependencies and scripts (to be created)
├── tsconfig.json            # TypeScript configuration (if using TypeScript)
├── .env.example             # Environment variables template
├── .gitignore               # Git ignore rules
│
├── workflows/               # n8n workflow definitions (JSON)
│   └── *.json               # Exported workflow files
│
├── nodes/                   # Custom n8n nodes (if extending n8n)
│   └── [NodeName]/
│       ├── [NodeName].node.ts
│       └── [NodeName].node.json
│
├── credentials/             # Custom credential types
│   └── [CredentialName].credentials.ts
│
├── src/                     # Source code
│   ├── index.ts             # Main entry point
│   └── ...
│
├── dist/                    # Compiled output (git-ignored)
├── tests/                   # Test files
└── docs/                    # Additional documentation
```

---

## Development Commands

### Standard npm Scripts

```bash
# Install dependencies
npm install

# Development mode with hot reload
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint code
npm run lint

# Format code
npm run format

# Start production server
npm start
```

### n8n-Specific Commands

```bash
# Start n8n locally
n8n start

# Start n8n with tunnel (for webhooks)
n8n start --tunnel

# Export workflows
n8n export:workflow --all --output=workflows/

# Import workflows
n8n import:workflow --input=workflows/workflow.json

# List credentials
n8n export:credentials --all
```

---

## Technology Stack

| Category | Technology |
|----------|------------|
| Runtime | Node.js (v18+) |
| Language | TypeScript |
| Workflow Engine | n8n |
| Package Manager | npm/pnpm |
| Testing | Jest |
| Linting | ESLint |
| Formatting | Prettier |

---

## Code Conventions

### General Guidelines

1. **TypeScript**: Use strict TypeScript with proper typing
2. **ES Modules**: Use ES module imports/exports
3. **Async/Await**: Prefer async/await over raw promises
4. **Error Handling**: Always handle errors explicitly
5. **Naming**: Use camelCase for variables/functions, PascalCase for classes/types

### n8n Node Development

When creating custom n8n nodes:

```typescript
// Node naming: PascalCase with "Node" suffix
export class MyServiceNode implements INodeType {
  description: INodeTypeDescription = {
    displayName: 'My Service',
    name: 'myService',
    group: ['transform'],
    version: 1,
    description: 'Description of what this node does',
    defaults: {
      name: 'My Service',
    },
    inputs: ['main'],
    outputs: ['main'],
    properties: [
      // Node properties
    ],
  };

  async execute(this: IExecuteFunctions): Promise<INodeExecutionData[][]> {
    // Implementation
  }
}
```

### Workflow Conventions

- Store workflow exports in `workflows/` directory
- Use descriptive workflow names
- Add notes to complex workflows
- Version control workflow changes

---

## Environment Variables

Create a `.env` file based on `.env.example`:

```bash
# n8n Configuration
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http

# Database (if using external)
DB_TYPE=sqlite
# DB_POSTGRESDB_HOST=localhost
# DB_POSTGRESDB_PORT=5432
# DB_POSTGRESDB_DATABASE=n8n
# DB_POSTGRESDB_USER=n8n
# DB_POSTGRESDB_PASSWORD=

# Execution Settings
EXECUTIONS_DATA_SAVE_ON_ERROR=all
EXECUTIONS_DATA_SAVE_ON_SUCCESS=none

# Timezone
GENERIC_TIMEZONE=UTC

# API Keys (add as needed)
# SERVICE_API_KEY=
```

---

## Git Workflow

### Branch Naming

- `main` / `master` - Production-ready code
- `develop` - Integration branch
- `feature/*` - New features
- `fix/*` - Bug fixes
- `claude/*` - AI assistant work branches

### Commit Messages

Follow conventional commits:

```
type(scope): description

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```
feat(nodes): add custom API integration node

- Implements OAuth2 authentication
- Supports CRUD operations
- Includes rate limiting

Closes #123
```

---

## Testing Guidelines

### Test Structure

```typescript
describe('NodeName', () => {
  describe('execute', () => {
    it('should handle success case', async () => {
      // Test implementation
    });

    it('should handle error case', async () => {
      // Test implementation
    });
  });
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

---

## Common Tasks for AI Assistants

### Adding a New Workflow

1. Create the workflow in n8n UI
2. Export to `workflows/` directory
3. Document the workflow purpose in README

### Creating a Custom Node

1. Create node file in `nodes/[NodeName]/`
2. Implement `INodeType` interface
3. Add to node registration
4. Write tests
5. Update documentation

### Debugging

- Check n8n logs: `~/.n8n/logs/`
- Enable debug mode: `export N8N_LOG_LEVEL=debug`
- Use n8n's built-in execution data for debugging workflows

---

## Important Files Reference

| File | Purpose |
|------|---------|
| `package.json` | Dependencies and scripts |
| `tsconfig.json` | TypeScript configuration |
| `.env` | Environment variables (git-ignored) |
| `.env.example` | Environment template |
| `workflows/*.json` | n8n workflow definitions |

---

## External Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community Nodes](https://docs.n8n.io/integrations/community-nodes/)
- [n8n GitHub](https://github.com/n8n-io/n8n)
- [Creating Custom Nodes](https://docs.n8n.io/integrations/creating-nodes/)

---

## Notes for AI Assistants

1. **Always read before editing**: Understand existing code before making changes
2. **Preserve workflow integrity**: Be careful when editing workflow JSON files
3. **Test changes**: Run tests after modifications
4. **Update documentation**: Keep this file and README updated
5. **Handle credentials carefully**: Never commit sensitive credentials
6. **Follow n8n patterns**: Use established n8n conventions for nodes and workflows

---

*Last updated: 2026-02-01*
*Repository initialized - update this document as the project structure evolves.*
