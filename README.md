# Machina-Observatrix
A machina that watches all the time.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is going on, machina?" \
  | uvx machina-observatrix \
    --provider-api-key=sk-proj-... \
    --github-token=ghp_... 
```

Or, with a local pip installation:
```bash
pip install machina-observatrix
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
machina-observatrix multilogue.txt
```
Or:
```bash
machina-observatrix multilogue.txt > output.txt
```
Or:
```bash
machina-observatrix multilogue.txt > tmp && mv tmp multilogue.txt
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-observatrix
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-observatrix > tmp && mv tmp multilogue.txt
```
Or: 
```bash
(cat multilogue.txt; echo:"Theodotos: What do you think, Machina-Observatrix?") \
  | machina-observatrix
```
Or:
```bash
cat multilogue.txt new_turn.txt | machina-observatrix > tmp && mv tmp multilogue.txt
```
Or, if you have installed other machines:
```bash
cat multilogue.md | machina-observatrix \
  | summarizing-machine | judging-machine > summary_judgment.md
```

Or use it in your Python code:
```Python
# Python
import machina_observatrix
```
