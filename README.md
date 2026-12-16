# Customer Feedback & Churn Risk Evaluation with n8n

**Boston University | MS in Business Analytics | December 2026 (team project)**

## Business problem

Food delivery platforms receive large volumes of customer feedback. A structured classification workflow can identify explicitly expressed churn intent, route actionable complaints, and help prioritize human review. The aim of this project was to evaluate the reliability and operating cost of LLM-based feedback classification, not to predict observed customer churn.

## Evaluation design

The team compared four model/prompt configurations (two models, each with a basic and an engineered prompt) on 25 manually labeled Uber Eats reviews, including eight with explicit churn intent. Each configuration ran three times, yielding 300 classification calls in n8n. We evaluated churn-intent F1, latency and token-based estimated cost.

The evaluation distinguished explicit intent to stop using the service from general dissatisfaction, sarcasm, or complaints. Ambiguous and multi-issue reviews were included to stress-test the classifier.

## Benchmark results

| Configuration | Churn-intent F1 | Estimated cost / 10,000 reviews |
|---|---:|---:|
| Gemini 3.1 Flash-Lite, basic prompt | 0.62 | $2.81 |
| **Gemini 3.1 Flash-Lite, engineered prompt** | **0.94** | **$6.87** |
| Gemini 3.1 Pro Preview, basic prompt | 0.76 | $139 |
| Gemini 3.1 Pro Preview, engineered prompt | 1.00 | $179 |

The engineered Flash-Lite configuration identified all eight positive cases with one false positive in the reported summary and represented the recommended cost-performance trade-off. The team recommended a controlled pilot with human oversight instead of autonomous deployment. Estimated costs are from the course benchmark, not current API price quotes.

## My contribution

I contributed to the evaluation design by curating the reference set, developing explicit churn-intent labeling criteria, and resolving three labeling disagreements. I helped interpret the model and prompt comparison and the operational implications of false positives, false negatives, latency, and cost.

## Workflow concept

```text
Customer review
    → LLM classification using a structured prompt
    → Structured churn-intent prediction
    → Compare with reference label
    → F1, latency, and token-cost analysis
    → Configuration recommendation and human-review policy
```

## Reproducible demonstration

The original course project was a team effort. This repository contains an independently written portfolio demonstration of its evaluation concept, not the team's original workflow or dataset.

- `benchmark_results.csv`: aggregate course benchmark results.
- `demo/n8n_churn_eval_demo.json`: a small n8n workflow with fictional examples, mock predictions and binary classification metrics. It needs no API key and makes no model calls.
- To inspect the demo in n8n, import the JSON, open the workflow, and execute the Manual Trigger. The scoring node calculates precision, recall and F1 from the synthetic examples.

The demo is not a reproduction of the 300-call experiment; its output is illustrative and independent of the reported benchmark results.

## Limitations

- The 25-review test set is small and deliberately includes difficult examples. Results should not be extrapolated to a population of customers.
- Explicit churn intent in text is not observed retention behavior.
- Human labels can be subjective; ambiguous outputs require review.
- Estimated cost and latency may change with models, prompts, API rates, and deployment conditions.

No original customer review text, student materials, team credentials, or API keys are included.
