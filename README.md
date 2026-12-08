# Meal Maker · Prompt development

Meal Maker helps students choose a meal that fits their time, dietary requirements, flavours, and kitchen equipment. These files document how the system prompt evolved in Google AI Studio Playground and how the tested behaviour was carried into Build.

| File | Purpose |
| --- | --- |
| [Baseline](prompts/system-v0.txt) | Initial system instructions. |
| [Cycle 1](prompts/system-v1.txt) | Improve the reasons shown with recipe picks. |
| [Cycle 2](prompts/system-v2.txt) | Ask for cooking time instead of guessing. |
| [Cycle 3](prompts/system-v3.txt) | Respect hard time and equipment limits. |
| [Cycle 4 / final](prompts/system-v4.txt) | Handle unrelated requests and return to meals. |
| [Main Build prompt](prompts/build-prompt.txt) | Describe the interface, catalogue, workflow, and tested system instructions. |

[Published Meal Maker app](https://meal-maker.ai.studio/) · [Build application code](https://github.com/calshannon8-spec/meal-maker-build)

Cycle 5 retested the published app; the results are documented in the project workbook.
