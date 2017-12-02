# General usage

## Describing the Feature

BDD isn't just about the Given When Then, we all need to understand why this is needed, what is the value to the organisation.

***“any stakeholder should understand the story”***

### Feature Title
Feature titles are the starting point and should represent a brief summary of the feature.

For example:
```
Feature: No sensitive data in user data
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

When writing the As A, refer to one of the personas defined on the [BDD personas](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/BDD-personas) Wiki page. This will help to keep things consistent in terms of assumptions and expectations. For example, you use Developer and I use SysAdmin, when really we're both considering the same sort of person described by the Engineer persona.

Additionally and although not often used, given the complexities of security (and the need to make this project accessible to all) we can also have multiple narratives per feature, explaining the value to different roles within security or stakeholders within entire organisations.
 
So, expanding on the example:

```
Feature: No sensitive data in user data.
In order to prevent an information disclosure attack
As a Privacy Officer
I want user data to not contain sensitive information, mitigating against OCST-1.1.1

In order to reduce the chances of infrastructure being overloaded by repeated attacks
As an Infrastructure Engineer
I want user data to not contain sensitive information
```

## Background

Background is used to add context to all of the scenarios for the feature. This is done by writing Given statements that are automatically prepended to each scenario when parsed by a tool, so these should be used sparingly and only when truly common to all scenarios. See the threat and control story sections below for specific  usage examples. 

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

### Use tables
For any part of the scenario always consider using tables instead of excessive AND...AND...AND, when there are only subtle differences.  This makes scenarios much easier to read and understand.

For example instead of:
```
Given a user datasource 
and user Fred is part of group admin
And user Wilma is part of group users
And user Betty is part of group reporters
When users access datasource
Then Fred can delete data
And Fred can create data
And Fred can update data
And Fred can read data
And Wilma can create data
And Wilma can read data
And Betty can create data
```
You should use:

```
Given a user datasource and users are part of these Security groups:
|User  |Group    |
|Fred  |admin    |
|Wilma |users    |
|Betty |reporters|
When users access datasource
Then permissions/functions are:
|User  |Function|
|Fred  |delete  |
|Fred  |create  |
|Fred  |modify  |
|Fred  |read    |
|Wilma |create  |
|Wilma |read    |
|Betty |read    |
```

## Tagging

Tagging can be used to add even more context in a way that is outside of the body of the story. You can add arbitrary @tags above the Feaure definition and above each scenario definitions. However, tags should also be used sparingly and you must only used the tags defined below to ensure consistency:

### Maturity of the feature or scenario

* @deprecated - The feature or scenario is no longer considered relevant but is being kept for reference purposes
* @disabled - The feature or scenario should not be processed by a implementation tool. This is used by default on all scenarios to all the user to choose which scenario is relevant to them with causing a parsing errors.

For all other available tags see the Tagging section for the threat and control stories below.

## Language and style

### Indentation

Two (2) spaces are used to indent blocks within the feature files.

### Writing style

* Assume the user is non-technical and either define or avoid acronyms. Technical jargon is ok if it is generally understood in context. For example, a security project manager probably knows what a Web Application Firewall is and why it is used, even if they may not be able to build or operate one
* Sentences should not end in a full stop (.)

# Threat stories

## Example

```
Feature: OCST-1.3.1 Unprotected access keys
  In order to escalate my privileges
  As an attacker
  I want the API access keys for a user to be exposed

  Background:
    Given the AWS IAM service
    And the IAM user component
    And the Access Key component

  Scenario: Exposure outside of the account
    Given that API access is global [x]
    And the user has published their keys somewhere public [x]
    When we scan for the exposed keys [x]
    And we find them [x]
    Then we can authenticate as the user [x]
    And the result is a successful Elevation of privilege attack
    And the result is a successful Information disclosure attack
```

## Filename

Threat stories are stored as **one threat per feature file**. The filename must match the following format:

```
ocst_<id_number>_<name>.feature
```

Where the id_number uses underscores (_) instead of periods (.) between numbers. The name must also be in snake_case.

Example:

```
ocst_1_2_3_a_brief_description.feature
```

For more information on the threat story ID, see TODO.

## Describing the threat feature

### Feature Title

The title must be prefixed with the threat ID. Example:

```
Feature: OCST-1.1.1 User Data contains sensitive data
```

## Background

For threats, Background is used to add context about the target service. The service and components can be identified using Given statements with the following structure:

```
Given the <service> service
Given the <component> component
```

Example:

```
Background:
  Given the AWS EC2 service
  And the User Data component
  And the Access key component
```

Example:

```
Background:
  Given the AWS EC2 service
  And the User Data component
  And the API key component
```

## Getting the scenarios right

### Descriptive steps

Threat stories are parsed for metadata. Not all steps need to be parsed and are simply there to describe the threat, so these can be ignored by adding **"[x]"** to the end of the step. Effectively there's a catch-all step that does nothing when it matches on **"[x]"** for Given When and Then.

Example:

```
Scenario: Exposure outside of the account
  Given that API access is global [x]
```

### Given

There are no threat-specific Given steps.

### When

There are no threat-specific When steps.

### Then

There is one special Then step which is used to capture STRIDE categorisation about the attack scenario. The format is

```
Then the result is a successful <stride> attack
```

Where the stride value must be one of the following:

* Spoofing
* Tampering
* Repudiation
* Information disclosure
* Denial of service
* Elevation of privilege

Example:

```
Then we can authenticate as the user [x]
And the result is a successful Elevation of privilege attack
And the result is a successful Information disclosure attack
```

## Language and style

Write in definitive terms, e.g. "can" instead of "may be able to" or "is able to".

# Control stories

## Example

```
Feature: Access to the metadata service is restricted
  In order to prevent an information disclosure attack
  As an engineer
  I want the AWS EC2 metadata service to only be available locally on the instance

  Background:
    Given the AWS EC2 service
    And the metadata component
    And the OCST-1.1.3 Metadata Server Side Request Forgery threat

  Scenario: Application is not vulnerable to Server Side Request Forgery
    When we test the application running on EC2
    Then it must not be vulnerable to SSRF
    And the http:/169.254.169.254 host must not be callable through the application
    And the result is a failed information disclosure attack 
```

## Filename

Control stories are stored as **one control per feature file**. The filename must match the following format:

```
ocsc_<id_number>_<name>.feature
```

Where the id_number uses underscores (_) instead of periods (.) between numbers. The name must also be in snake_case.

Example:

```
ocsc_1_2_3_restricted_access_to_metadata_service.feature
ocsc_4_1_a_general_control.feature
```

For more information on the control story ID, see TODO.

## Describing the feature

### Feature Title

The title must be prefixed with the control ID. Example:

```
Feature: OCSC-1.1.1 Access to the metadata service is restricted
```

## Background

```
Background:
  Given the threat OCST-1.2.3 User Data contains sensitive data
```

## Getting the scenarios right

Approach to implementing the control. Success and failure scenarios.