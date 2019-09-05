## Code Styling
Khatm follows the [Hapi Style Guide](https://hapi.dev/resources/styleguide/), which is enforced by the ESLint settings in `./.eslintrc.json`

## Node scripts
- Take advantage of all package.json [script capabilities](https://docs.npmjs.com/misc/scripts)
- Use `pre` and `post` capabilities of package.json scripts to chain dependencies
  - If designed so each script can run by itself, it makes it much easier to chain scripts together and keep things clean and easy to read.

## Infrastructure
- Staging environments should be as exact to production as much as possible