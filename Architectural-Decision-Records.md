An Architectural Decision (AD) is a software design choice that addresses a functional or non-functional requirement that is architecturally significant. An Architecturally Significant Requirement (ASR) is a requirement that has a measurable effect on a software system’s architecture and quality. An Architectural Decision Record (ADR) captures a single AD, such as often done when writing personal notes or meeting minutes; the collection of ADRs created and maintained in a project constitute its decision log. All these are within the topic of Architectural Knowledge Management (AKM). -- <cite>[adr.github.io][1]<cite>

<details>
  <summary>Template</summary>
  
  # Title
  Date:

## Status

What is the status, such as proposed, accepted, rejected, deprecated, superseded, etc.?

## Context

What is the issue that we're seeing that is motivating this decision or change?

## Options

What are the different options that can be used to solve the problem?

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?

</details>

<details>
  <summary>Implementing new home page designs for stand alone accounts</summary>
  
  # Title
  Date: 08/02/2022

## Status

Proposed

## Context

We are about to undertake creating a completely new home page design along with tabs, for stand alone accounts (accounts which aren't a parent or sub). Once the work is completed stand alone accounts should see the new designs, while parent and sub accounts should see no change to what they are currently seeing.

During this process we need to be able to release live deployments which include this work. They should be able to be tested in staging and pre prod but then aren't available in the live service until the whole piece of work has been completed.

The purpose of this is to investigate various different ways of trying to accomplish this, and come up with a definitive way of approaching this piece of work. There are two main things that need to be decided:

1. how to show different designs for different accounts when the work is completed
2. how we allow for work to go through the ci/cd pipeline and be deployed as it is completed,

It is worth noting that there are significant visual changes between the 2 designs that will require the highest level component (app component) to render different unilateral styling for a given account type (i.e. new design requires backgrounds that span the full width of the page with the content sitting within a column with a width smaller than full width, whereas we don't currently require this; and the tabs being seen on every page in the new design)

## Options

**Showing different design when live**

_Option 1: Render different content for the same url_

1.  In the route render a different component depending on the account

    - would need to get whether the account is a stand alone or not in the routes.
    - routes is an object, so would have to look at how we get the value
    - could try and use a guard

2.  Have an outer dashboard component that will render the correct dashboard component
    - component would just check if the account was stand alone or not and then render the correct dashboard

_Option 2: Have a different url for the new work (e.g. /new/dashboard for stand alone accounts)_

- have a guard on the dashboard route that would redirect to /new/dashboard if the account was stand alone
- not a great solution for when the feature is live

**Doing the development work**

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?

</details>

<details>
  <summary>Template</summary>
  
  # Title
  Date:

## Status

What is the status, such as proposed, accepted, rejected, deprecated, superseded, etc.?

## Context

What is the issue that we're seeing that is motivating this decision or change?

## Options

What are the different options that can be used to solve the problem?

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?

</details>

[1]: https://adr.github.io/
