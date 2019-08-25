## Node.js Environment
Khatm API is built on Node.js. In our research and experience of other API frameworks, we haven't found any bad ones that didn't fit the current and future needs of Khatm.

But there were a few key aspects of the Khatm organization, and our vision, that helped us land on Node.js as the framework of our choice.

1. Khatm Org is an open-source community. As such, the best way to attract and retain dedicated and passionate contributors to our platform is where there are the most skilled engineers. As of this writing (2019), Javascript is the [most popular programming language](https://insights.stackoverflow.com/survey/2019#technology-_-programming-scripting-and-markup-languages), and Node.js is the [most popular backend framework](https://insights.stackoverflow.com/survey/2019#technology-_-other-frameworks-libraries-and-tools).
1. Node.js is a mature framework. Chasing popular isn't what we here at Khatm are about, that's why we didn't choose Go or Rust. We want stable frameworks that have been tested in the field, and Node.js has 10 years of experience under its belt.
1. Experience. Truth to be told, we already have Node.js experience and know many other Node.js developers.

## The Hapi Pal Design
[Hapi.js](https://hapi.dev/) is a suite of Node libraries developed by Walmart engineers that help backend engineers develop a web API service. Khatm uses Hapi to create a pure API backend to serve mobile applications and SPA websites.

[Hapi Pal](https://hapipal.com/) is a collection of best practices for Hapi developers. Hpal provides a CLI to help create hapi projects and to quickly add boilerplate code for routes and services.

But the most valuable thing that Hpal provides Khatm is their documentation of their [design paradigms](https://hapipal.com/best-practices). The community has taken this, and along with the [RealWorld spec](https://github.com/gothinkster/realworld) to create [helpful examples](https://github.com/devinivy/hapipal-realworld-example-app).

One of the reasons Khatm exists is to give people the opportunity to experience real-world software development, especially if they're young and need that valuable entry-level experience. Khatm helps by using technology that comes with lots of documentation, content on forums, and very importantly, professionally built [and maintained](https://medium.com/walmartlabs/optimizing-hapijs-for-benchmarks-737f371265e9) libraries and services. Hapi.js offers these things and Khatm will continue to leverage the community for best practices. We take re-invention of wheels as a serious offense.