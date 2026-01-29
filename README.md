# Regulatory-Aligned Loan Evaluation Assistant

## 📘 Capstone Project Overview

This project implements a **Regulatory Reasoning Assistant** designed to assist bank examiners and compliance officers. It leverages Advanced Prompt Engineering and RAG (Retrieval-Augmented Generation) patterns to act as a strict, policy-grounded evaluator compliant with **FDIC Risk Management Standards (RMS Manual - Section 3.2)**.

The system ensures that Large Language Models (LLMs) operate within strict regulatory guardrails, providing risk assessments rather than making automated credit decisions, thereby maintaining a "Human-in-the-Loop" high-stakes decision process.

## 🚀 Key Features

*   **Single Source of Truth**: Strictly anchored to the provided FDIC RMS Manual Section 3.2.
*   **Regulatory Compliance**: The model refuses to make final loan decisions (Approve/Reject), offering only risk assessments and policy references.
*   **Structured Data Extraction**: Automatically converts raw, unstructured loan application text into valid, structured JSON.
*   **Intelligent Policy Retrieval**: Optimizes LLM context usage by retrieving only relevant regulation sections based on the specific loan scenario.
*   **Professional UI**: A user-friendly Gradio interface for seamless interaction.
*   **Automated Evaluation**: Includes a "Judge Model" framework to quantitatively evaluate system prompt adherence and answer quality.

## 🛠️ System Architecture

The project follows a multi-phase workflow:

1.  **Knowledge Base (Policy Ledger)**:
    *   Pre-converted and structured representation of the 87-page FDIC RMS Manual Section 3.2.
2.  **LLM-Based Data Extraction**:
    *   Ingests raw loan application text.
    *   Outputs normalized JSON Schema (Applicant, Employment, Loan Request, Property, Credit Profile).
3.  **Intelligent Retrieval**:
    *   Accepts the User Question and Loan JSON.
    *   Extracts specific, relevant policy sections to reduce context noise (70-90% reduction).
4.  **Regulatory Analysis Engine**:
    *   Combines Loan Data + Relevant Policy + User Query.
    *   Generates an analysis adhering to strict system prompts and behavioral guardrails.
5.  **Evaluation Framework**:
    *   Uses independent "Judge" models to score responses on Accuracy, Faithfulness, Hallucination Control, and Tone.

## 📦 Requirements

*   Python 3.8+
*   OpenAI API Key (or compatible LLM endpoint)

**Dependencies:**
*   `gradio`
*   `openai`
*   `pandas`
*   `matplotlib`
*   `numpy`

## 🔧 Installation

1.  Clone the repository or download the project files.
2.  Install the required Python packages:

    ```bash
    pip install -r requirements.txt
    ```

## 🚀 Usage

1.  **Set API Key**: Open the notebook and locate the `API_KEY` configuration cell. Paste your valid OpenAI API key.
2.  **Run the Notebook**: Execute all cells in `Loan_Application_RAG.ipynb` to initialize the models, prompts, and logic.
3.  **Launch Dashboard**: The final cell initializes a Gradio web interface.
    *   **Input**: Paste a raw loan application description in the text box.
    *   **Extract**: Click "Extract & Analyze Details" to Structure the data.
    *   **Chat**: Ask compliance questions (e.g., "What regulatory factors apply to this LTV ratio?").

## 📊 Evaluation Metrics

The project includes built-in rubrics for evaluating model performance:
*   **System Prompt Evaluation**: Scores Task Clarity, Context Definition, Constraint Enforcement, etc.
*   **Answer Evaluation**: Scores Accuracy, Faithfulness, Hallucination Control, Regulatory Judgment, and Professional Tone.

## ⚠️ Disclaimer

**This tool is for educational and assistive purposes only.**
It does not constitute approval, denial, recommendation, or eligibility determination for any loan. Final credit decisions require qualified human lending authority in accordance with board-approved lending policies and applicable laws.
