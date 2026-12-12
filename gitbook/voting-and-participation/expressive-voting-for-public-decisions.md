---
description: >-
  Optional, standard feedback that voters can give before a vote or with their
  ballot, kept apart from the ballot, and how it combines with approval voting
  to shortlist proposals.
---

# Expressive voting for public decisions

A ballot records what each voter chose but not why. Expressive voting gives voters an optional way to say more: why they supported or opposed an option, what would change their mind and whether the options on offer were good enough. It was first designed in the Web3 Treasuries [governance analysis](https://governance.web3treasuries.org), and it can accompany any voting method, from a yes-or-no referendum to approval voting, a Condorcet method or a two-round runoff. Its purpose is to improve the decision in hand, and the ones that follow, by making the reasons behind votes readily available.

<br>

## Optional and kept apart from the ballot

* **Optional.** No one has to give feedback, so voting takes no longer for those who do not want to. Those who want to say more can.
* **Separate from the ballot.** The ballot is cast and counted as usual. Feedback is recorded separately and is never attached to a particular ballot.
* **Open only to eligible voters.** The system checks that the person giving feedback is entitled to vote on the decision, and can limit each person to one set of feedback at each stage, without recording who gave which feedback. How people can prove they are eligible without revealing who they are is covered by [Identity](https://identity.politics2.org).
* **No proof of what was said.** Voters can be given no way to prove which feedback they gave. This is a design choice: it leaves a vote buyer or employer nothing to demand as evidence.

<br>

## Standard feedback labels

Feedback works best as a short, fixed set of labels that everyone uses, with voters choosing one or several for each option. For example:

| Label                   | What it tells the proposer                                       |
| ----------------------- | ---------------------------------------------------------------- |
| Too expensive           | The cost outweighs the benefit, or the money is needed elsewhere |
| Not enough information  | Voters could not judge the option from what was published        |
| Weak evidence           | The claimed effects are not well supported                       |
| Unfair to some groups   | The costs or benefits fall unevenly                              |
| Not a priority now      | The option may be worthwhile but should wait                     |
| Good value              | The benefit justifies the cost                                   |
| Clear and well prepared | The option was easy to understand and judge                      |

Shared labels have three advantages:

* **Quick to give.** Choosing a label takes seconds.
* **Easy to add up.** Totals show at a glance why an option gained or lost support.
* **Hard to single out.** Because many voters choose the same labels, one voter's feedback cannot be picked out from everyone else's.

The same core set should be used for every vote, so that voters learn it once and giving feedback becomes routine. A few labels can be added for a particular decision where needed.

Nothing about the set is permanent. As circumstances change, so do the reasons that matter. If the cost of producing things fell sharply, for example, cost could become a minor factor in many decisions, and labels about where infrastructure should go or how it should work would tell proposers more than "too expensive". The set can be reviewed from time to time, but the aim stays the same: a short, standard set of labels that fits the decision being made.

<br>

## Before the vote and at the vote

| Stage             | When                            | What voters can give                                                          | What it is for                                                                                                                      |
| ----------------- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Temperature check | Weeks or months before the vote | Labels, a provisional view of each option and, if they wish, written comments | Gives proposers, representatives or officials time to improve the information, costs or design before the decision is put to a vote |
| The vote          | With the ballot                 | Labels for each option                                                        | Explains the result and guides the next decision on the same subject                                                                |

The temperature check is optional but useful. Proposers should publish the totals as they come in and say what they changed in response, and why, so that people can see their feedback was read. Written comments suit this earlier stage, where there is time to read and summarise them. At the vote itself labels are usually enough, and they are easier to keep anonymous.

<br>

## Expressive approval voting

Approval voting asks voters to mark every option they find acceptable, and the option with the most approvals wins. Expressive approval voting combines it with feedback labels and two further optional additions. Unlike feedback, these sit on the ballot itself.

| Addition             | What the voter can do                                                   | Effect on the result                                                                 | Cost                                      |
| -------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------- |
| Confidence levels    | Mark an approval as "strongly approve", "approve" or "somewhat approve" | None, except to break ties                                                           | More effort, and more distinctive ballots |
| Decision disapproval | Reject the whole set of options                                         | If enough voters choose it, the decision is abandoned or reopened with new proposals | Needs a threshold agreed in advance       |

Feedback labels can also show which options a voter objects to, and why. Objections have no effect on the result for a reason: if they counted against options, organised groups could vote down every rival. Keeping them as feedback preserves the information without the incentive.

A decision disapproval works with ranked ballots too. With a single yes-or-no question it is not needed, because voting no already sends the proposal back.

<br>

## Where each part earns its place

* **Feedback labels** help wherever proposals will be revised or similar decisions recur, such as a yearly project list or a rule reviewed every few years, and in a temperature check before any significant vote.
* **Confidence levels** help when many options are close and ties are likely, or when proposers need to know how firm their support is. In large public votes, where ties are rare, they add little.
* **Decision disapproval** helps whenever the options were drafted by a few people and may all be poor. It is a protection against control of the agenda. See [agendas, proposals and amendments](../governance-systems/agendas-proposals-and-amendments.md).

<br>

## The privacy cost

* **Feedback adds little risk** when it is recorded apart from the ballot, uses standard labels and cannot be proved. Written comments are the hardest part to keep anonymous, so they should be published only in summary.
* **Additions on the ballot add more.** The more ways a voter can mark a ballot, the more likely it is that a ballot is unique, especially in a small electorate. A unique ballot can be recognised, which lets a vote buyer or employer demand a particular pattern as proof. Publishing only totals, and combining results from small groups before publishing them, reduces this risk. See [secret ballots, verifiable counts and coercion](secret-ballots-verifiable-counts-and-coercion.md).

<br>

## Where it fits

* **Feedback** can accompany any public vote, whichever method suits the shape of the choice. See [matching the voting method to the decision and its scale](matching-the-voting-method-to-the-decision-and-its-scale.md).
* **Expressive approval voting** suits shortlisting from a large pool of proposals before a final vote, and choosing one option from many where broad acceptability matters more than intense support.
* **Approval totals** should not be used to divide a budget between projects, because they let a majority take everything. Feedback labels can still accompany a budget vote. See [voting on budgets and project lists](voting-on-budgets-and-project-lists.md).

How the ballot was designed for Web3 networks is set out in [Governance](https://governance.web3treasuries.org).
