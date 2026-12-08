<p>
  <a href="https://www.alobreach.com"><img src="https://www.alobreach.com/icon-192.png" alt="Alobreach" width="72"></a>
</p>

# Alobreach

**Automated CVE remediation for Java and Maven.**

When a critical vulnerability is reported in a dependency, Alobreach runs as a job in your own GitHub Actions and:

1. **Arms** a test of your own code that fails on the flaw.
2. **Fixes**: upgrades the dependency and adapts your code if the upgrade breaks it.
3. **Flips**: the same untouched test now passes.
4. **Proves**: opens one pull request with a report an auditor can read.

A human reviews and merges. Alobreach never merges or deploys, and your code stays in your CI.

## Pull requests from this organization

We contribute dependency upgrades and CVE fixes to open source projects maintained by software vendors. Each pull
request is built and tested before it is opened, and comes with the code changes the upgrade needs.

## Want this on your repositories?

If you maintain a Java/Maven product across several versions and want an automated audit of your projects,
contact us at **[alobreach.com](https://www.alobreach.com)**.
