# General usage

## Describing the Feature

BDD isn't just about the Given When Then, we all need to understand why this is needed, what is the value to the organisation.

***“any stakeholder should understand the story”***

### Feature Title
Feature titles are the starting point and should represent a brief summary of the feature.

For example:
```
Feature: No sensitive data in user data.
```

Always remember this brief summary may be used as a reference point when reading through many features, so make it clear and understandable.

### Feature Narrative
Using the word narrative, instead of description, emphasises that this should tell a story and therefore be very similar to a User Story commonly written in Agile Backlogs.

All of the feature narratives must follow the *In Order to……As a……I want* pattern.  This is preferred style as the overall value is highlighted first.

Example:
```
In order to prevent an information disclosure attack
As a Privacy Officer
I want user data to not contain sensitive information, mitigating against OCST-1.1.1
```

When writing the In Order To, always try to think of the value the feature will deliver and not focus on the solution, save that for the I Want.

When writing the As A, refer to one of the personas defined on the [BDD personas]() Wiki page. This will help to keep things consistent in terms of assumptions and expectations. For example, you use Developer and I use SysAdmin, when really we're both considering the same sort of person described by the Engineer persona.

Additionally and although not often used, given the complexities of security (and the need to make this project accessible to all) we can also have multiple narratives per feature, explaining the value to different roles within security or stakeholders within entire organisations.
 
So, expanding on the example:

```
In order to prevent an information disclosure attack
As a Privacy Officer
I want user data to not contain sensitive information, mitigating against OCST-1.1.1

In order to reduce the chances of infrastructure being overloaded by repeated attacks
As an Infrastructure Engineer
I want user data to not contain sensitive information
```

### Background

TODO: General statement about the use of Background to add context to the scenarios. In implementation, the steps here are repeated for each scenario.

## Getting the Scenarios right

### Scenario Title

A Scenario should always begin with a title and as with the feature title is a key part of the living documentation BDD can become.  Also for complex scenarios the title acts as a quick reference and unique identifier, especially when describing similar edge cases.

Examples:
```
Scenario: Authorized change to user data is successful

Scenario: Unauthorized change to user data fails
```

Style: Always indent your Scenarios within a Feature.

Example:
```
Feature: User data is protected by restricted access permissions
  In order to prevent an information disclosure attack
  As a Privacy Officer
  I want user data to not contain sensitive information, mitigating against OCST-1.1.1

    Scenario: Verifying permissions on user data source
      Given a user data source
      When we look at the user data source permissions
      Then they will only allow authorized entities to make changes to user data

    Scenario: Authorized change to user data is successful
      Given a user data source
      When an authorized enitiy tries to change the content
      Then the user data should be updated

    Scenario: Unauthorized change to user data fails
      Given a user data source
      When an unauthorized entity tries to change the content
      Then the user data is not updated and a permission error occurs
```


### The Given

### The When

### The Then

## Tagging

TODO: How should tagging be used, if at all? Examples:

* Maturity of feature or scenarios (e.g. @recommended, @deprecated)
* References to external standards or taxonomies (e.g. @pci or @pci-3.3.3)
* Magic tags to help people implement BDD. E.g. prevent errors by tagging all scenarios with @disabled by default

## Language and style

* Indentation
* Assume the user is non-technical...don't use acronyms. Technical jargon is ok if it is generally understood in context. For example, a security project manager probably knows what a Web Application Firewall is and why it is used, even if they may not be able to build or operate one.

# Threat stories

## Describing the threat feature

### Feature Title

The title must be prefixed with the threat ID. Example:

```
Feature: OCST-1.1.1 User Data contains sensitive data
```

## Background

* Service
* Components

Example:

```
Background:
  Given the AWS EC2 service
  And the User Data component
  And the API key component
```

## Getting the scenarios right

### Descriptive steps

Threat stories are parsed for metadata. Not all steps need to be parsed, so these can be ignored by adding "[x]" to the end of the step. Effectively there's a catch-all step that does nothing when it matches on "[x]".

### Given
### When
### Then

* STRIDE attack

## Language and style

Write in definitive terms, e.g. "can" instead of "may be able to" or "is able to".

# Control stories

## Describing the feature

### Feature Title

Should this have a reference? e.g. OCSM-1.2.3 or OCSM-9.2

Threat references?

## Background

Perhaps threat references should go here

## Getting the scenarios right

Approach to implementing the control. Success and failure scenarios.