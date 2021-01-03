Ihsan exists as a learning platform, to give people the opportunity to experience real-world software development, especially if they need that valuable entry-level experience.

Ihsan helps by using technology that comes with lots of documentation and content on forums. But more importantly, professionally built [and maintained](https://medium.com/walmartlabs/optimizing-hapijs-for-benchmarks-737f371265e9) libraries and services. 

In creating cost-effective, scalable, extensible, backend servers we take re-invention of wheels as a serious offense. Ihsan leverages the community for best practices, from top to bottom.

# The community

## Node.js Environment
The Ihsan Hapi API is built on Node.js. In our research and experience of other API frameworks, we haven't found any "bad" ones that didn't fit the current and future needs of Ihsan.

But there were a few key aspects of the Ihsan Project, and our vision, that helped us land on Node.js.

1. The Ihsan Project is an open-source community. As such, the best way to attract and retain dedicated and passionate contributors is to source from the largest pool of skilled engineers. As of this writing, Javascript is the [most popular programming language](https://insights.stackoverflow.com/survey/2019#technology-_-programming-scripting-and-markup-languages), and Node.js is the [most popular backend framework](https://insights.stackoverflow.com/survey/2019#technology-_-other-frameworks-libraries-and-tools).
1. Node.js is a mature framework. Chasing popular isn't what we here at Ihsan are about, that's why we didn't choose Go or Rust. We want stable frameworks that have been tested in the field, and Node.js has a decade under its belt.
1. Personal Experience. Truth to be told, we already have Node.js experience and know many other Node.js developers.

## Hapi.js

[Hapi.js](https://hapi.dev/) is a suite of Node libraries developed by Walmart engineers that help backend engineers develop a web API service. Ihsan uses the Hapi framework to provide REST APIs to provide data for our mobile applications and [SPA Websites](https://merehead.com/blog/single-page-application-vs-multi-page-application/).

Out of the box, Hapi offers (straight out of their website):
- End-to-end Code Hygiene — hapi requires the most secure settings to manage, control, and distribute code, including 2FA for all contributors.
- Secure Defaults, Updated Regularly — every hapi component comes with the most secure defaults out-of-the-box. Along with protecting server load with payload limits and request timeouts, hapi blocks error messages that could leak information or echo back exploits.
- Integrated Authorization and Authentication Architecture — the most comprehensive authorization and authentication API available in a Node framework.
- Advanced Features — with encrypted and signed cookies, secret or key rotation, and HTTP security headers, there are no excuses for building insecure applications.
- Reliable, Predictable Ownership – when something goes wrong, you know who to contact. Security updates are handled under a strict, well-defined protocol.
- Rich ecosystem – hapi’s extensive set of official plugins means no more blindly trusting some middleware you found for critical functionality just because it has a high count on npm.
- In-house Security Expertise – created by Eran Hammer, the author of the OAuth specifications and other identity protocols.

The creator of Hapi wrote a [post summarizing all the reasons to chose Hapi.js](https://hueniverse.com/why-you-should-consider-hapi-6163689bd7c2) over other Node frameworks. We agree with all of them, primarily the security and control over dependent libraries.

### Recommended Reading
- [Hapi.js Tutorials](https://hapi.dev/tutorials/). Skip the `Express Migration` section.
- [List of official plugins](https://hapi.dev/plugins/). Good to know what's available before recreating them by accident.
- [Eran Hammer's blog, universe](https://hueniverse.com/). He's the author and maintainer of the Hapi.js libraries.

## The Hapi Pal Design

[Hapi Pal](https://hapipal.com/) is a collection of best practices for Hapi developers. Hpal provides a [CLI](https://hapipal.com/docs/hpal) to create projects, and quickly add boilerplate code for routes and services. 

Right [out of the box]((https://hapipal.com/docs/boilerplate#--the-pal-boilerplate)) (`npx hpal create [project name]`) you get:
- Conventions for building plugins by mapping the entire hapi plugin API onto files and folders, using [haute-couture](https://hapipal.com/docs/haute-couture#api-reference).
- lab test suite and eslint configuration.
- Powerful, 12factor-oriented deployment configuration using confidence and dotenv.
- Up-to-date versions of all dependencies.
- Follows established hapi best practices out of the box.
- The code is minimal and completely generic– no need to find-and-replace with your project name to get started.

We've also added the following from the Hpal community:
- [Objection ORM flavor](https://github.com/hapipal/boilerplate#objection-orm). [Github code](https://github.com/hapipal/boilerplate/commit/objection)

### Recommended Reading
- [Getting started](https://hapipal.com/getting-started). A good introduction to backend development, and all the considerations that must be taken for production facing application servers.
- [Best Practices](https://hapipal.com/best-practices). Good to keep in mind as Ihsan scales and have to eventually manage multiple different applications while sharing common code and resources.
- [Objection.js Guide](https://vincit.github.io/objection.js/guide/). Objection.js library will be the main method for developers to interface with the database. Knowing how to create optimized queries to a SQL database is **critical** when scaling a production facing platform that serves client requests globally.

## RealWorld Spec Community

The community has taken Hpal and [RealWorld spec](https://github.com/gothinkster/realworld) to create [a bootstrap](https://github.com/devinivy/hapipal-realworld-example-app). 

Most of the early architecture of Ihsan Hapi API was inspired (and copied!) out of that example, such as:
- [Schmervices](https://hapipal.com/docs/schmervice) such as `User`
- [Schwifty](https://hapipal.com/docs/schwifty) which provides a wrapper around [knex](http://knexjs.org/). Knex provides helpful production maintenance and scaling activities such as migrations and seeding of data.
- Error Extension on [Pre-Response Lifecycle](https://hapi.dev/api/?v=18.3.2#request-lifecycle). Extensions and Request LifeCycles exemplifies a powerful aspect of the Hapi.js framework.

## Why not Express.js?

Express.js is a great framework but is barebones and lacks anything but the basics out of the box. This is great if you really want to understand backend development, incrementally build all the parts, and really get to know what goes into running a secure production backend API server.

And while Ihsan is a learning platform, our primary goal is to teach people how to build products and businesses. We believe that once you gain experience through the Ihsan Software System, in your next project you can replace parts of Ihsan with your own experiments. We encourage starting from scratch with Express.js or check out any of the [other well established Express.js frameworks](https://expressjs.com/en/resources/frameworks.html). 

These frameworks are equivalent to the Hapi.js suite of libraries, offering industry-standard toolkits and security settings out of the box.

# Ihsan Hapi API

These are the frameworks and design patterns specific to Ihsan.

## Settings Schmervice

Experience has shown us that having some system-level settings from the server to client applications help with,
- Experimenting with new features, aka feature flagging. An example of a feature flag is a safety shutoff system for risky experiments, in case something goes wrong or it wasn't built right.
- Business constants you might want to change later. Things like in-app purchase products that are available for sale.
- Copy and Localization. To be a global organization, Ihsan needs to provide a mechanism to provide translated content to the client applications that can't be bundled with the build. 
- Error codes and their meaning. The client dev team can decide how to interpret these codes and their meaning.

One drawback of having an endpoint that can be called on the first launch of client applications means that it's unauthorized and vulnerable. Another drawback is that it will be a load on our servers. This will be one of the highest hitting endpoints in the system, so special care is advised.

The `Settings` Schmervice was created to deal with handling security and versioning. Firstly, it's important that we don't take any hits to the database for this. That helps reduce load issues tremendously if this doesn't have to then make another I/O operation too. Instead, all the data will be in memory through `./lib/constants.js`.

The Settings Schmervice will be able to determine the authorized state of the caller to the endpoint and serve the correct data. We will have to be careful to not expose any important information to unauthorized callers. Also, we can filter different types of data based on the user, such as which localized version of the copy to serve.

The client applications should be intelligent about when to call the endpoint, but there might not be a way to avoid redundant calls. In which case we have a version number associated with the response. Client applications should send the version of the last settings they've received, and the Settings Schmervice will respond with a 204 if there is no new data.

When to update the version will be up to by the application developer and the business need. When the team determines that a constants change needs to be communicated to all the applications on the next launch, they should increment the integer value.

## API Key Validation

APIs that don't require an authorization, like settings, should still require an API key in the header from a client. This acts as the first line of defense for your servers against bots and crawlers.

## Access Key Authorization

The [Security and Privacy](https://github.com/ihsan-project/ihsan-api-hapi/wiki/Security-and-Privacy) document describes our decision to use the platform's SSO services to authenticate a user.

Once a new user is authenticated on the client application with a platform provider (Google or Apple), an `Authorization` is created in our system for that `User`. An authorized user has a random `Access Key` generated and stored in the database. This is a long-living `Access Key` that will be used to authenticate the user between all clients, once the platform provider has authenticated that user on the client device.

The random `Access Key` satisfies the security principle of remaining patternless. If a hacker were to break the SSL encryption on HTTPS requests for an area where there are many people using Ihsan services, thus collecting multiple Access Keys, they might be able to reverse engineer a pattern that they can then use to hijack other user accounts.

Relying on the platform provider's SSO allows us to keep things simple. Notice that we did not have to deal with encryption/decryption of passwords or keys in this scheme. Cryptographic calculations are CPU intensive work that locks up the servers from continuing to resolve API requests. Avoiding them as much as possible is ideal. 

Unfortunately, we won't be avoiding them entirely in this scheme since it's good practice to decrypt the platform keys during the SSO process to verify that the tokens haven't been compromised. Oh well, we try our best.