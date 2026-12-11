<h4>
 <table>
  <tr>
    <td><b>3 minutes read</b></td>
    <td style={{ paddingLeft: '40px' }}><b>Level: Advanced</b></td>
    <td style={{ paddingLeft: '40px' }}><b>Last Updated: December 2026</b></td>
  </tr>
</table>
</h4>

# AI Assistants

# Overview
The AI Assistants page (`AI toolkit` → `AI Assistant`) is where staff build, test, evaluate, and publish assistants that get used in Glific flows through their assistant ID (asst_…). Everything for an assistant lives in one place — from editing the prompt to evaluating it against Golden Q&As and taking a version live. 


# Creating and editing an assistant
1. To create an assistant, go to `AI toolkit` → `AI Assistant`
2. Click `Create New Assistant` (top right).
3. This opens a blank “Untitled assistant”. Rename it with the pencil icon, then configure it using the tabs below.
<img width="" height="" alt="Screenshot 2026-09-03 at 7 55 03 AM" src="https://github.com/user-attachments/assets/40af2160-a06e-4532-8c0d-0b9c6970f042" />


# The assistant editor

The assistant editor shows a header (assistant name with a pencil to rename, the copyable assistant ID, and the Go Live button), a version selector showing the current version and its LIVE status, and five tabs: Model & Prompt, Knowledge Base, Guardrails, Golden Q&A Evaluation, and Try It Out.

<img width="" height="" alt="Screenshot 2026-09-03 at 8 07 54 AM" src="https://github.com/user-attachments/assets/17615e3b-7ada-44aa-beae-f4687677f9c1" />



## Model & Prompt tab
This is the core configuration. Enter the assistant’s behaviour in the Instructions (Prompt) box (describe who it is, what it helps with, what it must never do, and what language to reply in). Optionally use Generate with AI (BETA) to draft a prompt. 

