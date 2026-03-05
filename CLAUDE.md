# Claude Code Configuration

This file contains guidelines and preferences for working with Claude on the `gpt-ai-assistant` CLI project.

## Project Overview

- **Type:** CLI Tool (Node.js/Express API)
- **Main Entry:** `api/index.js`
- **Package Manager:** npm

## Development Workflow

### Before Committing

Claude must verify all changes by running:

1. **Linting:** `npx eslint .`
   - Checks code quality and style compliance
   - Follows airbnb ESLint config

2. **Testing:** `npm test`
   - Runs Jest test suite
   - Must pass before committing

3. **Verification:** `npm start` (quick verification)
   - Ensures the application can start without errors

If any of these steps fail, fix the issues before committing.

## Code Standards

- **Code Style:** ESLint with airbnb-config
- **Testing Framework:** Jest
- **Module System:** ES modules (`"type": "module"`)
- **Node Version:** Compatible with current LTS

## Git Practices

- **Branch Protection:** All work goes to the designated feature branch (`claude/update-claude-md-*`)
- **Commits:** Use clear, descriptive commit messages
- **Push Strategy:** Always use `-u` flag: `git push -u origin <branch>`
- **Confirmation Required:** Ask before destructive operations (force push, branch deletion, hard resets)

## File Organization

```
gpt-ai-assistant/
├── api/                    # Application code
├── test/                   # Test files
├── node_modules/           # Dependencies (gitignored)
└── package.json           # Project config
```

## Dependencies

Key packages:
- **express:** Web framework
- **axios:** HTTP client
- **dotenv:** Environment configuration
- **gpt-3-encoder:** GPT token encoding

## Environment Setup

- Use `.env` file for local configuration (not committed)
- Required for API keys and sensitive data

## Special Instructions

- No destructive operations without user confirmation
- Run full test/lint suite before pushing
- Maintain backward compatibility when possible
- Update version in `package.json` for releases

## Helpful Commands

```bash
npm install              # Install dependencies
npm run dev             # Development mode (with nodemon)
npm start               # Run the application
npm test                # Run tests
npx eslint .            # Check linting
npx eslint . --fix      # Auto-fix linting issues
```

---

*Last updated: 2026-03-05*
