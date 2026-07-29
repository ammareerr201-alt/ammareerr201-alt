# Username Assessment

Current username: `ammareerr201-alt`

## Recommendation

The current username works technically, but it does not look polished for a professional AI/mobile engineering portfolio because it includes repeated letters, a number, and `-alt`.

Recommended username: `ammarhussein-ai`

Why:

- It is readable.
- It keeps the real name visible.
- It supports the AI engineering direction.
- It was not found as an existing GitHub user during the availability check.

Other candidates that were not found as existing GitHub users:

- `ammarhussein-dev`
- `ammarhussein95`
- `itsammarhussein`

Candidates already taken:

- `ammarhussein`
- `ammar-hussein`
- `ammar-ai`

## Rename Safety

Do not change the username automatically.

Local inspection found that production repository access and deployment integrations may depend on the current GitHub username. Keep those references private and review them manually before any rename.

Local search did not find the current username in app source, Firebase config, Codemagic config, OAuth callback text, or deployment scripts, except in draft portfolio Markdown. That lowers risk, but it does not prove all production integrations are safe.

Before renaming, manually check:

- GitHub repository redirects.
- Local clone URLs on every development machine.
- GitHub Actions secrets and workflow references.
- Codemagic repository connection.
- Firebase Auth authorized domains and OAuth callback URLs.
- App Store and Play Store support/developer links.
- Any public Halaqi links, QR materials, website links, or portfolio links that reference the old username.

## Manual Rename Steps

1. Open https://github.com/settings/admin.
2. Change username from `ammareerr201-alt` to the approved new username.
3. Immediately create or rename the profile repository to match the new username.
4. Update local remotes on every development machine.
5. Update README links in the profile repo and case-study repo.
6. Confirm GitHub redirects still work from old URLs.
7. Run builds or deployment checks that depend on GitHub-hosted source.
