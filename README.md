# HR Onboarding AI Agent

An AI assistant built in the **Dataiku Cloud** interface to automate new-hire HR questions.

## 🎯 Objective
Instead of digging through folders or emailing HR for basic details, new employees can ask one assistant about company policies, their manager, and their onboarding steps.

## 📂 Data Used
This project is a **prototype** built on realistic sample data provided by Dataiku (mock data modeled on real-world HR setups):

* **Structured Data (`employee_directory`):** A table containing employee IDs, departments, roles, and reporting managers.
* **Unstructured Data (`hr-policy-documents`):** A folder of `.txt` HR policy files covering topics like PTO, leave rules, and hybrid work.

## ⚙️ How It Was Built
The assistant (`hr_onboarding_assistant`) was built visually in Dataiku Cloud by combining **RAG (Retrieval-Augmented Generation)**, structured lookups, external LLM APIs, and modular skills:

![Dataiku Agentic Flow](Agentic%20Flow.png)

* **LLM & Embedding APIs:** Connected external model APIs to Dataiku—tested with the **Google Gemini API** and deployed on the **Cohere API** (`Command A` for reasoning/tool calling and `embed-v4.0` for text embeddings).
* **RAG Knowledge Bank (`hr_policy_kb`):** Turned the unstructured `.txt` policy folder into a searchable vector database so the agent retrieves answers directly from company documents instead of guessing.
* **Agent Tools:**
  * `lookup_employee` — queries the `employee_directory` dataset for exact employee and manager records.
  * `search_hr_policies` — runs RAG searches across `hr_policy_kb` to answer policy questions.
* **Agent Skill (`new-hire-onboarding-checklist`):** A standalone markdown skill containing general and department-specific onboarding checklists, loaded automatically only when a new hire asks for their onboarding steps.

![Agent Skills](Agent%20Skills.png)

## 💬 Agent in Action
When a new employee asks a question, the agent decides on its own which data source, tool, or skill to use—and can combine several in a single answer:

![Agent Configuration and Live Test](Agent%20Configuration%20and%20Live%20Test.png)

* **"Who is listed as the manager for employee 1042?"**
  → Calls `lookup_employee` on the `employee_directory` dataset and returns the exact manager (*Priya Nair*).
* **"What is the company's hybrid work policy?"**
  → Runs a RAG search via `search_hr_policies` on `hr_policy_kb` and answers strictly from the policy document.
* **"I'm joining as employee 1042. Can you give me my onboarding checklist and confirm who my manager is?"**
  → Combines two sources in one reply: looks up the manager in `employee_directory` and loads the `new-hire-onboarding-checklist` skill to generate the tailored checklist.
* **"What is the hybrid work policy, and who is employee 1042's manager?"**
  → Triggers both `search_hr_policies` (RAG) and `lookup_employee` (structured lookup) in the same turn to answer both parts accurately.
