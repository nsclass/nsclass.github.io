---
layout: single
title: "Model Validation: Accuracy, Precision, Recall and F1 Explained"
date: 2027-01-02 09:00:00.000000000 -05:00
type: post
parent_id: "0"
published: true
password: ""
status: publish
categories:
  - ai
  - python
permalink: "2027/01/02/model-validation-accuracy-precision-recall-f1"
---

Validating a classifier means running it on labeled data it wasn't trained on and grading its guesses. Accuracy, precision, recall and F1 are the four most common grades. They all use the same guesses, but each one asks a different question about the mistakes.

## A robot and a toy box

Imagine a toy box with 100 toys, 10 of which are red balls. You ask a robot to pick out all the red balls. It grabs 8 toys: 6 are red balls and 2 are red blocks it mixed up. It leaves 4 red balls behind.

Every toy falls into one of four groups, and together they form the **confusion matrix**:

| | Robot grabbed it | Robot left it |
|---|---|---|
| **Red ball** | 6 true positives (TP) | 4 false negatives (FN) |
| **Not a red ball** | 2 false positives (FP) | 88 true negatives (TN) |

All four scores come from these counts:

| Score | The question it asks | Formula | The robot's score |
|---|---|---|---|
| **Accuracy** | Out of all the toys, how many were sorted correctly? | (TP + TN) / all | (6 + 88) / 100 = **94%** |
| **Precision** | Of the toys it grabbed, how many were really red balls? | TP / (TP + FP) | 6 / 8 = **75%** |
| **Recall** | Of all the red balls in the box, how many did it find? | TP / (TP + FN) | 6 / 10 = **60%** |
| **F1** | Is it good at both precision and recall? | 2 × P × R / (P + R) | 2 × 0.75 × 0.60 / 1.35 = **67%** |

To remember the middle two: precision is "when I say yes, am I right?" and recall is "did I find them all?"

## Three robots that game the scores

Each score looks reasonable until you meet a robot that exploits it:

| Robot | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Ours | 94% | 75% | 60% | 67% |
| Grabs nothing | 90% | 0%* | 0% | 0% |
| Grabs everything | 10% | 10% | 100% | 18% |
| Grabs one sure thing | 91% | 100% | 10% | 18% |

\* Strictly, this is 0 / 0, which is undefined. Reporting it as 0 is a common convention.

**Accuracy can fool you.** The robot that grabs nothing scores 90%, because 90 toys weren't red balls anyway. When the thing you're looking for is rare, don't trust accuracy alone.

**Precision and recall can each be gamed.** Grabbing everything guarantees perfect recall. Grabbing only one sure thing gives perfect precision. Neither robot is useful.

**F1 catches both.** It is the harmonic mean of precision and recall, which stays low if either one is low. For the robot that grabs everything, an ordinary average would give a respectable-looking 55%. F1 gives 18%.

## The code

The scores take only a few lines of plain Python:

```python
def scores(tp, fp, fn, tn):
    accuracy = (tp + tn) / (tp + fp + fn + tn)
    precision = tp / (tp + fp) if tp + fp else 0.0
    recall = tp / (tp + fn) if tp + fn else 0.0
    total = precision + recall
    f1 = 2 * precision * recall / total if total else 0.0
    return accuracy, precision, recall, f1

def count(red, other, threshold):
    tp = sum(s >= threshold for s in red)
    fp = sum(s >= threshold for s in other)
    return tp, fp, len(red) - tp, len(other) - fp

def show(name, counts):
    print(f"{name:<16}" + "".join(f"{s:>7.0%}" for s in scores(*counts)))

print(f"{'':<16}{'acc':>7}{'prec':>7}{'recall':>7}{'f1':>7}")
show("our robot", (6, 2, 4, 88))
show("grabs nothing", (0, 0, 10, 90))
show("grabs everything", (10, 90, 0, 0))
show("one sure thing", (1, 0, 9, 90))
```

Output:

```text
                    acc   prec recall     f1
our robot           94%    75%    60%    67%
grabs nothing       90%     0%     0%     0%
grabs everything    10%    10%   100%    18%
one sure thing      91%   100%    10%    18%
```

## Moving the threshold

Many classifiers don't answer yes or no. They return a score, and you choose the threshold above which it counts as a yes. That choice trades precision against recall.

Here are scores for the same 100 toys. I picked them by hand so that a threshold of 0.5 reproduces our robot:

```python
# How sure the robot is that each toy is a red ball
red = [.95, .90, .85, .70, .60, .55, .45, .35, .30, .10]
other = [.80, .52, .40, .38, .33, .25, .22] + [.05] * 83

for t in (0.9, 0.5, 0.3, 0.2):
    show(f"threshold {t}", count(red, other, t))
```

Output, with the same columns as before:

```text
threshold 0.9       92%   100%    20%    33%
threshold 0.5       94%    75%    60%    67%
threshold 0.3       94%    64%    90%    75%
threshold 0.2       92%    56%    90%    69%
```

A strict threshold of 0.9 is never wrong but misses 8 of the 10 red balls. Lowering it to 0.3 finds 9 of them, at the cost of 5 wrong grabs.

Accuracy is 94% at both 0.5 and 0.3, even though one finds 6 red balls and the other finds 9. Precision and recall show the difference.

The pattern holds in general. Raising the threshold usually improves precision and never improves recall. Lowering it does the reverse: recall goes up or stays the same, and precision usually drops. Going from 0.3 to 0.2 shows the worst case, where precision falls and recall gains nothing.

If you tune the threshold this way, tune it on the validation set and report the final scores on a separate test set. Otherwise the reported scores will tend to be too optimistic, because the threshold was chosen to fit that data.

## Precision or recall: which mistake hurts more?

To decide which way to move the threshold, ask which mistake is worse: a **false alarm** (false positive) or a **miss** (false negative).

### Precision first: the spam filter

Spam is what the filter is trying to catch.

- **False alarm:** a job offer goes to the spam folder, and you never see it. That's a big problem.
- **Miss:** one junk email lands in your inbox, and you delete it in a second.

So the filter should only say "spam" when it's very sure, even if some junk gets through.

Other examples are automatically banning accounts for cheating, and recommending videos to kids, where "safe" has to really mean safe.

### Recall first: the smoke detector

Fire is what the detector is trying to catch.

- **False alarm:** it beeps at burnt toast, and you wave a towel at it.
- **Miss:** it stays quiet during a real fire. That's a disaster.

So the detector should beep at anything suspicious, even if it's sometimes wrong.

Other examples are a first-pass disease screening, where a follow-up test can clear up false alarms, and airport bag scanning, where staff can recheck a flagged bag.

### Side by side

| | Precision first | Recall first |
|---|---|---|
| **Worse mistake** | False alarm | Miss |
| **Motto** | "Only speak up if you're sure" | "Better safe than sorry" |
| **Example** | Spam filter | Smoke detector |
| **What you put up with** | Missing a few | Some false alarms |
| **Threshold** | Higher | Lower |

## Which one to use

| Score | Use it when | Example |
|---|---|---|
| **Accuracy** | The groups are about the same size and all mistakes are equally bad | Telling cats from dogs in a balanced photo set |
| **Precision** | False alarms hurt most | Spam filter, automatic account bans |
| **Recall** | Misses hurt most | Smoke detector, disease screening, fraud detection |
| **F1** | The thing you want is rare and both kinds of mistakes matter | Finding the red balls |

F1 weighs precision and recall equally. If one matters more to you, look at the two numbers separately, or use the F-beta score, which lets you set the weighting. Whichever score you pick, report the confusion matrix with it, since all four can be computed from those counts.
