This template documents how to review code. Helpful for new and remote employees to get and stay aligned.

# Preparing Code for Review

Preparation sets your reviewers up for success

## Commit Messages

Make sure your commit messages are descriptive and succinct. Commit messages should be structured as such:

```jsx
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Examples

```jsx
fix: change var into let for several variables

scoping of var variables led to unexpected behaviour. changing "vars" into "lets" fixed scoping of the variables, thus removing unexpected behaviour.
```

```jsx
feat: a feature for recipients
```

### Types

`fix` - a commit of the type `fix` patches a bug in your codebase

`feat` - a commit of the type `feat` introduces a new feature to the codebase

`refactor` - a code change that neither fixes a bug nor adds a feature

`style` - changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)

`misc` - code changes that do not fall in any of the preceding types

### Best Practices

- Keep subject lines to 50 characters
- Use imperative tense in the subject line (e.g. "refactor this code" vs "refactoring this code")

### Github PR Descriptions

Your PR descriptions should be an extension of your commit messages. Write about both what the commit changes, and how you implemented the change. 

# Performing Code Reviews

### How to Review

- Make two passes over the PR if it's substantial.
  - On the first pass, come to an understanding of the code change at a high level.
  - On the second pass, pay more attention to semantic details.