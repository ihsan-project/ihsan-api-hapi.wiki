## Code Styling
Khatm follows the [Hapi Style Guide](https://hapi.dev/resources/styleguide/), which is enforced by the ESLint settings in `./.eslintrc.json`

## Unit Testing
The closer to %100 percent coverage we achieve with unit tests, the more confidence we will have when we make,
- Any library updates,
- Any code changes.

In a Node.js environment, the first point is **critical**. Our number of dependencies will grow as the system matures, and these libraries will progress quickly through versions and changes. As the use of modern technology grows, more of these libraries will be suspect to security attacks.

[Github](https://help.github.com/en/articles/about-security-alerts-for-vulnerable-dependencies) and [Npm](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities) both provide built-in vulnerability analysis.

Within a few days of development, we encountered one of these vulnerability findings. We used `npm outdated` to list and update old libraries, ran `npm test`, and since we had 100% coverage so early into development, we were sure everything was still working. A few minutes of work, and all the vulnerabilities were resolved without any worry of hidden bugs somewhere.

If you do the following, we can maintain security while moving fast and not being in anxiety so much,
- Update tests for any new functionality.
- Create a test for any bugs. This not only helps to reproduce the bug for faster fixing, but also makes sure the bug doesn't arise again.
- Make each TDD examples (individual tests) that can run on its own, and as part of the entire suite. This will help make sure that the functionality is stable both as an independent unit and as part of the entire system, not causing any side effects.

## Node scripts
- Take advantage of all package.json [script capabilities](https://docs.npmjs.com/misc/scripts)
- Use `pre` and `post` capabilities of package.json scripts to chain dependencies
  - If designed so each script can run by itself, it makes it much easier to chain scripts together and keep things clean and easy to read.

## Infrastructure
- Staging environments should be as exact to production as much as possible