---
name: Decision
about: A question that has to be answered before something can be built
title: ""
labels: question
assignees: ""
---

<!--
For questions, not work. The work the answer leads to is tracked as the note at
the end describes, or by the issues this one blocks.

Keep it short enough that someone can answer it without reading a specification
first. If that is not possible, the question is really several questions — split
it.

Nothing in this body is edited after the issue is created. The answer is posted
as a comment when it is made — the note at the end says what it carries.
-->

## The question

<!-- One sentence, ending in a question mark. -->

## Why it matters

<!--
What breaks, costs money, or gets built twice if this is answered wrong or late.

Concrete beats abstract. Put the number in if there is one: a count of affected
users, a request rate, a cost per month. A figure gets a decision made; "affects
accuracy" gets it deferred.
-->

## Options

| Option | Consequence |
| --- | --- |
|  |  |
|  |  |

## Recommendation

<!--
Say which one and why, even when the call is not yours to make. An unanswered
question with a recommendation attached gets answered; one without it sits.

If it is genuinely a coin toss, say that too — it tells the decider to pick
quickly rather than go and research.
-->

<!--
HOW THE ANSWER GETS RECORDED

As a comment on this issue, and then in a document. Not in the sections above:
everything there is the question as it was asked and the options as they stood,
and a body edited after the fact cannot be told apart from one that always said
that. What was known at the time is the reason to keep it.

The comment carries its own date and author, so it needs neither. It says what
was decided, and why the options that were rejected were rejected — the second
half is what stops the question being re-opened in six months by somebody who
can see only the outcome.

A recommendation that was overturned stays as it was written. The comment says
it was overturned and why, because an argument that visibly moved is worth more
to the next reader than a record that always agreed with itself.

Then this issue's own branch updates whatever document raised the question,
usually ARCHITECTURE.md. The document is the long-lived record; this issue is
how the answer got there. An answer that lives only in a closed issue is how a
document goes stale.

Where the answer is one piece of work, that branch carries the work too, its
acceptance criteria go in the answer comment, and its pull request closes this
issue. Where it splits into several, each piece gets a sub-issue, created after
the answer is posted, whose branch is cut from this issue's branch and merges
back into it; this issue's one pull request then closes it with the rest
(the Organization's workflow document, Decisions).
-->
