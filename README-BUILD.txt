WINTER CLIENT - MINECRAFT 1.21.11 FABRIC

This ZIP is arranged with build.gradle at the repository root.
The GitHub Actions workflow is .github/workflows/build.yml.

Upload the CONTENTS of this ZIP to the root of a GitHub repository,
keeping the .github folder. Push to the main branch or run the workflow
manually from the Actions tab.

The workflow runs `gradle --no-daemon clean remapJar`, verifies that the
remapped JAR contains fabric.mod.json and the main client class, then
uploads exactly one artifact: winterclient-1.0.0.jar.

Note: source-level compilation has not been executed in this environment.
The workflow will report any remaining Java/API compile errors.
