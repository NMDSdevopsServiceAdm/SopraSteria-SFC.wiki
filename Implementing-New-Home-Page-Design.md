# Implementing new home page designs for stand alone accounts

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

_Option 1: Put development work behind a new url_

- Much like the option for showing different designs when live, put the development work behind a different url to the current live service
- Drawbacks would include a lot of clean up work at the end to put the new designs behind existing urls which would be open to error
- It also doesn't fully represent how it would work when live

_Option2: Use feature flags_

- Have a feature flag that doesn't allow the development work to be shown when the feature flag is on
- This is the much better solution, but currently the feature flag for pre prod also affects live
- Need to look into changing this so that staging and pre prod have the same feature flag, but production has a different feature flag

## Decision

**Showing different design when live**

- Render an outer component that will decide whether to render the new or old design
- Getting information into routing/guard was proving difficult
- Having an outer component is a clean and easy solution to implement

**Doing the development work**

- Put new dashboard render behind a feature flag inside the new dashboard wrapper component
- Allows feature to work the way it will when live

## Consequences

- Once feature is complete feature flag will need to be removed
- Ultimately parent and sub accounts will use this new design, but a few things need to be thought about before that work is done. The potential requirements for adding this functionality have not been considered, as there is too much unknown. Therefore, while this might be the best way for doing the current piece of work ahead of us, we may find issues when implementing for parents and subs.

[1]: https://adr.github.io/
