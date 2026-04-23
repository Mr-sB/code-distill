Distill the current codebase into a `.distill/` knowledge base.

Usage: /distill [path] [--update]

Arguments:
- path: Optional subdirectory to distill (default: entire repo)
- --update: Incremental update based on recent git changes

Invoke the code-distill skill with:
- mode: "update" if --update flag present, otherwise "full"
- scope: path argument if provided, otherwise current working directory

Important:
- Pure LLM analysis — do NOT run build scripts, install dependencies, or execute tests
- INDEX.md must stay under 2000 tokens and include the mandatory routing table
