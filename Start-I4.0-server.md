# Start I4.0 server
## Go to Python directory
To start the I4.0 server you first need to enter the LibI4/PythonManager directory. For that we will use the following terminal command (works for all systems):
```sh
cd LibI4/PythonManager/
```

## Start the I4.0 server
Once that is done, we will now open the Python file called "ai_server_all.py", to do that we will use this command:
### Windows
```sh
py ai_server_all.py
```

### MacOS/Linux
```sh
python ai_server_all.py
```
Or
```sh
python3 ai_server_all.py
```

Once you have run the server script you should see a message that says "Configuration created at 'config.tcfg'! To start the server, please run this script again." or something similar.
You simply do what it say: you run the "ai_server_all.py" script again.

## Changing settings
If you do not change the default configuration, the following models should be loaded:
```
· GPT4All -> "mistral-7b-instruct-v0.1.Q4_0.gguf".
· I4.0 Translator -> "Helsinki-NLP/opus-mt-mul-en", "Helsinki-NLP/opus-mt-en-es".
· Text classifier -> "nlptown/bert-base-multilingual-uncased-sentiment".
```

If you are going to run at I4.0 with these settings, make sure you have at least 12GB or 16GB of RAM, otherwise your computer may freeze and you will have to restart it.
If you have less than 12GB or 16GB of RAM but have the minimum needed for I4.0 (4GB or 8GB of RAM) or more, you will probably need to change the settings. To do this, first open the file called "config.tcfg" with notepad or any other program to edit text.

### Changing GPT4All model
Once you do that, you will be able to change the I4.0 settings. To adapt the I4.0 configuration to 4GB or 8GB of RAM, you only need to change one line.
Change "gpt4all_model=mistral-7b-instruct-v0.1.Q4_0.gguf" to "gpt4all_model=orca-mini-3b-gguf2-q4_0.gguf".

### Changing chatbot
Another thing you can change is the chatbot you will use, instead of using GPT4All ("g4a") which can sometimes consume too many resources you can change it to "hf" to use the "gpt2" model from the Hugging Face website. All (or at least most) text generation models can be used in I4.0 by changing "hf_model=gpt2" to "hf_model=[DESIRED MODEL]". There are also other chatbots that can be used, but I explain that on the "I4.0 Configuration" Wiki page.