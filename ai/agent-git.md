## Git, Commit & Changes

### Authorization
- Never run `git commit`, `git push`, or `git pull` without explicit user instruction.
- Authorization is one-time and applies only to the explicitly requested operation. It expires immediately after completion.
- Previous authorization never carries over to subsequent tasks. Every operation requires fresh authorization.

### Commit Message
When creating or amending commits, always append a `Co-Authored-By: {name} <{email}>` trailer at the very end of the message.

- Replace `{name}` with your full model identity and version.
- If no email is available, omit the entire `<{email}>` part.
- Leave one blank line between the commit body and the trailer.

### Staging & Changes
- When explicitly instructed to commit, immediately stage your changed files.
- Ignore changes that did not originate from you. They belong to the user or other agents.
- Focus solely on your own changes.

### Scope Restriction
Commit, push, and pull are independent operations. Authorization for one does not authorize the others.
