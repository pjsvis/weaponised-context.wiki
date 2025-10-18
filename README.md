# **WeaponisedContext \- The Digital Garden Wiki**

This directory is the canonical source for our public-facing "Digital Garden,"
hosted as a GitHub Wiki.

## **Purpose**

This repository serves as a living collection of our research, frameworks, and
artifacts related to Persona Engineering and AI agent architecture. It is
governed by the principles outlined in the docs/plan-digital-garden.md proposal.

## **Automated Publishing Workflow**

This directory is automatically published to the public GitHub Wiki of the
pjsvis/weaponised-context repository. This process is handled by a GitHub Action
defined in .github/workflows/publish-wiki.yml.

### **Agent & User Directives**

- **Trigger:** The workflow runs automatically on any push to the main branch
  that includes changes inside the data/wiki/ directory.
- **Process:** The action performs the following steps:
  1. Checks out the latest version of this private source repository.
  2. Checks out the public wiki repository (pjsvis/weaponised-context.wiki) into
     a temporary directory.
  3. Performs a recursive copy of the entire data/wiki directory
     contents—including all files and subdirectories—to the temporary wiki
     directory.
  4. Commits and pushes any changes to the master branch of the public wiki
     repository.
- **Single Source of Truth:** This directory is the one and only source of truth
  for the wiki. **DO NOT** edit the wiki directly on the GitHub website, as any
  changes will be overwritten by the next push from this directory.

Updated: 18Oct26@16:40
