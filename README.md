## Complete 132 Hands-On Micro-Labs — Zero-to-AI-300 Fresher Curriculum

Sequentially numbered from **Lab 01 to Lab 132** and aligned with the updated **AI-901** (including Microsoft Foundry, Content Understanding, Speech, and Multimodal workloads) and **AI-300** (MLOps & GenAIOps across all five domains).

---

### Module 1: Absolute Basics — Python, Linux & Git (Weeks 1–3 | Labs 01–38)

#### Part A: Python & Data Readiness from Scratch (23 Labs)

* **Lab 01:** Setting Up Python & VS Code and Running Your First `print("Hello, World!")` Script
* **Lab 02:** Storing and Formatting Data with Variables, Strings, Numbers, and f-Strings
* **Lab 03:** Getting User Input and Performing Basic Type Conversions (`int`, `float`, `str`)
* **Lab 04:** Cleaning and Formatting Strings with `.strip()`, `.split()`, `.replace()`, and `.join()`
* **Lab 05:** Writing Decision Logic Using `if`, `elif`, and `else` Statements
* **Lab 06:** Repeating Tasks with `for` and `while` Loops
* **Lab 07:** Managing Ordered Collections Using Python Lists and List Methods
* **Lab 08:** Deduplicating and Protecting Data Using Python Sets and Tuples
* **Lab 09:** Modeling Key-Value Data Using Python Dictionaries (Prepping for JSON)
* **Lab 10:** Filtering and Transforming Data Using List and Dictionary Comprehensions
* **Lab 11:** Writing Reusable Code Blocks with Functions, Parameters, and Return Values
* **Lab 12:** Importing Built-In Modules (`os`, `sys`, `datetime`, `random`)
* **Lab 13:** Passing Command-Line Arguments to a Python Script Using `argparse`
* **Lab 14:** Reading from and Writing to Plain Text (`.txt`) and CSV Files
* **Lab 15:** Parsing and Generating Structured `.json` Files with Python's `json` Module
* **Lab 16:** Handling Runtime Errors Gracefully Using `try`, `except`, and `finally`
* **Lab 17:** Reading Python Tracebacks and Debugging Common Errors (`SyntaxError`, `KeyError`, `TypeError`)
* **Lab 18:** Writing Automated Unit Tests with `pytest` and `assert` Statements
* **Lab 19:** Installing External Packages with `pip` and Making an HTTP `GET` Request with `requests`
* **Lab 20:** Sending a `POST` Request with JSON Payloads and Parsing Nested API Responses
* **Lab 21:** Loading and Inspecting a Tabular Dataset with `pandas` (`read_csv`, `.head()`, `.info()`)
* **Lab 22:** Handling Missing Values and Splitting Train/Test Data with `pandas` and `scikit-learn`
* **Lab 23:** Serializing and Loading a Trained Model Object with `joblib` / `pickle`

#### Part B: Linux & Terminal Essentials (8 Labs)

* **Lab 24:** Navigating the File System Using `pwd`, `ls`, `cd`, and Path Shortcuts
* **Lab 25:** Creating, Copying, Moving, and Deleting Files and Folders (`mkdir`, `touch`, `cp`, `mv`, `rm`)
* **Lab 26:** Viewing and Searching Log Files Using `cat`, `head`, `tail`, and `grep`
* **Lab 27:** Understanding File Permissions and Making Shell Scripts Executable (`chmod`, `chown`)
* **Lab 28:** Setting, Reading, and Exporting Environment Variables (`export`, `echo $VAR`, `env`)
* **Lab 29:** Monitoring Running Processes and Ports (`ps`, `top`, `kill`, `curl`)
* **Lab 30:** Writing a Basic Bash Automation Script to Set Up a Project Folder
* **Lab 31:** Connecting to a Remote Linux VM via SSH

#### Part C: Git & GitHub Collaboration (7 Labs)

* **Lab 32:** Configuring Git Identity and Initializing Your First Local Repository (`git init`, `git status`)
* **Lab 33:** Staging, Committing, and Inspecting History (`git add`, `git commit`, `git log`, `git diff`)
* **Lab 34:** Creating a `.gitignore` File to Protect Secrets and Temporary Files
* **Lab 35:** Connecting a Local Repo to GitHub and Pushing Code (`git remote`, `git push`, `git pull`)
* **Lab 36:** Creating and Switching Feature Branches (`git branch`, `git checkout -b`)
* **Lab 37:** Opening a Pull Request on GitHub and Reviewing Code Changes
* **Lab 38:** Simulating and Resolving a Simple Git Merge Conflict

