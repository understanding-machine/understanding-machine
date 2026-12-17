# Understanding-Machine
A machine that understands what is going on.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Do you understand what it means, machine?" \
  | uvx understanding-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install understanding-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
understanding-machine -a multilogue.txt
```
Or:
```bash
understanding-machine multilogue.txt > response.txt
```
Or:
```bash
understanding-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import understanding_machine
```
