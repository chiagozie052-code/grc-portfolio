# 02.3 – What an AI system is made of

[← Back to Module 02](README.md)

## What I learned

An AI system is not one thing. It's a **chain of separate assets**, and each one can be lost, stolen, leaked or broken in its own way. If the inventory just says "the AI model", most of the real risks are hidden.

I think of it like a restaurant: the dish on the table is only the last step. Behind it are ingredients, a recipe, a kitchen, a log of what was served, and someone who tastes the food before it goes out.

| Piece | Restaurant version | What it is | Main risk |
|---|---|---|---|
| **Model weights** | The finished dish | The trained model file that actually gets loaded and used | Lost, or stolen and copied |
| **Training data** | The ingredients | The data the model learned from. Often the **most sensitive** part | Leaked, kept longer than allowed, or nobody owns deleting it |
| **Feature pipeline** | The recipe | The code that prepares the **input data** before the model sees it | Wrong version = answers that are quietly wrong, not errors |
| **Model registry** | The log book | The record of which version is live right now | If it's missing, nobody (including auditors) can say what's actually running |
| **Serving deployment** | The kitchen | The server or service that runs the model and answers requests | Goes down = outage |
| **Evaluation set** | The taste test | A set of known-right answers used to prove the model still works | Lost or out of date = no way to tell if the model is still good. Expensive to rebuild |
| **Prompts and settings** | The house rules for the waiter | The written instructions given to a third-party model (like Claude or ChatGPT) | Changed or badly written = the system behaves differently, with no code change at all |

**The trap:** only listing the serving part, because it's the one with an obvious "is it up?" number. That leaves the training data with no owner and the pipeline outside the backups.

**The takeaway:** a useful finding names **one specific piece**. "The AI is risky" isn't a finding. "The chatbot's instructions can be changed by anyone at the web agency, with no record of who changed what" is.

## My example

Harbor Lane uses two AI systems (see the [company profile](../00-company)). Breaking them into pieces shows something important: **the clinic doesn't hold most of the pieces itself.**

**X-ray reading assistant (bought from a vendor):**

| Piece | Who holds it | What Harbor Lane should know |
|---|---|---|
| Model weights | Vendor | Which version is running, and when it changes |
| Training data | Vendor | What animals and X-ray machines it learned from (links to [part 4 of Module 01](../01-risk-fundamentals/4-why-ai-is-a-risk-category.md)) |
| Feature pipeline | Vendor | That image settings from the clinic's new X-ray machine are supported |
| Model registry | Vendor | Notice of every version change, in writing |
| Serving deployment | Vendor's cloud | What happens to vet workflow if it's down |
| Evaluation set | Vendor **and** Harbor Lane | The clinic keeps its own small set of past X-rays with confirmed vet diagnoses, to spot-check the tool |
| Settings | Harbor Lane | Which species it's switched on for |

**"Ask Harbor" chatbot (built by the web agency on a third-party AI model):**

| Piece | Who holds it | Main risk |
|---|---|---|
| The model itself | AI provider | Provider changes the model, and answers change |
| Prompts and settings | Web agency | The real "brain" of the chatbot. Decides whether it gives medical advice |
| Chat logs | Web agency | Owners type in names, phone numbers and their pet's symptoms. Personal data with no retention rule |
| Serving | Web agency + provider | Outage on the booking site |

## How I applied it

1. I added the AI pieces to Harbor Lane's asset list as **separate lines**, each with an owner, instead of one line called "AI tools".
2. I wrote a new risk for the piece with the weakest ownership, the chatbot's prompts and logs, and added it to the [risk register](../risk-register) as **R-09**.
3. I listed questions to send to the X-ray vendor: *Which version are we on? How will you tell us when it changes? What was it trained and tested on? Can you support our new X-ray machine?*

## Common mistake

In my first summary I said the feature pipeline **prepares the model**. It actually prepares the **input data** before the model sees it, for example resizing and adjusting an X-ray image. That matters: if the model is restored with the wrong version of the pipeline, it still runs fast and looks fine, but gives wrong answers.

I also skipped the risk for the **evaluation set**. Without that set of known-right answers, there's no way to prove the model still works after an update, and rebuilding it means vets re-checking hundreds of X-rays.