---

### Module 2: Azure Cloud & AI-901 Foundations (Weeks 4–5 | Labs 39–56)

#### Part A: Azure Portal, Governance & Security Basics (6 Labs)

* **Lab 39:** Navigating the Azure Portal, Subscriptions, and Regions
* **Lab 40:** Creating and Organizing Resources Inside an Azure Resource Group
* **Lab 41:** Setting Up Cost Management Budgets and Billing Alerts to Prevent Overspending
* **Lab 42:** Creating an Azure Storage Account and Uploading Files to Blob Storage
* **Lab 43:** Understanding Users, Roles, and Assigning Basic RBAC Permissions (`Reader` vs. `Contributor`)
* **Lab 44:** Exploring Azure Cloud Shell (Bash) Directly Inside the Browser

#### Part B: Core Machine Learning & AutoML (6 Labs)

* **Lab 45:** Provisioning an Azure Machine Learning Workspace via the Azure Portal
* **Lab 46:** Uploading and Previewing a Tabular CSV Dataset in Azure ML Studio
* **Lab 47:** Running a No-Code Automated ML Regression Experiment (Predicting Numeric Values)
* **Lab 48:** Running a No-Code Automated ML Classification Experiment (Predicting Categories)
* **Lab 49:** Interpreting Model Evaluation Metrics (Accuracy, Precision, Recall, RMSE, Confusion Matrix)
* **Lab 50:** Testing Predictions on a Trained AutoML Model Using Sample Test Inputs

#### Part C: Microsoft Foundry & AI Services Basics — AI-901 Core (6 Labs)

* **Lab 51:** Creating a Microsoft Foundry Hub and Project and Deploying a Base Model in the Portal
* **Lab 52:** Crafting System and User Prompts and Building a Lightweight Chat Client with the Foundry SDK
* **Lab 53:** Building and Testing a Single-Agent Solution in the Microsoft Foundry Portal
* **Lab 54:** Extracting Structured Information from Images and Documents Using Azure Content Understanding
* **Lab 55:** Building a Lightweight Text Analysis and Speech-to-Text App Using Foundry Tools
* **Lab 56:** Configuring Azure AI Content Safety Filters and Testing Responsible AI Guardrails

---

### Module 3: The Ops Bridge — Python Apps, Containers, K8s & Automation (Weeks 6–7 | Labs 57–81)

#### Part A: Production-Ready Python Practices (5 Labs)

* **Lab 57:** Isolating Project Dependencies Using Python Virtual Environments (`venv`)
* **Lab 58:** Freezing and Reproducing Environments with `requirements.txt`
* **Lab 59:** Loading Sensitive API Keys Securely Using `.env` Files and `python-dotenv`
* **Lab 60:** Reading and Validating Application Configuration Files Using `PyYAML`
* **Lab 61:** Adding Structured Console Logging (`logging` module) Instead of `print()` Statements

#### Part B: Containers, ACR & Kubernetes Basics (10 Labs)

* **Lab 62:** Running and Inspecting Your First Pre-Built Container (`docker run`, `docker ps`, `docker logs`)
* **Lab 63:** Writing a Minimal `Dockerfile` for a Python Script and Building a Custom Image
* **Lab 64:** Optimizing Image Size Using a Multi-Stage `Dockerfile`
* **Lab 65:** Passing Runtime Environment Variables into a Docker Container (`docker run -e`)
* **Lab 66:** Running Multi-Container Services Locally with `docker-compose` (App + Mock API)
* **Lab 67:** Creating an Azure Container Registry (ACR) Instance
* **Lab 68:** Tagging a Local Docker Image and Pushing It to ACR (`az acr login`, `docker push`)
* **Lab 69:** Inspecting Kubernetes Architecture (`kubectl get pods`, `nodes`, `services`) on a Local Cluster
* **Lab 70:** Deploying a Stateless Python Inference Container to Kubernetes Using a Deployment YAML
* **Lab 71:** Exposing an Inference Deployment via a Kubernetes Service and Testing Health Probes (`/healthz`)

