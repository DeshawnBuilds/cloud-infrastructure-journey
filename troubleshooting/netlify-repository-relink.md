# Netlify Repository Relink

## Date

July 27, 2026

## Problem

The Mirror App repository was still connected in Netlify to my previous GitHub username:

`awakenedcreatorsuniversity-create`

After changing my GitHub username to:

`DeshawnBuilds`

I needed to confirm that the deployment platform was still connected to the correct repository.

## Environment

- GitHub
- Netlify
- Repository: `DeshawnBuilds/the-mirror-app`
- Application type: HTML site with Netlify Functions

## Symptom

Netlify still displayed the old repository path:

`github.com/awakenedcreatorsuniversity-create/the-mirror-app`

The GitHub repository had already moved to the new account path.

## Initial Hypothesis

The GitHub username change updated the repository location, but Netlify had not yet refreshed or relinked the repository connection.

## Investigation

I opened:

`Project configuration → Build & deploy → Continuous deployment`

I reviewed the current repository connection and confirmed that it still showed the old GitHub username.

## Action Taken

I selected:

`Manage repository → Link to a different repository`

I then chose the repository under the renamed GitHub account:

`DeshawnBuilds/the-mirror-app`

## Validation

I confirmed that:

- Netlify could see the renamed GitHub account
- The correct repository was available for selection
- The project was linked to `DeshawnBuilds/the-mirror-app`
- The Mirror App remained connected to its deployment configuration

## Root Cause

The GitHub account username changed, but the deployment platform still referenced the previous repository path.

## Resolution

The Netlify project was manually relinked to the repository under the new GitHub username.

## Lessons Learned

- GitHub username changes can affect external deployment connections
- Repository ownership and deployment configuration should be verified after account changes
- Deployment platforms may require manual relinking
- Existing projects should be reviewed before deleting or recreating them
- Screenshots and step-by-step notes make troubleshooting easier to document

## Prevention

After future account or repository changes, verify:

- GitHub repository URL
- Local Git remote URL
- Netlify or Vercel repository connection
- Environment variables
- Deployment status
- Public project links
