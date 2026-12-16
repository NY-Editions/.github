# Repository Guidelines

## Project Structure

`NY-Editions/.github` hosts the public GitHub profile for NY Editions™, a publishing imprint of Peach Phoenix, LLC. Edit `profile/README.md` to change what visitors see on the organization page. Use the root `README.md` for the repository’s purpose, public content policy, and copyright notice.

Keep work for other company projects in their own repositories. Never include unpublished manuscripts, private artwork, author contact details, or internal publishing plans in files, commit messages, or pull requests.

## Editorial Style

Write concise English for an international readership. Use one level-one heading for the imprint name, level-two headings for sections, and hyphens for lists. Match the existing collection format, with a bold name followed by a bullet and a short description.

Preserve the spelling and capitalization of NY Editions™, but Easy™, and The Living Encyclopedia™. Verify release dates and website availability before describing a title or service as available.

## Local Review and Testing

The profile uses Markdown and requires no build or local server. Run these commands from the repository root before committing.

- `git status --short` lists changed and untracked files.
- `git diff -- README.md profile/README.md` shows unstaged edits to both documents.
- `git diff --cached --check` checks staged changes for whitespace errors.

Preview the changed Markdown on GitHub. Check heading levels, list spacing, trademark symbols, and link destinations. Confirm that every new asset is cleared for public distribution.

## Commits and Pull Requests

The first commits used short subjects such as `Add profile/README.md`. Follow that pattern with an imperative verb and a specific target, such as `Update collection descriptions in profile/README.md`.

In the pull request, summarize the reader-visible change, link any related issue, and report which links and previews you checked. Include a screenshot when changing the profile layout.
