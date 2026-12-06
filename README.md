# opencode-gpt-accounts

A tiny terminal menu for switching the ChatGPT (OpenAI) account that **[OpenCode](https://opencode.ai)** is signed in with. Handy when you have several ChatGPT Plus/Pro accounts and one of them hits its usage limit.

One bash file, no dependencies.

## Who is this for?

Use it if **all** of these are true:

- You use the **OpenCode CLI** (`opencode`) and sign in to OpenAI with **"ChatGPT Plus/Pro"** (the browser login).
- You have **more than one ChatGPT account** and want to switch between them quickly.
- You're on **Linux** (tested) or **macOS** (should work) with `bash`.

It is **not** for you if:

- You use the ChatGPT website, desktop app or phone app. This changes nothing there.
- You use the **Codex CLI**, Cursor, Claude Code, Aider or another tool. They keep their logins elsewhere.
- You use an OpenAI **API key**. Just swap the key.
- You're on **Windows** without WSL.

Please check your ChatGPT plan's terms before rotating between several accounts.

## How it works

OpenCode keeps its logins in `~/.local/share/opencode/auth.json`. The script saves named copies of that file and puts the one you pick back in place. That's all it does.

```
Current account: work    Saved: main work spare
  1) Switch to a saved account
  2) Add a new account (log in)
  3) Save current under a name
  4) Save current and log out
  5) Delete a saved account
  q) Quit
```

| Option | What happens |
|---|---|
| 1 Switch | Lists saved accounts by number; the one you pick becomes active. |
| 2 Add | Logs out, runs `opencode auth login` (choose OpenAI, then ChatGPT Plus/Pro, then sign in in the browser), then asks for a name. |
| 3 Save | Saves the current login under a name. |
| 4 Save and log out | Saves it, then runs `opencode auth logout openai`. |
| 5 Delete | Removes a saved copy. The active login stays as it is. |

Before every switch or add, the script saves the active account again. OpenCode refreshes its tokens, so an older saved copy can stop working.

## Requirements

- `bash` 4 or newer (macOS ships bash 3.2; install a newer one with `brew install bash`)
- [OpenCode](https://opencode.ai) installed and working
- A browser for the ChatGPT sign-in

## Installation

### Quick install

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/bot2048/opencode-gpt-accounts/main/gpt-accounts -o ~/.local/bin/gpt-accounts
chmod +x ~/.local/bin/gpt-accounts
```

### From a clone

```bash
git clone https://github.com/bot2048/opencode-gpt-accounts.git
cd opencode-gpt-accounts
install -m 755 gpt-accounts ~/.local/bin/gpt-accounts
```

### Put it on your PATH

Check with `which gpt-accounts`. If nothing prints, add this to `~/.bashrc` or `~/.zshrc` and open a new terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### If opencode lives somewhere else

The script looks for `~/.opencode/bin/opencode`. Otherwise:

```bash
OPENCODE_BIN="$(which opencode)" gpt-accounts
```

## First run

1. Run `gpt-accounts`.
2. Choose **3** and name the account you're signed in with now (for example `main`).
3. Choose **2** once for every other account and name each one.
4. When an account hits its limit, run `gpt-accounts`, choose **1**, pick another, and restart your OpenCode session.

## Where your logins are stored

`~/.local/share/opencode/gpt-accounts/`, one `NAME.json` per account. The folder is mode `700` and the files `600`.

These files contain your login tokens. Never commit, share, upload or sync that folder.

`auth.json` holds every provider OpenCode is signed in to, so switching also brings back whatever other providers were in that saved copy.

## Uninstall

```bash
rm ~/.local/bin/gpt-accounts
rm -r ~/.local/share/opencode/gpt-accounts
```

## Contributing

Issues and pull requests are welcome. Keep it a single dependency-free bash script, and run `bash -n gpt-accounts` and [shellcheck](https://www.shellcheck.net/) before opening a PR.

## Disclaimer

Not affiliated with OpenCode or OpenAI. It only copies a local file around. Use at your own risk.

## License

[MIT](LICENSE)
