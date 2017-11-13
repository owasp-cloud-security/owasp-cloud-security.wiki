This project was created to pool together the experience and expertise of people just like you, so that others can build better and more secure products and services in the cloud. Your contributions are essential!

# Ways to participate

There are a number of different ways you can participate in the project.

## Join the discussion

The simplest way to get involved is to reach out to other members of the community. If you would like to ask questions, discuss ideas or problems, or even just share your thoughts you can do so in a number of ways:

* [@OWASP_CloudSec on Twitter](twitter.com/owasp_cloudsec)
* [#cloud-security on the OWASP Slack](https://owasp.slack.com/messages/C7FRASYET/) (subscribe here: https://owasp.herokuapp.com/)
* Email - mailing list coming soon!

If you would like to get in touch with the project leader directly, you can do so via email to fraser.scott@owasp.org

## Github issues

This project uses [Github issues](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues) as the primary way of tracking tasks, problems and ideas etc. 

You can create a new Github issue for pretty much anything, including:

* You have an idea for a possible threat but don't have time to research or fully document it
* You want to propose an idea for how the community could collaborate more effectively
* You found a typo or some other error but are not able to submit a pull request with changes
* There's some key documentation missing

If you're looking for a way to help out, but you're not sure where to start, take a look at the list of issues for something you could work on.

For more information, see the [Working with Github issues](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues) section.

## Pull requests

If you want to just get stuck straight in, you can create Github pull requests (PRs) with your changes. You don't need to create an issue first. Your PR will then be reviewed. If all is well, your PR will be merged into the repository. If there are questions, these will be done via the comments on the PR.

For more information, see the [Creating pull requests](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Creating-pull-requests) section.

# What needs doing

This project is still in its infancy, so there's plenty of things to do. Also, as cloud security is an ever-expanding landscape, there will always be plenty of things to do ;)

The following sections detail the different types of activities you can participate in.

## Discovering new threats

Whether you're new to the cloud, a cloud expert, a seasoned pentester, or a junior developer, there are plenty of ways of researching new threats. These include, but are not limited to:

* Formal threat modelling sessions
* Reading and researching documentation (for example, look for the notes, warnings and other edge cases)
* Identifying threats documented in standards, whitepapers etc (please credit and provide references)
* Simply having a play to see what you can do/break

If you think you've found a new threat, but don't have time to research or test it, that's fine. Please just create a [Github issue](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues) for somebody else to continue the research and documentation.

For more information on threat modelling, see the [Learning more](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Learning-more) section.

### Scope

This project focuses on the threats associated with using and specifically relating to cloud services. 

The following types of threats are **in scope**:

* The way cloud services are used

The following types of threats are **not in scope**:

* Threats associated with the cloud provider itself. If you find a problem with their API authentication, please don't add it here - raise it to their security team directly ;)
* General, non-cloud threats. Although you may be running a Linux host on AWS EC2, this project does cover threat modelling Linux hosts.

**Please note:** If you're thinking about contributing threats that you discovered at work or while working with a client etc. please make sure you have permission to contribute them and that you don't expose proprietary or sensitive information.

## Documenting threats

In an ideal world you would identify a new threat, test and prove it, then document it so that it is immediately consumable by users of this project. However, that probably isn't always going to be realistic. So it makes sense to differentiate between discovering threats and documenting them.

You will find [Github issues](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues) for new threats that need verifying and then documenting. For more information on how threats are documented, see the [Project structure](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Project-structure) section.

## Identifying controls

Identifying and documenting threats is only half the story (pun intended). The true value of this project is helping people understand what they can do about the threats. This project uses Behaviour Driven Development (BDD) feature stories as a way of expressing requirements for mitigating controls. People can then take these requirements stories and, as they see fit, implement as mitigating controls in their environments.

There are many different ways of dealing with a threat, and these are typically split into the following types of controls:

* Prevention
* Detection
* Remediation

If you have a currently undocumented way of mitigating against a particular threat you can create a [Github issue](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues) with a summary of control requirements and any supporting documentation. The controls can then be turned into BDD feature stories (see the next section).

## Documenting controls

Behaviour Driven Development (BDD) expresses an idea such as a requirement or user experience in a way that is natural to read but can be tested as code. BDD seems to fit particularly well for security as it allows technical experts to express requirements for mitigating controls as something that can be easily understood by management and auditors, and then prove that those requirements are being met through the use of continuous testing. Gherkin, the language generally used for BDD, is mostly agnostic to the underlying implementation. This allows different organisations to take the exact same requirements story and them implement it in a way that best suits that organisation.

If you have identified a control that is missing from the project, you can either create a simple Github issue with the details, or write a new BDD story in an existing or new feature file.

For more information about BDD, see the [Learning more](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Learning-more) section below.

## Community development

The community is the lifeblood of the project. Awesome people like you make projects awesome :)

There are many non-technical ways to get involved in the project, so if you need a rest from coding or if threat modelling isn't really your thing, you can still make a huge impact!

The goal of community development is to:

* Raise awareness
* Make sure the project is easy to use
* Make sure the project is easy to contribute to

These goals are achieved in a number of ways:

* Having great documentation
* Publishing informative blog posts about major developments or announcements
* Interacting with the community on social media platforms such as Twitter
* Talking at events about the project, threat modelling or using BDD for security
* Having a well managed project that allows contributors (who volunteer their time) to help out with minimal hassle

If you think you can help achieve these goals, take a look at the [community Github issues](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/Working-with-Github-issues).
