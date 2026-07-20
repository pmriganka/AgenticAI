Everything is done using "uv" python package instead of pip

Go To https://docs.astral.sh/uv/#highlights
For Windows issue in Powershell "powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex""

uv init - To create the directories
uv venv -  To create a virtual environment
.venv\Scripts\activate - To activate virtual environment

create requirements.txt and include

langchain
langchain_community
langchain-openai
langchain-groq
python-dotenv
langchain-google-genai

uv add -r requirements.txt -> install all the packages
uv add ipykernel

For API keys
Open API Key -> https://platform.openai.com/api-keys
Groq API Key -> https://console.groq.com/keys
Google API Key -> https://aistudio.google.com/app/api-keys?project=my-flaskproject