To learn more about how to build a good prompt go [here](https://glific.github.io/docs/docs/FAQ/AI%20Chatbot%20Implementation%20Guidelines/#2-prompt)

Below that, pick the Model from the dropdown (e.g. gpt-5.6-luna) and set the associated settings for the model.

Examples of settings associated with the model:
1. Reasoning effort: the effort spent by AI models to think and reason before answering the user query. Higher reasoning effort takes up more in time in generating the response. 
2. Temperature: Temperature in AI models is a setting that acts as a dial for creativity and randomness. Higher temperature leads to more creative responses, recommended to keep temperature close to 0 for most social impact use cases. Only some models have this setting. If it isn't shown, the selected model doesn't use it.


<img width="1223" height="714" alt="Screenshot 2026-09-03 at 8 36 42 AM" src="https://github.com/user-attachments/assets/e51f86ce-4f52-48d4-ac04-197a11a55433" />

Available model settings vary by model. To learn more about the models, settings and which is suitable for a use case, go [here](https://developers.openai.com/api/docs/models/compare)

## Knowledge Base tab
1. Click `+ Add files` to attach documents the assistant can search when answering (supports PDF, DOC, DOCX, TXT, MD,and HTML, up to 20MB per file). A Knowledge Base ID is also shown here. Changes apply when the version is saved.
2. Files can be removed individually or downloaded.

<img width="" height="" alt="Screenshot 2026-09-03 at 8 01 44 AM" src="https://github.com/user-attachments/assets/918f9631-11b9-4834-b8a2-653c9fd821ed" />


To learn more about how to structure the knowledge base go [here](https://glific.github.io/docs/docs/FAQ/AI%20Chatbot%20Implementation%20Guidelines#1-knowledge-base)
## Try It Out tab
A sandbox chat to test the currently selected version before going live with it to quickly test how the assistant answers are changing. It labels which version is being tested and notes it’s sandbox-only, so real users are unaffected.
<img width="" height="" alt="Screenshot 2026-09-02 at 3 09 25 PM" src="https://github.com/user-attachments/assets/47a4e41b-0c15-42b9-9d45-5db971e5c4a7" />


# Key concept: versions, Save, and Go Live
Two actions drive the whole lifecycle. 

1. **Saving** any change creates a new minor version (for example 1.0 → 1.1 → 1.2). These saved versions are drafts that can be tested and evaluated freely without affecting real users. Any changes made need to be saved, so that the updates can be tried out and evaluated before making live in the flow for the actual users.

 <img width="" height="" alt="Screenshot 2026-09-03 at 7 50 10 AM" src="https://github.com/user-attachments/assets/9aede94b-98c0-4e98-bf0c-d79fb1d220e6" />

3. **Go Live (publishing)** promotes the current version to the next major version (for example 1.2 → 2.0) and marks it LIVE. The live version is the one actually used in Glific flows wherever that assistant ID is referenced. Until a version goes live, real users stay on the previously published version.

<img width="" height="" alt="Screenshot 2026-09-03 at 7 52 16 AM" src="https://github.com/user-attachments/assets/07a0c44f-47f3-47a1-9ce9-9739e1eccc06" />

### Main points to note about assistant id and Go live action

1. Making edits to an assistant and saving a new version does not change its assistant ID.
2. Therefore, the assistant ID does not need to be updated in the flows each time a new version is saved or made live. 
3. To choose which version of the assistant the flow uses, select `Go Live` on that version. 
4. By default, new changes are not made live directly in the flow.
5. To use an assistant with the latest modifications, select `Go Live`.

## Recommended workflow
Edit or create new version of an assistant → Save (creates a new draft version of the assistant) → test in `Try It Out` → Run an evaluation → check `History` to compare scores with previous versions → only then Go Live.

### Why versions are created on modifications, and why "Go Live" is needed
1. To provide flexibility to easily revert to previous versions when making new modifications to assistants.
2. Any new updates can be evaluated before deploying to flows which are in use.

### How to use the assistants in the Glific flow?
The workflow on using the assistants remains the same, can be seen in [Using the OpenAI assistant in the flow editor](https://glific.github.io/docs/docs/Integrations/Filesearch%20Using%20OpenAI%20Assistants/#using-the-openai-assistant-in-floweditor)


# Deprecated models and versions
OpenAI retires older models from time to time. When a model is being retired, Glific marks it **Deprecated** to show which assistants need to move to a newer model.

## In the model dropdown
- The model marked **Best value** is the recommended model for most assistants.
- Deprecated models sit in a collapsed **Deprecated** group at the bottom of the dropdown and can't be selected for a new version.

## Deprecated versions
A version is deprecated when its model is deprecated, or when the Glific team has replaced it with a newer version. It shows a **Deprecated** label in the version dropdown.

- Deprecated versions are **view only**. A deprecated version can be opened to read its prompt, model and files, but it can't be edited, tested in `Try It Out`, evaluated, or made live.
- To reuse a deprecated version, open it and select **Copy into a new draft**. This copies its prompt and knowledge base onto the recommended model. Save the draft to keep it as a new version.
- Deprecated versions that aren't live are grouped under **Deprecated** at the bottom of the version dropdown. The group stays collapsed until it is opened.
- A deprecated version that is live, or the version currently open, stays in the main list with its **Deprecated** label, so it's never hidden.

## Versions the Glific team updates
When a model is retired, the Glific team moves live assistants on that model to a newer one. The assistant ID used in flows stays the same.

For each assistant that is moved:
- A new version is created with the same prompt, knowledge base and guardrails, on the newer model, and it is made live. Settings the newer model doesn't support (such as **Temperature**) are dropped.
- The new version's description says what changed, for example: *Updated by system from Version 1.0 - model changed from gpt-4o to gpt-6-luna because gpt-4o is deprecated*.
- If the old version didn't have the PII guardrail (which removes personal details such as phone numbers from messages), it is turned on in the new version and the description ends with *and PII guardrail enabled*.
- The version that was live before is marked deprecated, with the reason *Replaced by Version 2.0* (the number of the new version).
- Other saved versions are not changed.

Some assistants can't be moved automatically, for example when a knowledge base file is still being processed. These stay on the old model, and their live version keeps the **Deprecated** label. To move one, open the live version, select **Copy into a new draft**, save it, and select **Go Live**.

After the move, test the new live version in `Try It Out` and run an evaluation. **History** shows the old version's score only if it was evaluated before it was deprecated. A deprecated version can't be evaluated, so without an earlier score there is no baseline to compare against.
