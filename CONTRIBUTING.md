# Rules for every Pet-Fed project

These apply to every repository in this organisation, including new ones.

## Naming cloud resources

Every name in AWS, and in any other cloud service, is readable, spelt correctly and follows
one pattern:

```
<project>-<environment>-<job>
```

| Part | Values | Example |
| --- | --- | --- |
| project | `petfed`, `flyingfur`, or the new project's short name, lower case | `flyingfur` |
| environment | `prod` (Live) or `staging` (Test) | `prod` |
| job | what it does, lower case, words joined with `-` | `api`, `admin`, `media`, `github-deploy-backend` |

So: `petfed-prod-api`, `flyingfur-prod-api`, `petfed-staging-api`.

- Log folders: `/ecs/<project>-<environment>/<job>`.
- Settings: `/<project>/<environment>/<NAME_IN_CAPITALS>`.
- Alarms and console name tags, which people read: `<Project> <what is wrong or what it is>`,
  for example `Flying Fur API down` or `Pet Fed - Admin`.
- Manual backups: `<project>-<environment>-<reason>-<YYYYMMDD>`.
- Give every resource a name when you create it. Do not keep the console's default
  (such as `launch-wizard-1`).
- A new project uses the same pattern from its first resource.
- Names that AWS creates itself are left as they are.

## How the work is done

- Test first, then Live.
- Define resources in the project's setup files, so a name is not lost on the next apply.
- Remove what a change leaves unused. Check nothing reads it before deleting.
- Keep the README and docs accurate in the same change.
- Code is clean, commented where the reason is not obvious, tested and accessible.
- Never commit passwords, keys or customer details.
