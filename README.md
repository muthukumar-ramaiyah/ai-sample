## Setup Instructions

1. **Install Python 3.12.9**  
    Use [pyenv](https://github.com/pyenv/pyenv) to install the required Python version:
    ```bash
    pyenv install 3.12.9
    pyenv local 3.12.9
    ```

2. **Create a Virtual Environment**  
    Create a `.venv` folder within this repository:
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    ```

3. **Install Dependencies**  
    Install the required packages:
    ```bash
    pip install -r requirements.txt
    ```