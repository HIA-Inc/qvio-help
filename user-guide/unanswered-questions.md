# Unanswered questions

[← User Guide](./README.md)

When a viewer asks your Qvio a question, the Qvio looks through all the Q&As and tries to find one with a confidence level above a set threshold. If it cannot find one, the Qvio responds in one of three ways, depending on its settings:

- No answer
- Fallback
- LLM

<!-- TODO: describe what the viewer sees for each of the three responses. The original guide listed them without an explanation. -->

Whether the LLM can be used is set in [Properties](./properties.md#llm).

## Reviewing unanswered questions on the Home page

When the Qvio cannot answer a question, the question is added to the Unanswered Questions list on the Home page. From there you can review these questions and decide whether to add them to your Q&As.

<!-- screenshot: Unanswered Questions list (was image-20251117-024710.png) -->

If it is a valid question, add it to your Q&A set by clicking the plus button.

<!-- screenshot: plus button (was image-20251117-023804.png) -->

The question is added to your Q&As and you will need to provide an answer.

<!-- screenshot: new Q&A record awaiting an answer (was image-20251117-023855.png) -->

If you do not want to add the question, click the checkmark button to mark it as reviewed and remove it from the list.

## Unanswered questions in Analytics

The unanswered questions metric is the total of "no answer" plus "fallback" plus "LLM" responses. See [Analytics](./analytics.md).
