This example demonstrates how to install [lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) using GPM.

[how-to-install-dashboard-resource.webm](https://github.com/user-attachments/assets/67c0fa9d-8758-4607-84b9-516d9975d5d6)

1. Locate GIT repository for the dashboard resource. In this case: `https://github.com/thomasloven/lovelace-card-mod`
2. Locate URL which can be used to download the JavaScript bundle for given version of the dashboard resource. Sometimes it is stored in GitHub Releases as an artifact, sometimes it is stored directly in the repository. In this case: `https://raw.githubusercontent.com/thomasloven/lovelace-card-mod/refs/tags/v3.5.0/card-mod.js`
3. Assemble URL so that `{{ version }}` placeholder is used instead of a concrete version. In this case: `https://raw.githubusercontent.com/thomasloven/lovelace-card-mod/refs/tags/{{version}}/card-mod.js`
4. Add the GPM integration:
    - Fill in GIT repository details:
        - URL: paste GIT repository URL from step 1: `https://github.com/thomasloven/lovelace-card-mod`
        - Repository type: "Resource"
    - Fill in resource details:
        - URL: paste assembled URL from step 3: `https://raw.githubusercontent.com/thomasloven/lovelace-card-mod/refs/tags/{{version}}/card-mod.js`
    - Submit.
