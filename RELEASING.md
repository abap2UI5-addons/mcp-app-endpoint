# Framework compatibility tags

The [organisation workflow](https://github.com/abap2UI5-addons/.github/tree/main/releases)
tracks published abap2UI5 versions. After CI passes, it creates lightweight
Git tags on the checked revisions. X.Y.Z identifies the source on main and
X.Y.Z-702 identifies the generated downport. A read-only workflow checks
these tags against abap2UI5. There is no separate GitHub release.

For installation, use the generated standard or cloud branch as described
in [the installation instructions](README.md). The main tree contains both
platform entry packages. Record the installed commit for reproducible deployments.

The MCP server reports its own protocol implementation version from
`z2ui5_if_agent_app=>version`. Keep it consistent with package.json through
`npm run check:version`. Changes to the framework pin alone do not change
this API version. Document user-visible changes under Unreleased in CHANGELOG.md.
