# GovStack Index

The GovStack Index holds the identifiers GovStack has issued and the decisions taken about its
publications. The content of each publication stays in its own repository. The GovStack Index only says
what exists, who owns it, and what was decided.

The rules for the GovStack Index are in the **GovStack Process**
([published](https://specs.govstack.global/meta-specification),
[repository](https://github.com/govStackWorkingGroup/meta-specification)), chapters *GovStack
Index*, *GovStack Namespaces* and *Publication Tracks*. How the compiler
writes to it is in the **GovStack Specification Framework**, chapter *Compiling Publications*.

## Contents

| Path | Holds | Changed by |
|---|---|---|
| `working_groups.yml` | Working Groups, `govstack:wg:` | Technical Committee |
| `teams.yml` | Teams and committees, `govstack:team:` | Technical Committee |
| `charters/` | Working Group charters, `<wg-id>-<year>.md` | Working Group Leads, merged by the Technical Committee |
| `persons.yml` | People credited in publications, `govstack:person:` | The compiler. Corrections by the Technical Committee |
| `records/proposals/` | Decisions on proposals for new publications | Technical Committee |
| `records/releases/` | Released versions of publications | The compiler, merged by the Editorial Committee |
| `records/obsoletions/` | Publications made obsolete | Technical Committee |

Every change is made by pull request. `.github/CODEOWNERS` names the team that approves each path.
A record is never edited or deleted after it is merged.

## Proposing a new publication

Open an issue with the **Publication Proposal** template. The Technical Committee reviews it and
records its decision in `records/proposals/`.
