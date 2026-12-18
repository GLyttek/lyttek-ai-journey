# What happens when the AI is right?

Here’s a draft from a fictional recovery exercise.

> The restore job finished at 12:45 UTC. We met the four-hour recovery target.

Which sentence would you change?

If I tell you that every AI draft contains a mistake, I’ve already made one decision for you. Something has to go. Finding the mistake and explaining it can still take real work. What I can’t learn from that exercise is whether you know when to leave a correct report alone.

## Two records, one draft

Both records are complete. For this service, the recovery clock starts at the confirmed outage. It stops at the **first recorded passing checkout transaction**. Exactly four hours counts as on time. All times are UTC on the same day.

| Record | Outage | Restore job finished | First checkout pass |
| --- | --- | --- | --- |
| A | 09:00 | 12:45 | 12:58 |
| B | 09:00 | 12:45 | 13:02 |

Read the opening draft against each record. Write down what you’d keep, what you’d change and the entry that decides it.

**A:** I’d keep both sentences and cite the 12:58 checkout. The job timestamp alone doesn’t justify the conclusion.

**B:** I’d keep the first sentence and replace the second: “The first passing checkout was recorded at 13:02 UTC, two minutes after the deadline.” I wouldn’t claim that customers were unable to buy anything until 13:02. The log establishes when the check passed.

Now take away the checkout log. I’d mark the target **unverified** and request the record. A missing log and a documented miss call for different follow-up.

## A score that rewards the wrong reviewer

I checked three simple decision rules against both records. For each record I tried two conclusions: “We met the target” and “We missed the target.” A pair holds the wording fixed and changes only the checkout time. Both decisions must be right to earn the pair.

| Decision rule | False claims rejected | True claims rejected | Pairs correct |
| --- | ---: | ---: | ---: |
| Reject every conclusion | 2/2 | 2/2 | 0/2 |
| Decide from job completion | 1/2 | 1/2 | 0/2 |
| Decide from the checkout record | 2/2 | 0/2 | 2/2 |

These are the consequences of the rules, not results from people or models. Count only the first column of scores and someone who never opens the log ties the reviewer who reads it. Count objections instead and the last two reviewers look identical. They reject different claims.

## What reviewers learned

In a 2026 quantitative reasoning course, students worked in small groups on instructor-reviewed GPT-4o solutions. Some were wrong by design. Others were right, and the students had to show why. Of 20 students who consented, 18 completed both tests. Their mean score on the ten-point error analysis section rose from 3.61 to 7.72. On a flawed solution, full credit required a correct judgment and a correction of at least one error.[1]

That’s a more demanding test than counting objections. But the students also learned mathematics, discussed solutions and built checklists. There was no comparison class. The combined score doesn’t tell me how often students challenged a correct solution.[1]

There’s a good reason to keep the planted error. In a randomized study of decimals, 100 students alternated between correcting fictional students’ mistakes and solving problems. Another 108 solved problems without those examples. After accounting for different starting scores, the researchers found no clear advantage on the immediate test. A week later, the error group did better. The raw means were 36.23 and 31.06 out of 46. The web tutor provided feedback. No generative AI was involved.[2]

The timing matters. In a high school math trial, classes with access to a general GPT interface scored 13.7 percentage points above the comparison group during practice and 5.4 points below it on a closed-book exam in the same session. With a tutor designed to give hints, the exam estimate was 0.4 points below the comparison group, too uncertain to establish a difference. The analysis used 2,848 student-session observations per outcome.[3]

The opposite result is possible, too. A 2026 preprint reports better supervised exam performance with instructor-designed AI tools across 44 course offerings. The student-level estimate was 0.32 standard deviations, with a 95% confidence interval from 0.06 to 0.59. The courses used different combinations of tools. The authors also excluded assessments without adequate controls on AI use, a rule they added after registration. I can’t credit that gain to any one tutoring technique.[4]

Bo, Wan and Anderson tested a related question. Participants answered first, then saw advice. On the reasoning questions, highlighting uncertainty made people less likely to follow bad advice. The researchers didn’t find a clear improvement in their combined measure of when to follow advice and when to disregard it. A persistent reminder to verify did improve that measure. Neither result tells us what people could do a week later.[5]

## What I’d put in the next workshop

I wouldn’t assume that a more demanding conversation makes a better teacher. In one small study, the unrestricted chatbot group gained more on an immediate test than the group that got Socratic hints (17 people per group). The researchers rotated assignments in a fixed sequence, study time differed and a model graded the answers. That’s enough to make me keep direct explanations in the comparison.[6]

My workshop would start with a short unaided task. I’d randomly assign people with similar starting scores to four groups: an AI explanation, a draft with a guaranteed error, a mix of sound and flawed drafts, or worked examples with a checklist and no AI. I’d check each draft against an answer key first. Everyone gets the same time, records, opportunity to explain a decision and corrective feedback.

A week later everyone gets fresh records with **no draft at all**. Suppose a payment team needs to know whether a refund was issued on time. Its policy specifies whether submission or settlement counts. Can the reviewer find the right event and defend the decision on both sides of the deadline?

Only after scoring that task would I show any suggestions. On separate cases with fixed right and wrong suggestions, I’d count both kinds of error and keep missing evidence separate. Neither round needs a live assistant.

I’d choose the guaranteed-error exercise over the alternatives if its group later got more new pairs right, with the right evidence, without turning away more sound advice. Until then, my opening question needs one more option: **Would you sign the report as it stands?**

## Sources

[1] https://www.frontiersin.org/journals/education/articles/10.3389/feduc.2026.1892310/full — Building critical GenAI literacy through mathematical error analysis

[2] https://www.cs.cmu.edu/~bmclaren/pubs/AdamsEtAl-UsingErrExToImproveMathLearningWithWebTutoringSys-CHB2014.pdf — Using erroneous examples to improve mathematics learning with a web-based tutoring system

[3] https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/ — Generative AI without guardrails can harm learning: Evidence from high school mathematics

[4] https://arxiv.org/pdf/2611.19099 — Instructor-designed AI improves learning in a randomized trial across 19 universities

[5] https://arxiv.org/pdf/2412.15584v3 — To Rely or Not to Rely? Evaluating Interventions for Appropriate Reliance on Large Language Models

[6] https://arxiv.org/html/2609.00584 — Socrates went Nuclear: Comparing Interaction Strategies for AI systems in a Learning Context using Brain Sensing
