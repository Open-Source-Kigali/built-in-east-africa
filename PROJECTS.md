# Open Source Projects

Open source tools built by developers in the Open Source Kigali community. Use them, report problems, and help improve them.

**On this page:** [Projects](#projects) · [Start contributing](#start-contributing) · [Add your project](#add-your-project) · [For maintainers](#for-maintainers)

## Projects

| Project | Category | What it does | Tech | License |
| --- | --- | --- | --- | --- |
| [drop-relay](#drop-relay) | Cloud & DevOps | Self-hosted mail server for your apps | Go | Apache-2.0 |
| [LogMachine](#logmachine) | Cloud & DevOps | Real-time logs for teams | Python, JavaScript, Go, Rust, PHP | MIT (see below) |
| [rabbit-hole](#rabbit-hole) | Open Tools | File transfer from the command line | Rust | MIT |

### drop-relay

Send email from your apps through a server you run yourself. It accepts mail over HTTP or SMTP, signs it with DKIM, and can forward incoming mail to a webhook.

- **Useful if:** you want to run your own email sending instead of paying an external service
- **Code:** https://github.com/dropin-labs/drop-relay
- **Open tasks:** https://github.com/dropin-labs/drop-relay/issues
- **Contribution guide:** see `CONTRIBUTING.md` in the repository
- **Maintainer:** [@Iradukunda-Fils](https://github.com/Iradukunda-Fils), DropIn

### LogMachine

Collect logs from several services and follow them live with your team. Use the hosted version or host it yourself.

- **Useful if:** your logs are spread over several servers or languages
- **Code:** https://github.com/logmachine (one repository per language)
- **Website:** https://logmachine.org
- **License:** MIT for the Python, JavaScript, PHP and Rust SDKs. Check the repository for the others.
- **Maintainer:** [Buffer Punk](https://bufferpunk.com)

### rabbit-hole

Send files and folders exactly as they are, without zipping them first. Nothing is stored in between, and each block is checked on arrival.

- **Useful if:** you need to send large files or whole folders to someone
- **Code:** https://github.com/DavidMANZI-093/rabbit-hole
- **Open tasks:** https://github.com/DavidMANZI-093/rabbit-hole/issues
- **Maintainer:** [@DavidMANZI-093](https://github.com/DavidMANZI-093)

## Start contributing

You do not need to be an expert. Unclear instructions are a real problem, and reporting them is a real contribution.

1. Pick one project and install it by following its README.
2. Note anything that fails or confuses you.
3. Check the open issues. If nobody has reported it, open a new one.
4. Want to fix it? Comment on the issue first, so two people do not do the same work.
5. Open a small pull request that solves one problem.

## Add your project

Your project can be listed if:

- the repository is public
- it has an open source license, such as MIT or Apache-2.0
- its README explains what it does and how to run it
- a maintainer can answer issues and pull requests

**With a pull request:** add one row to the table and one section below it, using this format:

```markdown
### project-name

What it does, in one or two sentences.

- **Useful if:** who needs it, and when
- **Code:** link to the repository
- **Open tasks:** link to the issues
- **Maintainer:** @github-username
```

**New to GitHub?** [Open an issue](https://github.com/Open-Source-Kigali/about-open_source_kigali/issues/new/choose) with your link and one sentence about the project. We will add it for you.

## For maintainers

To make your project easy to join:

- keep at least three small tasks open, labelled `good first issue`
- say in each task what to change, where, and how to check the result
- try to give a first reply within 48 hours, even a short one
- thank contributors by name

A project whose repository is archived or no longer public will be removed from this list.
