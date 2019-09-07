We've given this a lot of thought because protecting the privacy of our users is necessary for Khatm to achieve our goals. We ended up landing on a simple scheme for authenticating our users into our system, but with a lot of best practices, and a set of guidelines, to continue to scale into a global organization.

## Guidelines

We'll begin with the guidelines to set help set the context needed to understand fully why we made the technical decisions that we have so far.

The following rules make things more challenging for us, but also protects us and our users from identity theft and other forms of information about.
- Rely on the platform providers.
- Do not store personally identifiable information such as DOB, gender, or location.
- Do not touch financial information or transactions through our services.

## Relying on Platform Providers and SSO

Google and Apple, who are not only the application services we use but also the operating systems that our mobile client users are on, are able and willing to provide the best security they can. By relying only on the platform providers for authentication, our authorization system for our Khatm platform services can remain simple. 

At the worst-case scenario, if there is a data breach into our databases, user password information cannot be decoded because we don't collect and store any, and the highest level of information that hackers can get from us will be email address (in the case of Apple, they won't even get that if you choose that option on your device) which will be worthless for them.

This achieves two security principles, **patternless** and **worthless**. Any service can get your email address and your email providers send most emails you receive into junk for you before you even see it in your inbox. We hope to be absolutely worthless and uninteresting for anyone but someone targetting us for personal reasons. There will be other security measures in place for that.

## Personally Identifiable Information

Retaining personally identifiable information is becoming a larger security risk due to machine learning. Remember the security principle of patternless? If we stored passwords in our servers, even with some form of encryption, it would be a short amount of time (and getting shorter) before hackers reverse engineer our encryptions and then get to your password.

But then once they have one of your passwords, they can now feed it into a machine learning system to phish attack other services you use with smarter attempts, knowing your DOB and location information (which we have a rule about not retaining).

### Financial Information

Losing your digital information to companies like Cambridge Analytica is bad, it's a pain to secure all your services again, and the long term consequences are emotionally challenging. But what would physically damage you and your family immediately can be loss of financial security. 

Keeping up with PCI compliance is no joke, so we just won't touch it. Here our platform providers save the day yet again (and takes a big deserved cut for their services) by providing payment systems through our mobile applications.