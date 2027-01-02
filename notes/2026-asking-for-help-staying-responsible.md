# Asking for help, staying responsible

Date: 2026-12

Context:
These are working notes about reviewing and reorganising the code of Casual English with the help of AI.
They are not a technical report and not a recommendation of a tool.
They reflect on technical limits, trust, and responsibility inside a small open-source project.

---

## Background

In June 2026, a few weeks before the Android app went online, the code of the website was reviewed.

The project worked.
But it had grown page by page, over time.

The same logic existed in several places.
The same verbs were written in several lists.
Each new change made the next one a little harder.

If the project was going to grow, its foundations had to be cleaner.

Some of the technical skills needed for this work were new to us.

That was the starting point.

---

## The method: one step at a time

An AI assistant connected to GitHub was used to review the code and propose changes.

The important decision was not to use AI.
It was how to use it.

A simple rule was followed:

- one small change at a time
- one explanation for each change
- read the modification
- test it
- accept it, or not

Between 13 and 21 June, 121 small changes were reviewed and merged this way.

It would have been faster to accept one large rewrite.
It would also have been impossible to understand it.

The goal was to keep control.

---

## What changed in the code

**Security**

- protections were added to every page
- code written directly inside the main pages was moved to separate files
- saved settings are checked before they are used
- automatic checks now run before each change is accepted

**One list of verbs**

- before, Learn had 90 verbs, Exam had 89, and Exercises had 40
- the missing verbs were added
- all three pages now read the same file, with the same 118 verbs

**Less duplication**

- the functions used by several pages were grouped together
- common settings were moved to one shared file

**Structure**

- separate folders were created for data, documentation, and tests
- files were renamed, and comments were added to explain their role

**Accessibility**

- the site can be used with a keyboard
- zoom was allowed again on mobile phones
- the footer became easier to read on small screens

**Tests**

- a real browser now opens the site automatically and checks that the main pages still work

**Documentation and legal pages**

- a guide explains how to contribute
- the architecture and the tests are described
- the privacy pages explain what is saved on the learner's device
- the legal notice was completed

None of these changes is spectacular.
Most of them are invisible to a learner.

Together, they changed the project.

---

## A new confidence

Something also changed in the team.

Before, the code was something fragile.
It worked, but it was difficult to say why, or for how long.

After this work, it became possible to say: our code is good.

This is not the result of an external audit.
It is a confidence built by reading, testing, and understanding each step.

There was satisfaction in that.

Not because everything had been done alone.
Because everything had been followed.

---

## An unexpected title

The last change of this period concerned the legal notice.

Among the proposed lines, there was this one:

*Publication director.*

Followed by my name.

It was a surprise.

I had asked for help with code.
I found myself facing a role.

The title was not a reward.
A legal notice has to say who is responsible for what is published.
My name was already on the page as editor.
But these two words made the responsibility visible.

---

## What responsibility means here

It is easy to think that a small, free, open-source project carries little responsibility.

But the situation had changed:

- people use the website
- an app was about to go online
- posts and ads about the project have been seen millions of times ([the numbers](https://github.com/ChristopheCode/casualenglish/issues/15))

Open source describes how the code is shared.
It does not remove the duty of care towards the people who use it.

Not putting users at risk.
Not collecting what is not needed.
Saying clearly who is behind the project.

This also asks for respect inside the team:
for the work, and for the result that is expected.

AI can suggest a line in a legal notice.
It cannot carry the responsibility written in it.

---

## Ego is not an option

In April, a note in this repository said that AI does not replace technical competence.

This still seems true.

But another idea was missing.

Part of the work is knowing where help is needed.

Some entrepreneurs say it simply: ego is not an option.

It means:

- admitting not knowing
- asking for help
- falling, and getting up again
- continuing to learn while doing

Asking for help did not make the work less ours.
Accepting changes without reading them would have.

---

## What I keep from this experience

- small steps are slower, and safer
- reading a change is a way of learning
- help is useful when control is kept
- the person who accepts a change is responsible for it

And a feeling of gratitude.

A small team was able to work in a more professional way than its technical level alone would have allowed.

---

## Open questions

- How much of the code must be understood to be responsible for it?
- Does AI help a team learn, or allow it to avoid learning?
- Who should review the work when the same tool writes it and checks it?
- When does a personal project become a public responsibility?

These questions remain open.

This note records a step, and a title that should not be forgotten.
