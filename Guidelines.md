## Code Styling
Ihsan Hapi API follows the [Hapi Style Guide](https://hapi.dev/resources/styleguide/), which is enforced by the ESLint settings in `./.eslintrc.json`

## Unit Testing
The closer to 100% coverage we achieve with unit tests, the more confidence we will have when we make
- any library updates, or
- any code changes.

In a Node.js environment, the first point is **critical**. Our dependencies will grow as the system matures, and these libraries will progress quickly through versions. As modern technology spreads, more of the libraries we depend on are suspect to security attacks.

[Github](https://help.github.com/en/articles/about-security-alerts-for-vulnerable-dependencies) and [Npm](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities) both provide built-in vulnerability analysis and alerts. During the early phase of our development, we encountered one of these vulnerability findings. 

We used `npm outdated` to list and update old libraries. We ran `npm test`, and since we had 100% coverage so early into development, we were sure everything was still working. A few minutes of work, and all the vulnerabilities were resolved.

If we follow these guidelines, we can maintain security and quality while moving fast and avoiding anxiety:
- Update tests for any new functionality.
- Create a test for any bugs. This not only helps to reproduce the bug for faster fixing but also makes sure the bug doesn't arise again, a regression.
- Make it such that each TDD examples (individual tests) can run on its own, as well as part of the entire suite. This will help make sure that the functionality is stable both as an independent unit and also doesn't cause side effects to the rest of the system.

## Node scripts
- Take advantage of all package.json [script capabilities](https://docs.npmjs.com/misc/scripts)
- Use `pre` and `post` capabilities of package.json scripts to chain dependencies
  - If designed so each script can run by itself, it makes it much easier to chain scripts together and keep things clean and easy to read.

## Infrastructure
- Staging environments should be as exact to production as much as possible