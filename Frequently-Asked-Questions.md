<details>
    <summary><h4>Prefix commands are not working?</h4></summary>
    For prefix commands to work you need to enable the <code>MESSAGE_CONTENT</code> intent on Discord's developer portal. You will also need to enable that intent in the bot's code. You can see <a href="https://github.com/kkrypt0nn/Python-Discord-Bot-Template/blob/main/bot.py#L65-L71">here</a> for more information on this regard.
</details>

<details>
    <summary><h4>Slash commands are not showing up?</h4></summary>
    If slash commands are not showing up upon the first start of the bot this is perfectly normal behavior. You will need to <strong>synchronize</strong> them. You can easily do so by sending the following message in a channel your bot can read messages in
    <pre>@Bot sync <guild/global></pre>
    <i>Of course <code>@Bot</code> is you mentioning your actual bot.</i>
    <ul>
        <li>If you use <code>sync guild</code> the slash commands will only be available <strong>in the current guild</strong> where you've executed the command - this is perfect for testing your commands.</li>
        <li>If you use <code>sync global</code> the slash commands will be available in <strong>all guilds across all servers</strong> your bot is in - ideally you'd do that once you are sure the commands are working and you want to make them globally available.</li>
    </ul>
</details>

<details>
    <summary><h4>Getting a `No module named 'audioop'` error?</h4></summary>
    <p>This is because as per Python 3.13, `audioop` has been removed from the standard library (see https://docs.python.org/3/whatsnew/3.13.html#whatsnew313-pep594).</p>
    <p>discord.py officially doesn't support Python 3.13, it is therefore recommended to **downgrade** your Python installation to **3.12** so that you do not face this issue or eventually other issues later on while coding your bot.</p>
</details>

<details>
    <summary><h4>Seeing twice the same slash command?</h4></summary>
    If you see twice the same slash command for the bot this means that you have both <strong>global</strong> and <strong>guild</strong> commands. You will need to <code>unsync</code> them from either the global scope or the guild scope - this can be done with
    <pre>@Bot unsync <guild/global></pre>
    <i>Of course <code>@Bot</code> is you mentioning your actual bot.</i>
</details>

<details>
    <summary><h4>The config.json file is not found?</h4></summary>
    If you are getting an error stating that the <code>config.json</code> file cannot be found, you are most likely running an old version of the template and you should update it.
</details>

<details>
    <summary><h4>How to ask a question properly?</h4></summary>
    The key at getting the most accurate possible answer to your issue is the way you formulate the question and what information you provide. Some of the most useful information to provide are the following:
    <ul>
        <li>Share what the <strong>full</strong> error/traceback is - this will help us getting more context on where the issue is.</li>
        <li>Give the <strong>version of the project</strong> that you are using - this will help us isolate the issue.</li>
        <li><strong>What have you done</strong> to get to that error - this will help us replicate the issue.</li>
        <li>What are the steps you've <strong>already tried</strong> to fix the issue - this will help us not repeat what you've tried already.</li>
    </ul>
    <blockquote>
    💡 <i>The best is to always try on your own solving the problem with the documentations that are offered, as well as the different search engines.</i>
    </blockquote>
</details>

<details>
    <summary><h4>How to setup the Discord bot template?</h4></summary>
    You can check the <a href="./Setup">setup page</a> of the wiki.
</details>

<details>
    <summary><h4>I'm getting the error "Cannot find module ..."</h4></summary>
    Firstly make sure you have installed the requirements correctly with
    <pre>python -m pip install -r requirements.txt</pre>
    <blockquote>
    💡 <i>You may need to replace `python` with `py`, `python3`, `python3.11`, etc. depending on what Python versions you have installed on the machine.</i>
    </blockquote>
    Once that is done, make sure you start the bot with <strong>the same</strong> command you've installed the requirements with. If you've installed the requirements with <code>python</code> then use <code>python bot.py</code>, if you've installed the requirements with <code>python3</code> then use <code>python3 bot.py</code>, etc.
</details>

<details>
    <summary><h4>What permission(s) should I give to my bot(s)?</h4></summary>
    <p>Invite your bot <strong>only</strong> with the permissions <strong>it needs</strong> to work properly. Do not invite your bot with <code>BAN_MEMBERS</code> permission if your bot will never need that permission.</p>
    <p><strong><u>DO NOT</u></strong> invite <strong>any</strong> bot with the <code>ADMINISTRATOR</code> (<code>8</code>) permission, it is <strong>never</strong> needed and <strong>no</strong> bot requires it.</p>
</details>

<details>
    <summary><h4>Why is X not in the Discord bot template?</h4></summary>
    <p>As the name suggests, it is a <strong>template</strong> - not a fully fledged Discord bot that anyone would be able to copy paste and publish a bot with it.</p>
    <p>The idea behind the template is that newcomers can get their head around what's possible to be done with <code>discord.py</code>. It shows some core concepts such as hybrid commands, select menus, etc. so that <strong>you</strong> can code <strong>your</strong> bot <strong>alone</strong>. The template is here so that you can get a small reference on what can be done and how it can be done.</p>
    <blockquote>
    💡 <i>If you believe a <strong>core functionality</strong> of <code>discord.py</code> is missing and not showcased in the template you are free to create an <a href="https://github.com/kkrypt0nn/Python-Discord-Bot-Template/issues/new/choose">issue</a> or <a href="https://github.com/kkrypt0nn/Python-Discord-Bot-Template/discussions/categories/ideas">discussion</a> that follows the <a href="https://github.com/kkrypt0nn/Python-Discord-Bot-Template/blob/main/CONTRIBUTING.md">contributing guidelines</a>.</i>
    </blockquote>
</details>