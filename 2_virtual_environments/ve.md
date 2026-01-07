# 1. What a virtual environment is?
A virtual environment is a resource that allows a workspace to be configured with a set of required libraries without affecting the host libraries configuration or the environment library configurations of other workspaces.

# 2. Creating a virtual environment for a new workspace
To create a new virtual environment for a workspace
1. Open a terminal in the workspace root
2. Create the environment: python -m venv .venv
3. Activate the environment:
    - Linux/macOS: source .venv/bin/activate
4. Upgrade pip: python -m pip install --upgrade pip
5. Install dependencies
<!--     - Windows (PowerShell): .venv\Scripts\Activate.ps1
Tip: If activation fails in PowerShell, run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` and restart. -->

> [!NOTE]
> After activation, your prompt shows `(.venv)` and python/pip commands use the virtual environment.
<!-- 
5. Install dependencies: pip install -r requirements.txt
6. Configure the editor to use the virtual environment’s interpreter.
7. Save dependencies: pip freeze > requirements.txt
8. Deactivate when done: deactivate  -->