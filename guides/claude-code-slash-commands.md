# Creating Custom Slash Commands for Claude Code

## Overview

Slash commands in Claude Code are shortcuts that allow you to execute pre-defined prompts and workflows. While Claude Code comes with many built-in commands (like `/clear`, `/init`, `/model`), you can create your own custom commands for repetitive tasks specific to your project.

## Why Create Custom Commands?

Custom commands are ideal for:
- Common project tasks you perform repeatedly
- Complex prompts with specific context requirements
- Standardizing workflows across your project
- Encapsulating detailed instructions with reusable arguments

## Setting Up a Custom Command

### Step 1: Create the Commands Directory

First, create the necessary folder structure in your project:

```bash
.claude/
└── commands/
```

If the `.claude` folder doesn't exist, create it first. Then add a `commands` folder inside it.

### Step 2: Create Your Command File

Inside the `commands` folder, create a markdown file named after your command:

```
.claude/commands/ui-component.md
```

The filename (minus the `.md` extension) becomes your command name. So `ui-component.md` creates the `/ui-component` command.

### Step 3: Write Your Command Instructions

A command file is essentially a detailed prompt that Claude Code will use. Here's the basic structure:

#### Simple Command (No Arguments)

```markdown
# Task
Create a new UI component in the components/ui folder.

# Instructions
- Component should be a functional component
- Use PascalCase naming
- Add appropriate TypeScript types
- Include basic styling
- Create a test file
- Add to preview page for testing
```

#### Advanced Command (With Arguments)

For commands that accept arguments, add front matter and argument parsing:

```markdown
---
description: Create a UI component in this directory
argHint: <name> | <summary>
---

# Context
- [name]: $ARGUMENTS (extract the component name from arguments)
- [summary]: $ARGUMENTS (extract the component summary from arguments)

# Task
Create a new UI component called [name] based on this summary: [summary]

# Instructions
1. Create component in components/ui/[name] folder
2. Component file should be named [name].tsx
3. Use the [summary] to guide component functionality
4. Add these variants: primary, secondary, success, warning, danger
5. Add sizes: small, medium, large
6. Include @styles/theme.css for theming variables
7. Create test file: [name].test.tsx
8. Run tests until they pass
9. Add component to preview page only
```

## Using File Context in Commands

You can reference other files as context using the `@` symbol:

```markdown
# Instructions
- Use colors from @styles/theme.css
- Follow patterns from @components/ui/Button.tsx
- Add to @pages/preview.tsx
```

## Argument Handling

### Single Argument
When expecting one argument, capture it directly:
```markdown
# Context
Component name: $ARGUMENTS
```

### Multiple Arguments
For multiple arguments, use a delimiter (like `|`) and parse them:
```markdown
---
argHint: <name> | <summary>
---

# Context
- [name]: $ARGUMENTS (first argument before |)
- [summary]: $ARGUMENTS (second argument after |)
```

Then reference these parsed values using `[name]` and `[summary]` throughout your instructions.

## Activating Your Command

**Important:** After creating or modifying a command file, you must restart your Claude Code session for changes to take effect:

1. Exit the current session
2. Start Claude Code again
3. Your command will now appear in the slash command list

## Using Your Custom Command

### Without Arguments
```
/ui-component
```

### With Arguments
```
/ui-component icon | An icon component with circular background
```

Press Tab after selecting a command to see the argument hint.

## Best Practices

### 1. Be Specific
Provide detailed instructions about:
- File locations and naming conventions
- Code patterns to follow
- Testing requirements
- Integration points

### 2. Use Context Variables
Load relevant files to ensure consistency:
```markdown
- Follow the component structure in @components/ui/Card.tsx
- Use the utility functions from @utils/helpers.ts
```

### 3. Handle Edge Cases
Include instructions for:
- Error handling
- Accessibility requirements
- Performance considerations
- Documentation needs

### 4. Test Your Commands
After creating a command:
1. Test with various inputs
2. Verify file creation in correct locations
3. Check that generated code follows your standards
4. Ensure tests pass if included

### 5. Document Arguments Clearly
Use descriptive `argHint` values:
```yaml
argHint: <component-name> | <brief-description> | <variant-count>
```

## Example Commands

### Database Migration Command
**File:** `.claude/commands/db-migration.md`
```markdown
---
description: Create a new database migration
argHint: <migration-name> | <description>
---

# Context
- [name]: $ARGUMENTS (migration name, e.g., "add-user-table")
- [description]: $ARGUMENTS (what this migration does)

# Task
Create migration: [name]

# Instructions
1. Create file: migrations/[timestamp]_[name].sql
2. Add UP migration based on [description]
3. Add DOWN migration to reverse changes
4. Update migrations index
5. Run migration test
```

### API Endpoint Command
**File:** `.claude/commands/api-endpoint.md`
```markdown
---
description: Create a new API endpoint
argHint: <method> | <path> | <description>
---

# Context
- [method]: $ARGUMENTS (GET, POST, PUT, DELETE)
- [path]: $ARGUMENTS (e.g., /users/:id)
- [description]: $ARGUMENTS (endpoint purpose)

# Task
Create [method] endpoint at [path]

# Instructions
1. Create route handler in routes/[path].ts
2. Add validation schema
3. Implement business logic
4. Add error handling
5. Create integration test
6. Update API documentation
```

### React Hook Command
**File:** `.claude/commands/react-hook.md`
```markdown
---
description: Create a custom React hook
argHint: <hook-name> | <purpose>
---

# Context
- [name]: $ARGUMENTS (hook name without 'use' prefix)
- [purpose]: $ARGUMENTS (what the hook does)

# Task
Create custom hook: use[name]

# Instructions
1. Create hooks/use[name].ts
2. Implement hook logic for [purpose]
3. Add TypeScript types
4. Create test file
5. Add usage example in comments
6. Export from hooks/index.ts
```

## Troubleshooting

### Command Not Appearing
- Ensure file is in `.claude/commands/` directory
- File must have `.md` extension
- Restart Claude Code session after adding/modifying

### Arguments Not Working
- Check front matter syntax is valid YAML
- Ensure `$ARGUMENTS` is properly referenced
- Use consistent bracket notation for parsed values

### Command Execution Issues
- Verify all referenced files (@file) exist
- Check that instructions are clear and unambiguous
- Test with simpler version first, then add complexity

## Advanced Tips

### Conditional Logic
You can include conditional instructions:
```markdown
# Instructions
- If component has onClick prop, add event handling
- If size prop exists, add size variants
- If theme is dark mode, use appropriate color scheme
```

### Command Chaining
Reference other commands or suggest follow-ups:
```markdown
# Final Steps
- Run /test to verify all tests pass
- Consider running /lint to check code style
```

### Template Variables
Create reusable patterns:
```markdown
# Templates
Standard component structure:
- Props interface
- Component function
- Default props
- Export statement

Apply this structure to [name] component
```

## Conclusion

Custom slash commands in Claude Code are powerful tools for automating repetitive tasks and ensuring consistency across your project. By encapsulating complex instructions and context into reusable commands, you can significantly speed up your development workflow while maintaining code quality and standards.

Remember to:
- Start simple and iterate
- Test thoroughly before relying on commands
- Update commands as your project evolves
- Share useful commands with your team

Happy coding with Claude Code!