# Security Policy

This policy covers every repository in the Windjammer organization unless a
repository has its own `SECURITY.md`, in which case that file takes precedence.

## Reporting a vulnerability

**Please do not report security vulnerabilities in public issues, pull requests
or discussions.**

Report them privately instead:

1. Open the affected repository on GitHub.
2. Go to the **Security** tab and choose **Report a vulnerability**.
3. Describe the issue. The report is visible only to you and the maintainers.

We will work with you on the fix in that private advisory and credit you when
it is published, unless you prefer to stay anonymous.

### What helps us most

- The affected repository, version, tag or commit.
- Steps to reproduce, ideally with a minimal example.
- What an attacker could do with it, as you understand it.
- Any proof of concept, if you have one.

### What to expect

- **Acknowledgement:** within 48 hours.
- **First assessment:** within 7 days.
- **Fix:** prioritised by severity. Critical issues come first and ship as
  patch releases.
- **Disclosure:** we publish the advisory once a fixed release is available.

## Supported versions

Security fixes go into the latest release line of each project. Each
repository's own `SECURITY.md` lists its supported versions where they differ.

## Running untrusted code

The Windjammer compiler runs build tools and generates code that is compiled
natively. Treat compiling an untrusted Windjammer project the way you would
treat building an untrusted Rust or C project: use a container, VM or other
sandbox.
