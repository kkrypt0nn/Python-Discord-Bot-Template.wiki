1. **Configure `config.json`**:
   - Set your bot's prefix and invite link in the `config.json` file.
   - Here is an explanation of what everything is:
    
      
      | Variable                  | What it is                                     |
      | ------------------------- | ---------------------------------------------- |
      | YOUR_BOT_PREFIX_HERE      | The prefix you want to use for normal commands |
      | YOUR_BOT_INVITE_LINK_HERE | The link to invite the bot                     |
      

2. **Set the Bot Token**:
   - Create an environment variable named `TOKEN` or edit the `.env` file with your bot token.
   - To set up the token you will have to either make use of the [`.env.example`](https://github.com/kkrypt0nn/Python-Discord-Bot-Template/blob/main/.env.example) file, either copy or rename it to `.env` and replace `YOUR_BOT_TOKEN_HERE` with your bot's token or simply create an environment variable named `TOKEN`.

3. **Install Requirements**:
   - Run `python -m pip install -r requirements.txt` to install the required packages.

4. **Start the Bot**:
   - Run `python bot.py` to launch your bot.