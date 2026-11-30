WEEK 6 - LLM BASELINE EVALUATION (Release v0.1)

Files:
- main.py
- golden_set.json
- requirements.txt

Run:
1. Install Ollama and make sure it is running.
2. In PowerShell: ollama pull llama3.2
3. Open this folder in VS Code.
4. Create/activate a virtual environment (optional but recommended):
   python -m venv .venv
   .venv\Scripts\Activate.ps1
5. Install dependency:
   pip install -r requirements.txt
6. Run:
   python main.py

The script creates baseline_results.csv in this folder.