#### Part C: Azure CLI, Identities, Networking & Bicep IaC (5 Labs)

* **Lab 72:** Authenticating and Creating a Resource Group via Azure CLI (`az login`, `az group create`)
* **Lab 73:** Storing and Retrieving an API Key Programmatically Using Azure Key Vault
* **Lab 74:** Enabling a System-Assigned Managed Identity to Eliminate Hardcoded Passwords
* **Lab 75:** Writing and Deploying Your First Declarative Bicep Template (`storageAccount` + `az deployment group create`)
* **Lab 76:** Configuring Private Endpoints and VNet Integration Basics for Azure Storage & Key Vault

#### Part D: CI/CD Automation with GitHub Actions (5 Labs)

* **Lab 77:** Creating Your First GitHub Actions YAML Workflow Triggered on `git push`
* **Lab 78:** Automating Python Linting (`flake8`) and Unit Tests (`pytest`) in GitHub Actions
* **Lab 79:** Validating Bicep Templates Automatically with `az bicep build` and `what-if` in CI
* **Lab 80:** Configuring Secure Azure Authentication in GitHub Actions Using OIDC Federated Credentials
* **Lab 81:** Setting Up GitHub Environments with Manual Approval Gates Before Production Deployment

---

### Module 4: Classical MLOps on Azure — Exam AI-300 Domains 1 & 2 (Weeks 8–9 | Labs 82–104)

#### Part A: MLOps Infrastructure, Security & Data Versioning (6 Labs)

* **Lab 82:** Deploying an Azure ML Workspace, Storage, and Key Vault Using a Bicep Template
* **Lab 83:** Restricting Network Access on an Azure ML Workspace Using Managed Virtual Networks
* **Lab 84:** Provisioning an Auto-Scaling Azure ML Compute Cluster (`min_nodes=0`) via Azure CLI
* **Lab 85:** Registering an Azure Blob Container as an Azure ML Datastore
* **Lab 86:** Creating and Incrementing Versioned Data Assets (`v1`, `v2`) for Reproducible Training
* **Lab 87:** Sharing Models and Components Across Workspaces Using an Azure ML Registry

#### Part B: Experiment Tracking & Hyperparameter Tuning with MLflow (5 Labs)

* **Lab 88:** Connecting a Local Python Training Script to Azure ML's MLflow Tracking URI
* **Lab 89:** Logging Hyperparameters (`mlflow.log_param`) and Evaluation Metrics (`mlflow.log_metric`)
* **Lab 90:** Saving Trained Model Files and Confusion Matrix Plots as MLflow Artifacts
* **Lab 91:** Comparing Multiple Experiment Runs Side-by-Side in Azure ML Studio to Select the Best Model
* **Lab 92:** Running a Hyperparameter Sweep Job (`SweepJob`) to Auto-Tune Model Parameters

#### Part C: Modular Azure ML Pipelines (5 Labs)

* **Lab 93:** Creating a Custom Conda/Docker Training Environment in Azure ML
* **Lab 94:** Submitting a Single-Step Command Job (`az ml job create`) on a Compute Cluster
* **Lab 95:** Authoring Reusable YAML Components for Data Prep and Model Training
* **Lab 96:** Connecting Components into an End-to-End Pipeline Using Azure ML SDK v2
* **Lab 97:** Packaging a Feature Retrieval Specification with an MLflow Model Artifact

#### Part D: Model Registry, Safe Rollouts & Drift Monitoring (7 Labs)

* **Lab 98:** Registering a Trained Model in the Azure ML Model Registry with Metadata Tags
* **Lab 99:** Generating a Responsible AI Dashboard (Error Analysis & Feature Importance) in Azure ML
* **Lab 100:** Writing an Inference Scoring Script (`init()` and `run()`) and Deploying a Managed Online Endpoint
* **Lab 101:** Executing a Safe Blue/Green Canary Rollout by Splitting Live Traffic (`90% v1 / 10% v2`)
* **Lab 102:** Running a Batch Inference Endpoint Job and Inspecting a Model Data Drift Monitor
* **Lab 103:** Configuring an Automated Event Grid Trigger to Retrain a Model When New Data Arrives
* **Lab 104:** Archiving Deprecated Model Versions and Cleaning Up Unused Endpoints

