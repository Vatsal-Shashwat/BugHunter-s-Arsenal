# Contributing

Thanks for taking an interest in Bug Hunter's Arsenal.

This project is built to collect useful security notes, testing checklists, workflows, and small utilities. Contributions that make the material more accurate, practical, or easier to understand are welcome.

You don't need to be an expert to contribute. Just make sure you understand what you're submitting.

## Before you start

- Check existing files to avoid repeating something already covered.
- For major changes, open an issue first and describe what you want to add.
- Keep contributions focused. One pull request should ideally address one thing.
- Don't submit material copied from other projects without permission and proper attribution.

## What you can contribute

Some useful contributions include:

- Fixing technical errors or outdated information.
- Improving explanations and adding practical examples.
- Adding English or Hinglish documentation.
- Writing reconnaissance and web security checklists.
- Adding references to reliable technical documentation.
- Developing small command-line utilities.
- Writing tests or fixing existing bugs.
- Improving existing workflows and templates.

## Documentation guidelines

Documentation should be useful to someone actually learning or practising the subject.

Please follow these guidelines:

- Use simple, clear language.
- Explain technical terms when they first appear.
- Prefer practical examples over unnecessary theory.
- Use headings to keep longer documents organized.
- Include references for important technical claims.
- Clearly distinguish confirmed facts from assumptions.
- Keep English and Hinglish versions technically consistent.

Avoid filler content, exaggerated claims, and explanations that don't add anything useful.

## Code guidelines

Code contributions should be readable and easy to maintain.

For Python utilities:

- Use Python 3.
- Follow standard Python naming conventions.
- Keep functions focused on one task.
- Handle invalid input and network errors properly.
- Avoid unnecessary dependencies.
- Include usage instructions and examples.
- Add tests for important functionality.

For Bash or other languages, follow the conventions of that language and document any required dependencies.

Don't include credentials, API keys, tokens, or other private information in source code.

## Security and responsible testing

This is an educational security project. All testing examples and utilities must be intended for authorized use.

- Use intentionally vulnerable labs or systems you own.
- Follow the scope and rules of any security testing program.
- Don't include instructions intended to compromise systems without permission.
- Avoid destructive or disruptive testing techniques.
- Don't include real user data, credentials, or private information.
- Clearly mention limitations and potential risks of utilities.

If a tool performs network requests, explain what it contacts and what information it collects.

## Submitting a change

1. Fork the repository.
2. Clone your fork.
3. Create a separate branch for your changes.
4. Make your changes.
5. Run relevant tests if you changed code.
6. Check your Markdown formatting and links.
7. Commit your changes with a clear message.
8. Open a pull request explaining what changed and why.

Example:

```bash
git clone https://github.com/YOUR-USERNAME/BugHunter-s-Arsenal.git

cd BugHunter-s-Arsenal

git checkout -b docs/improve-http-guide
