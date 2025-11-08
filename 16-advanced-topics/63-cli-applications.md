# CLI Applications
> Command-line tools with Node.js

## সূচিপত্র
- [CLI Basics](#cli-basics)
- [Commander.js](#commanderjs)
- [Inquirer.js](#inquirerjs)
- [CLI Publishing](#publishing)

---

## CLI Basics

```javascript
#!/usr/bin/env node

// Access arguments
const args = process.argv.slice(2);
console.log('Arguments:', args);

// Exit codes
process.exit(0); // Success
process.exit(1); // Error
```

### package.json

```json
{
  "name": "mycli",
  "version": "1.0.0",
  "bin": {
    "mycli": "./bin/cli.js"
  }
}
```

---

## Commander.js

```bash
npm install commander
```

```javascript
#!/usr/bin/env node
import { program } from 'commander';

program
  .name('mycli')
  .description('My CLI tool')
  .version('1.0.0');

program
  .command('create <name>')
  .description('Create a new project')
  .option('-t, --template <type>', 'Project template')
  .action((name, options) => {
    console.log(`Creating project: ${name}`);
    console.log(`Template: ${options.template || 'default'}`);
  });

program
  .command('list')
  .description('List all projects')
  .action(() => {
    console.log('Listing projects...');
  });

program.parse();
```

---

## Inquirer.js

```bash
npm install inquirer chalk ora
```

```javascript
import inquirer from 'inquirer';
import chalk from 'chalk';
import ora from 'ora';

const answers = await inquirer.prompt([
  {
    type: 'input',
    name: 'name',
    message: 'Project name:',
    default: 'my-project'
  },
  {
    type: 'list',
    name: 'template',
    message: 'Choose template:',
    choices: ['basic', 'api', 'fullstack']
  },
  {
    type: 'confirm',
    name: 'git',
    message: 'Initialize git?',
    default: true
  }
]);

const spinner = ora('Creating project...').start();

// Do work
await createProject(answers);

spinner.succeed(chalk.green('Project created!'));
```

---

## CLI Publishing

```bash
# Link locally for testing
npm link

# Test command
mycli create myapp

# Publish to npm
npm publish
```

---

**পরবর্তী**: [Email Handling](./64-email-handling.md)
