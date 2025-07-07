### Setting up Ollama with Open WebUI

Ollama is the backend for running LLMs, while Open WebUI is a web based user interface similar to ChatGPT.

We can run Ollama natively with Python or in a container using Docker or Podman.  
I haven't ran any benchmarks but it seems like running natively gives better token rates by saving some system resources so that's the version I'll be using.

#### To run Ollama + native Open WebUI:
- `brew install ollama`  
This only installs Ollama CLI, if you want an icon indicating Ollama is running, download Ollama from the official website.
- download models	
- Install the required Python version for Open WebUI in ```pyenv``` (currently 3.11): ```pyenv install 3.11.13```
- ```mkdir projects/python/open-webui```
- ```cd projects/python/open-webui```
- Set the python version for this folder: ```pyenv local 3.11.13```
- Create a new venv: ```python -m venv .venv```
- Activate the venv: ```source .venv/bin/activate```
- get the actual Open WebUI package: ```pip install open-webui```

#### Add a start/stop script for Ollama + Open WebUI:
- ```nvim ~/my_scripts/ollama_plus_webui.sh```
- paste the contents of the (script)[https://github.com/Michael-Steshenko/iMop/blob/main/my_scripts/ollama-plus-webui.sh]
- ```sudo nvim ~/.zshrc```
- add an alias for the script ```alias ollamaweb="~/my_scripts/ollama-plus-webui.sh"```
- now you can use ```ollamaweb start``` and ```ollamaweb stop```

#### Manual control without the script
##### Starting manually:
- ```brew services start ollama``` / ```brew services restart ollama```
- ```cd projects/python/open-webui```
- Activate the venv: ```source .venv/bin/activate```
- ```open-webui serve```

##### Shutting down manually:
- kill the terminal window running Open WebUI
- ```brew services stop ollama```