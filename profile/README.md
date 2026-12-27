**MuTMS** (Multi-Tenant Management System) is a GPL 3.0-licensed suite of plugins for Moodle™ LMS, bringing multi-tenancy, structured learning programs, certifications, training credits, and more to standard Moodle installations. MuTMS adds features that many Moodle administrators and organisations need but are not available in standard Moodle. It is built and maintained with over 20 years of experience developing Moodle and its forks. MuTMS is an independent open-source project, not affiliated with or endorsed by Moodle Pty Ltd.

All components work together as a coherent system but can also be used independently. MuTMS 5.3 is the current release for Moodle 5.3.x. Versions for Moodle 4.5.x and 5.0.x–5.2.x remain available, but they do not include everything introduced in 5.3. MuTMS is available in English, Czech and Italian, with preview translations for German, Spanish, French and Portuguese.

Releases are synchronised with official Moodle releases, ensuring security fixes and new features are available without delay. Moodle no longer provides security fixes for 5.0, so as a convenience they are backported to the MuTMS-patched Moodle 5.0 branch to give users additional time to migrate to 5.3. Plugin version numbers follow Moodle's own versioning scheme. Documentation is available at [docs.mutms.org](https://docs.mutms.org/).

## Contributing
Contributions are welcome — please report bugs and suggest improvements via GitHub Issues.

Because MuTMS is standard Moodle plugin code published under GPL-3.0, any Moodle administrator, developer, or Moodle Partner familiar with the platform can provide support, maintenance, and customisation without any dependency on the MuTMS project itself.

For support options, see [mutms.org/#support](https://www.mutms.org/#support).

## Plugins

- [Multi-tenancy](https://github.com/mutms/moodle-tool_mutenancy) — Partition a single Moodle instance into isolated tenants, each with their own users, courses, and settings.
- [Programs](https://github.com/mutms/moodle-tool_muprog) — Build structured learning paths, manage enrolments, track progress, and complete programs automatically.
- [Certifications](https://github.com/mutms/moodle-tool_mucertify) — Issue and manage certifications tied to program completion, with expiry and renewal cycle support.
- [Training credits](https://github.com/mutms/moodle-tool_mutrain) — Assign credit values to courses and programs, and require a total number of credits to complete a program.
- [Supervisors & teams](https://github.com/mutms/moodle-tool_murelation) — Record who supervises whom, so managers can follow their team's progress and compliance.
- [Custom home pages](https://github.com/mutms/moodle-tool_muhome) — Configure cohort- and tenant-specific dashboards and landing pages.
- [Interactive book](https://github.com/mutms/moodle-mod_mubook) — A structured, page-based content module for course materials.
- [Compromised password blocking](https://github.com/mutms/moodle-tool_mupwned) — Blocks passwords known from data breaches using HaveIBeenPwned, without sending the password anywhere.
- [Privileged sessions](https://github.com/mutms/moodle-tool_musudo) — Administrators get full rights only when they need them, reducing risk during routine work.
- [Log-in-as via Incognito](https://github.com/mutms/moodle-tool_muloginas) — Opens impersonated sessions in a new Incognito window, keeping the admin session active.
- [Universal catalogue](https://github.com/mutms/moodle-tool_mucatalog) — A single browsable catalogue of courses, programs, and certifications, with cohort and tenant visibility.
- [Cohort management](https://github.com/mutms/moodle-tool_mucohort) *(new in 5.3)* — Curated and rule-based cohorts with delegated management, exceptions, bulk changes and role synchronisation.
- [Advanced report builder](https://github.com/mutms/moodle-tool_mureport) *(new in 5.3)* — More capable reports for MuTMS plugins.
- [SAML authentication](https://github.com/mutms/moodle-auth_musaml) *(new in 5.3)* — Log in through SAML 2.0 identity providers, including tenant-specific ones.
- [Markdown slide deck](https://github.com/mutms/moodle-mod_mudeck) *(new in 5.3)* — Write and present slides directly inside a course, using plain text.

## Roadmap

- User signup plugin
- Seminar activity
- Approval workflows
- Core security hardening
- Supervisor and Teams upload and sync with external database
- Web services for Supervisor and Teams

## Demo

You can use [mdl-demo](https://github.com/mutms/mdl-demo) to quickly set up a local test site for any version of Moodle or MuTMS.

## Requirements

* Supported databases: PostgreSQL, MariaDB, and MySQL
* MS SQL Server is not compatible
* PHP for Windows is not supported — use a Linux VM (WSL or Hyper-V) if necessary

## Moodle Marketplace

Great news — MuTMS is now officially recognised by Moodle HQ as directly competing with Moodle Workplace, which under clause 2.1 of the [Moodle Marketplace Terms](https://moodle.atlassian.net/wiki/external/NzZlYWExYTIzZmU5NDJiYzgwODJjNmU1MjhiNDQ0YjQ) is exactly why it cannot be listed there.

We consider that the best review we have ever had: a GPL-3.0 community project delivering what a commercial product is sold for. Nothing changes for you — install straight from GitHub repositories, via Composer or use [CAMP](https://camp-registry.org).