---

### Module 5: LLMOps & GenAIOps on Azure — Exam AI-300 Domains 3–5 (Weeks 10–11 | Labs 105–126)

#### Part A: GenAIOps Model Deployments & Controls (4 Labs)

* **Lab 105:** Deploying a Foundation Model via Serverless API in Microsoft Foundry
* **Lab 106:** Deploying a Model on Managed Compute vs. Serverless API and Comparing Cost/Throughput
* **Lab 107:** Configuring Token-Per-Minute (TPM) and Request-Per-Minute (RPM) Rate Limits
* **Lab 108:** Calling a Deployed Foundry / Azure OpenAI Endpoint via Python SDK with Retry Handling

#### Part B: RAG Architecture & Azure AI Search (5 Labs)

* **Lab 109:** Splitting Sample PDF/Markdown Documents into Overlapping Text Chunks in Python
* **Lab 110:** Comparing Fixed-Size vs. Sentence/Recursive Chunking Strategies on Retrieval Quality
* **Lab 111:** Generating Vector Embeddings Using an Azure Embedding Model
* **Lab 112:** Provisioning Azure AI Search and Indexing Chunked Documents with Vector Fields
* **Lab 113:** Querying Azure AI Search Using Keyword, Vector, Hybrid, and Semantic Ranker Profiles

#### Part C: Prompt, Agent & Fine-Tuning Lifecycle (7 Labs)

* **Lab 114:** Storing and Versioning `.prompty` / YAML Prompt Templates in Git
* **Lab 115:** Running an A/B Comparison Between Two Prompt Variants on a Golden Test Dataset
* **Lab 116:** Building a Multi-Step Prompt Orchestration Flow (Retrieve Context -> Generate Answer)
* **Lab 117:** Creating a Tool-Calling AI Agent in Microsoft Foundry That Queries an External Function
* **Lab 118:** Generating Synthetic Q&A Evaluation Data Using an LLM in Microsoft Foundry
* **Lab 119:** Preparing a JSONL Fine-Tuning Dataset (System/User/Assistant Format) and Validating Token Counts
* **Lab 120:** Launching, Monitoring, and Evaluating a Supervised Fine-Tuning Job Against the Base Model

#### Part D: Evaluation, Safety & Observability (6 Labs)

* **Lab 121:** Running Automated LLM-as-a-Judge Evaluations (Groundedness, Relevance, Coherence, Fluency)
* **Lab 122:** Running Automated Adversarial / Jailbreak Safety Simulations Against Your Endpoint
* **Lab 123:** Adding an Automated GenAI Evaluation Quality Gate Inside GitHub Actions
* **Lab 124:** Instrumenting OpenTelemetry Tracing Across Multi-Step LLM & Agent Calls
* **Lab 125:** Analyzing Token Usage, Latency Bottlenecks, and Cost Metrics in Application Insights
* **Lab 126:** Configuring Alerts for Latency Spikes, Token Quota Throttling, and Content Filter Triggers

---

### Module 6: Troubleshooting Drills & Guided Capstone (Week 12 | Labs 127–132)

#### Part A: Real-World Beginner Debugging Drills (4 Labs)

* **Lab 127 (Debug Drill 1):** Fixing a Broken Python API Parser (`KeyError` & Malformed JSON Handling)
* **Lab 128 (Debug Drill 2):** Diagnosing and Fixing an `AuthorizationFailed` (403) Managed Identity RBAC Error
* **Lab 129 (Debug Drill 3):** Fixing a Failing Docker Build and Missing Environment Variable in a Container
* **Lab 130 (Debug Drill 4):** Resolving an Azure OpenAI `429 Too Many Requests` Rate-Limit Error with Backoff Logic

#### Part B: End-to-End Capstone & Architecture Defense (2 Labs)

* **Lab 131 (Capstone Deployment):** Deploying an End-to-End Document Q&A RAG Pipeline with Automated Evaluation via Bicep and GitHub Actions
* **Lab 132 (Capstone Walkthrough & Cleanup):** Tracing a Live Query End-to-End in Application Insights, Documenting Architecture Decisions, and Tearing Down Cloud Resources Cleanly
