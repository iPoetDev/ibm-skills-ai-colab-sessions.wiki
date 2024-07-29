# Notebooks

## Jupyter Notebooks: 

Setup Local Notebook Workspace

1. Install Jupyter, Notebook, Volia as per Juypter.org
2. Create, Activate and Se;ect Virtual Environment
3. Install `ipykernel`
4. Create new kernel
5. Start Jupyter
6. Select Kernel for project
   6.1 Create/Import a (New) Jupyter Notebook
   6.2 Choose your Notebook's Kernel

> Sources: [1] [Video: How To Setup & Run Jupyter Notebooks in VS Code w/ Virtual Environment & Kernels (Remote & Local) - Devin Schumacher](https://youtu.be/-j6y-5t37os)  
> Sources: [2][Article: How To Setup & Run Jupyter Notebooks in VS Code w/ Virtual Environment & Kernels (Remote & Local) - devinschumacher.com](https://devinschumacher.com/how-to-setup-jupyter-notebook-virtual-environment-vs-code-kernels/)

## Install Jupyter

### 1. Install Jupyter, Notebook, Volia

- Use `pip install` as not using conda or mamba package management, on Windows, VSCode
- Use Brew for WSL, Linux, macOS to install
- Use `venv` per project environments over _user_ enviornments (`--user`) and _system_ level environments for packages.

### JuypterLab

```bash
#!python3

pip install jupyterlab

# Launch 

juypter lab

```

> <hr>

<details>
<summary>Install Log</summary>
Installing collected packages:
<pre>
 anyio, 
 argon2-cffi-bindings, 
 argon2-cffi, 
 arrow, 
 async-lru, 
 attrs, 
 babel, 
 beautifulsoup4, 
 bleach, 
 certifi,
 cffi, 
 charset-normalizer, 
 defusedxml, 
 fastjsonschema, 
 fqdn, 
 h11, 
 httpcore, 
 httpx, 
 idna, 
 isoduration, 
 jinja2, 
 json5, 
 jsonpointer, 
 jsonschema-specifications, 
 jsonschema, 
 jupyter-events, 
 jupyter-lsp, 
 jupyter-server-terminals, 
 jupyter-server, 
 jupyterlab
 jupyterlab-pygments, 
 jupyterlab-server, 
 MarkupSafe, 
 mistune, 
 nbclient, 
 nbconvert, 
 nbformat, 
 notebook-shim, 
 overrides, 
 pandocfilters, 
 prometheus-client, 
 pycparser, 
 python-json-logger, 
 pyyaml, pywinpty, 
 referencing, 
 requests, 
 rfc3339-validator, 
 rfc3986-validator, 
 rpds-py, 
 send2trash, 
 setuptools, 
 sniffio, 
 soupsieve, 
 terminado, 
 tinycss2, 
 types-python-dateutil, 
 uri-template, 
 urllib3, 
 webcolors, 
 webencodings, 
 websocket-client, 
</pre>
</details>

> <hr>

<details>
<summary>Run Log</summary>
<pre>
[I 2024-07-05 17:53:13.089 ServerApp] jupyter_lsp | extension was successfully linked.
[I 2024-07-05 17:53:13.099 ServerApp] jupyter_server_terminals | extension was successfully linked.
[I 2024-07-05 17:53:13.110 ServerApp] jupyterlab | extension was successfully linked.
[I 2024-07-05 17:53:13.120 ServerApp] notebook | extension was successfully linked.
[I 2024-07-05 17:53:13.128 ServerApp] Writing Jupyter server cookie secret to C:\Users\Charles\AppData\Roaming\jupyter\runtime\jupyter_cookie_secret
D:\Code\IBMSB\.venv\Lib\site-packages\traitlets\traitlets.py:1897: DeprecationWarning: 
    ServerApp.token config is deprecated in jupyter-server 2.0. Use IdentityProvider.token
    return t.cast(Sentinel, self._get_trait_default_generator(names[0])(self))
[I 2024-07-05 17:53:13.659 ServerApp] notebook_shim | extension was successfully linked.
[I 2024-07-05 17:53:13.660 ServerApp] voila.server_extension | extension was successfully linked.
[I 2024-07-05 17:53:13.719 ServerApp] notebook_shim | extension was successfully loaded.
[I 2024-07-05 17:53:13.722 ServerApp] jupyter_lsp | extension was successfully loaded.
[I 2024-07-05 17:53:13.722 ServerApp] jupyter_server_terminals | extension was successfully loaded.
[I 2024-07-05 17:53:13.728 LabApp] JupyterLab extension loaded from D:\Code\IBMSB\.venv\Lib\site-packages\jupyterlab
[I 2024-07-05 17:53:13.728 LabApp] JupyterLab application directory is D:\Code\IBMSB\.venv\share\jupyter\lab      
[I 2024-07-05 17:53:13.729 LabApp] Extension Manager is 'pypi'.
[I 2024-07-05 17:53:14.035 ServerApp] jupyterlab | extension was successfully loaded.
[I 2024-07-05 17:53:14.044 ServerApp] notebook | extension was successfully loaded.
[I 2024-07-05 17:53:14.059 ServerApp] voila.server_extension | extension was successfully loaded.
[I 2024-07-05 17:53:14.060 ServerApp] Serving notebooks from local directory: D:\Code\IBMSB
[I 2024-07-05 17:53:14.060 ServerApp] Jupyter Server 2.14.1 is running at:
[I 2024-07-05 17:53:14.060 ServerApp] http://localhost:8888/lab?token=7ebb81a71da0b99bda657c46dea3a8903d24528a0de6cf41
[I 2024-07-05 17:53:14.061 ServerApp]     http://127.0.0.1:8888/lab?token=7ebb81a71da0b99bda657c46dea3a8903d24528a0de6cf41
[I 2024-07-05 17:53:14.061 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 2024-07-05 17:53:14.147 ServerApp]

    To access the server, open this file in a browser:
        file:///C:/Users/Charles/AppData/Roaming/jupyter/runtime/jpserver-37228-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/lab?token=7ebb81a71da0b99bda657c46dea3a8903d24528a0de6cf41
        http://127.0.0.1:8888/lab?token=7ebb81a71da0b99bda657c46dea3a8903d24528a0de6cf41

[I 2024-07-05 17:53:14.368 ServerApp] Skipped non-installed server(s): bash-language-server, dockerfile-language-server-nodejs,
    javascript-typescript-langserver, jedi-language-server, julia-language-server, 
    pyright, python-language-server, python-lsp-server, r-languageserver, sql-language-server,
    texlab, typescript-language-server, unified-language-server, vscode-css-languageserver-bin, 
    vscode-html-languageserver-bin, vscode-json-languageserver-bin, yaml-language-server
[W 2024-07-05 17:53:36.146 LabApp] Could not determine jupyterlab build status without nodejs

</pre>
</details>

> <hr>

### Juypter Notebook

```python
#!python3

pip install notebook

# Run Notebook

jupyter notebook
```

> <hr>

<details>
<summary>Install Log</summary>
Requirement already satisfied as per jupyterlab
Installing collected packages:
<pre>
 notebook
</pre>
</details>

> <hr>

### Voilà - CLI | Web Application Server

```
#!python3
pip install voila
```

## Configure Jupyter

### CLI

### IDE

#### VSCode Extensions

`3rd Party Bill of Materials - Extensions`

> - ✅ Jupyter (extension ID: ms-toolsai.jupyter)
> - ✅ Jupyter Notebook Renderers (extension ID: ms-toolsai.jupyter-renderers)
> - ✅ Jupyter Keymap (extension ID: ms-toolsai.jupyter-keymap)
> - ✅ Jupyter Cell Tags (extension ID: ms-toolsai.vscode-jupyter-cell-tags)
> - ✅ Jupyter Slide Show (extension ID: ms-toolsai.vscode-jupyter-slideshow)
> - ✅ VS Code Jupyter Notebook Previewer (extension ID: jithurjacob.nbpreviewer)
> - ✅ Juyptext for Notebooks (conguiwu) (extension ID: congyiwu.vscode-jupytext)
> - ✅ Default Python Kernels for Juypter Notebooks (extension ID: donjayamanne.vscode-default-python-kernel)
> - ✅ Juypter TOC (extension ID: xelad0m.jupyter-toc)

**Other | Related**

> - ✅ GitHub Issue Notebooks (extension ID: ms-vscode.vscode-github-issue-notebooks)
> - ✅ Polyglot Notebooks (extension ID: ms-dotnettools.dotnet-interactive-vscode )

## Setup

### 1. Create, activate & select the virtual environment

- Either: i. Clone your repo from GitHub, navigate to and start enabling Python per project
- Or : ii. Make a new repo directory, initialise Git for project and start enabling Python per project

#### Create `venv`

```bash
# syntax
python3 -m venv <virtual environment name>

# example
# that would create a virtual environment named 'myenv'
python3 -m venv myenv
```

```bash
# Check for Pip Version@Latest
# > ... via 🐍 v3.12.4 (.venv) 

python -m pip install --upgrade pip
```

### Activate

```
# syntax
# source <virtual environment name>/bin/activate

# example (Windows/pwsh)
.venv\\Scripts\\activate.ps1

# VS CODE prompts you to set it as default for the project, hit yes
```

## Run Jupyter

### CLI

- Launch with `jupyter lab`

```bash
#!
jupyter lab
``` 
- Create a PWA in Edge, pin to star and task bar.
- Check the generated URL in terminal

> URI: [Jupyter Lab | LocalHost:8888](http://localhost:8888/lab)

![alt text](https://github.com/iPoetDev/ibm-skills-ai-colab-sessions/assets/img_Running_JupyterLab_Local.png)

### Launch an Interactive Window

- `Ctrl + shift + P` + `Create Interactive Window`
  - Multiple Workspace folders opened d:\Code\IBMSB, d:\Langs\Node\v20.15.0
    - Starting interactive window for resource '' with controller `'.jvsc74a57bd089d947ee5d2aaa1eefb549a877eacfb210543ead6485de83f2532087dfd2eefb.d:\Code\IBMSB\.venv\Scripts\python.exe.d:\Code\IBMSB\.venv\Scripts\python.exe.-m#ipykernel_launcher (Interactive)'`

### Start Jupyter Server

- `juypter select intrepter to start Jupyter server `0
  - Process Execution: d:\Code\IBMSB\.venv\Scripts\python.exe -c "import pip;print('6af208d0-cb9c-427f-b937-ff563e17efdf')"
  - Process Execution: d:\Code\IBMSB\.venv\Scripts\python.exe -c "import jupyter;print('6af208d0-cb9c-427f-b937-ff563e17efdf')"
  - Process Execution: d:\Code\IBMSB\.venv\Scripts\python.exe -c "import notebook;print('6af208d0-cb9c-427f-b937-ff563e17efdf')"
  - Process Execution: d:\Code\IBMSB\.venv\Scripts\python.exe -m jupyter kernelspec --version

### Browser

