# HR Onboarding AI Agent

An AI assistant built in the **Dataiku Cloud** interface to automate new-hire HR questions. 

## Objective
Instead of digging through folders or emailing HR for basic details, new employees can ask one assistant about company policies, their manager, and their onboarding steps.

## Data Used
This mini-project uses two types of synthetic HR data:
* **Structured Data (`employee_directory`):** A tabular dataset containing employee IDs, departments, roles, and reporting managers.
* **Unstructured Data (`hr-policy-documents`):** A managed folder of `.txt` HR policy documents covering topics such as PTO, leave rules, and hybrid work.

## How It Was Built
The project was built visually in Dataiku Cloud using a **Simple Visual Agent** (`hr_onboarding_assistant`) connected to external LLM APIs:

![Dataiku Project Flow](assets/flow.png)

* **Knowledge Bank (`hr_policy_kb`):** Built by processing the `hr-policy-documents` folder through Dataiku's *Embed documents* recipe using Cohere's `embed-v4.0` model, making the text searchable via RAG.
* **LLM Connection:** Powered by Cohere's `Command A` model via API to handle reasoning, tool selection, and grounded responses.
* **Agent Tools:**
  * `lookup_employee` *(Dataset Lookup)* — retrieves exact employee records and manager names from `employee_directory`.
  * `search_hr_policies` *(Knowledge Bank Search)* — searches `hr_policy_kb` to answer policy questions directly from source documents.
* **Agent Skill (`new-hire-onboarding-checklist`):** A reusable markdown skill containing general and department-specific onboarding checklists.

### Reusable Onboarding Skill
Instead of hardcoding long checklists into the agent's main prompt, the onboarding steps are packaged as a standalone **Skill** (`SKILL.md`). The agent only loads the full checklist when a new hire asks for it, keeping responses focused and easy to maintain across departments.

![Onboarding Checklist Skill](assets/onboarding-skill.png)

## Agent in Action
Depending on the question, the agent decides whether to query the employee dataset, search the policy documents, load the onboarding skill, or combine multiple sources in a single turn.

![Agent Configuration and Live Test](assets/agent-design.png)

**Example queries handled by the agent:**
* *Structured lookup:* "Who is listed as the manager for employee 1042?"
* *Policy search (RAG):* "What is the company's hybrid work policy?"
* *Skill + lookup:* "I'm joining as employee 1042. Can you give me my onboarding checklist and confirm who my manager is?"
* *Multi-tool query:* "What is the hybrid work policy, and who is employee 1042's manager?"
