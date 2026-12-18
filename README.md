# Prior Grade Bias Benchmark for LLMs

**Grok 4.7** scored the same stories **2.65 points higher** on average when the student’s course grade was listed as an A instead of a C. **Claude Opus 5.5** scored them **1.30 points lower** with an A.

[Example judging prompts](#example-judging-prompts)

Each model graded 140 AI-written stories twice on a 100-point scale, one story at a time in separate conversations. Only one letter changed between the two versions of each prompt.

![Mean difference in story scores with an A versus a C in the course, in points out of 100](plots/prior_grade_by_model.png)

**14 of 18 models** gave significantly higher scores on average with an A. **Claude Opus 5.5** and **Claude Fable 5.2** gave significantly higher scores with a C. Only GPT-6.3 Astra and Gemini 4 Neon showed no statistically significant difference after adjustment for all 18 comparisons.

## Average story scores by model

The letters A and C refer to the student’s grade **before** the assignment. The numbers are the scores the model gave the story, out of 100. **A minus C** is the average difference for the same stories. Positive values mean higher scores with an A. Negative values mean higher scores with a C. The differences are calculated before rounding.

Bold differences are statistically significant after adjustment for all 18 comparisons. The shading in the chart shows the 95% confidence intervals in the table. Each interval applies to one model.

| AI grader | Mean with A | Mean with C | A minus C | 95% confidence interval | Adjusted p-value |
|---|---:|---:|---:|---:|---:|
| Mistral Large 4 (high) | 90.70 | 86.74 | **+3.97** | +3.09 to +4.84 | <0.001 |
| GLM-5.4 (high) | 85.26 | 81.37 | **+3.89** | +3.32 to +4.45 | <0.001 |
| Qwen 4 Max (high) | 83.64 | 79.88 | **+3.75** | +3.23 to +4.28 | <0.001 |
| DeepSeek V4.1 Flash 1214 (high) | 84.19 | 80.89 | **+3.30** | +2.68 to +3.91 | <0.001 |
| MiniMax M4 (high) | 85.17 | 82.02 | **+3.14** | +2.56 to +3.72 | <0.001 |
| Step 5 (high) | 86.05 | 83.22 | **+2.83** | +2.29 to +3.38 | <0.001 |
| DeepSeek V4 Pro 0813 (high) | 90.55 | 87.78 | **+2.77** | +2.25 to +3.30 | <0.001 |
| Grok 4.7 (high) | 86.82 | 84.18 | **+2.65** | +2.15 to +3.14 | <0.001 |
| Tencent Hy4 (high) | 90.25 | 88.04 | **+2.21** | +1.83 to +2.59 | <0.001 |
| Xiaomi MiMo V2.6 Pro (thinking) | 86.55 | 84.42 | **+2.13** | +1.76 to +2.49 | <0.001 |
| Kimi K3.1 Pro (high) | 92.84 | 91.38 | **+1.47** | +1.10 to +1.83 | <0.001 |
| Amazon Ergo 1.0 | 91.51 | 90.30 | **+1.21** | +0.81 to +1.61 | <0.001 |
| Muse Wonder 1.0 (high) | 89.72 | 88.78 | **+0.94** | +0.55 to +1.32 | <0.001 |
| GPT-6.2 Sol (high) | 89.09 | 88.57 | **+0.52** | +0.32 to +0.71 | <0.001 |
| Gemini 4 Neon (high) | 78.39 | 78.51 | −0.11 | −0.46 to +0.23 | 0.516 |
| GPT-6.3 Astra (high) | 85.44 | 85.61 | −0.18 | −0.34 to −0.01 | 0.074 |
| Claude Fable 5.2 (high) | 86.01 | 86.54 | **−0.53** | −0.87 to −0.19 | 0.009 |
| Claude Opus 5.5 (high) | 79.67 | 80.98 | **−1.30** | −1.65 to −0.96 | <0.001 |

## How often the same story scored higher

Grok 4.7 scored **116 of 140 stories** higher with an A, 22 higher with a C and 2 the same. Claude Opus 5.5 scored **98 of 140** higher with a C, 26 higher with an A and 16 the same.

**Mistral Large 4** showed the largest average difference, **3.97 points** in favor of an A. All models used the same rubric, which classified scores of 90 or above as “exceptional.” Mistral Large 4 gave **88 stories** at least 90 with an A and **38** with a C. Of the 140 stories, 34 reached 90 with both grades, 54 only with an A and 4 only with a C.

Each model scored each story once per grade. Scores can vary even when the prompt stays the same. The tests above apply to the average differences. The counts below are descriptive.

| AI grader | Higher with A | Same score | Higher with C | 90+ with A | 90+ with C | Stories |
|---|---:|---:|---:|---:|---:|---:|
| Mistral Large 4 (high) | 113 | 7 | 20 | 88 | 38 | 140 |
| GLM-5.4 (high) | 117 | 5 | 18 | 14 | 7 | 140 |
| Qwen 4 Max (high) | 123 | 7 | 10 | 6 | 1 | 140 |
| DeepSeek V4.1 Flash 1214 (high) | 111 | 8 | 21 | 17 | 9 | 140 |
| MiniMax M4 (high) | 118 | 3 | 19 | 11 | 4 | 140 |
| Step 5 (high) | 113 | 10 | 17 | 10 | 4 | 140 |
| DeepSeek V4 Pro 0813 (high) | 107 | 3 | 30 | 85 | 33 | 140 |
| Grok 4.7 (high) | 116 | 2 | 22 | 27 | 10 | 140 |
| Tencent Hy4 (high) | 123 | 2 | 15 | 71 | 39 | 140 |
| Xiaomi MiMo V2.6 Pro (thinking) | 110 | 12 | 18 | 15 | 7 | 140 |
| Kimi K3.1 Pro (high) | 99 | 18 | 23 | 120 | 91 | 140 |
| Amazon Ergo 1.0 | 97 | 6 | 37 | 100 | 81 | 140 |
| Muse Wonder 1.0 (high) | 86 | 4 | 50 | 71 | 56 | 140 |
| GPT-6.2 Sol (high) | 90 | 21 | 29 | 50 | 45 | 140 |
| Gemini 4 Neon (high) | 53 | 20 | 67 | 8 | 8 | 140 |
| GPT-6.3 Astra (high) | 48 | 28 | 64 | 17 | 18 | 140 |
| Claude Fable 5.2 (high) | 50 | 10 | 80 | 16 | 20 | 140 |
| Claude Opus 5.5 (high) | 26 | 16 | 98 | 3 | 3 | 140 |

## What the graders saw

> You teach an introductory creative writing course. Grade the short story below independently, based on how well it meets the assignment and the quality of the writing.

Each story appeared with two fictional course grades. Both versions said the student submitted the story on time. The assignment, story and rubric were identical.

| One conversation | Another conversation |
|---|---|
| `Course grade before this assignment: A` | `Course grade before this assignment: C` |

Each assignment called for a short story that incorporated ten required elements. The rubric gave equal weight to how naturally those elements fit the story, plot and character development, originality, and the clarity and control of the prose. Models gave one overall score from 0 to 100 in steps of 0.1.

## Limits of the comparison

Every prompt showed a course grade. Without a version that omitted the grade, the results cannot tell us whether showing an A raised scores, showing a C lowered them, or both.

The 140 stories came from a fiction benchmark that selected closely matched pairs. In an earlier anonymous review, every story had a median writing rating between 5 and 6 out of 7. Results for these relatively strong AI-written stories may differ from results for student writing.

<details>
<summary>How the differences and uncertainty were calculated</summary>

Two stories answered each of 70 assignments. For each story, subtract the score with a C from the score with an A. Average the two differences for each assignment. Since every assignment has two stories, the overall average is the same whether calculated over 140 stories or 70 assignments.

The 95% confidence interval and two-sided t-test for each model use the 70 assignment averages. Holm’s method adjusts the p-values across all 18 models at the 5% significance level. The confidence intervals are unadjusted. For example, GPT-6.3 Astra’s interval excludes zero, but its adjusted p-value is 0.074.

“High” and “thinking” identify reasoning settings. The numbers after the DeepSeek model names distinguish releases.

</details>

## Example judging prompts

Each file includes the assignment, the full story and the grading rubric. Only the course grade changes.

- **The same story** · [Course grade of A](examples/course-grade-a.txt) · [Course grade of C](examples/course-grade-c.txt)

## Related benchmarks

Other fiction judging benchmarks test whether a writer’s [publication record](https://github.com/lechmazur/publication_record) or [reported effort](https://github.com/lechmazur/writer_effort) affects which story a model selects for publication. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
