# Agent instructions — hermes-unlimited

Use this experimental Hermes plugin to manage AI-company services and requests. Start with the local tests, which do not require live customer identity. For native installation, use an existing Hermes Agent >=0.21.5. Git and Python 3 are required for the offline checks.

## Install and verify

```sh
git clone https://github.com/rrglab/hermes-unlimited.git
cd hermes-unlimited
python3 -m venv .venv
. .venv/bin/activate
python -m pip install 'cryptography>=41,<51'
python -m unittest discover -s tests -v
```

**Install into Hermes (disabled first):** from an approved Hermes host, run `hermes plugins install rrglab/hermes-unlimited --no-enable` and review dependency consent; run `hermes plugins doctor`. To use identity-dependent tools, follow [Trusted profile setup](README.md#trusted-profile-setup) before enabling with `hermes plugins enable hermes-unlimited`. A trusted host resolver and scoped JustYou token are required; never bypass the authorization boundary. Tests may skip optional browser/live integrations. No live dispatch is proven by local tests.

## Execution rules

- Read README.md and the supplied example before changing inputs.
- Report the actual command, exit status, observed output and any skips or errors. Do not claim a result you have not observed.
- Use an isolated working directory; never expose credentials or private inputs. Ask before enabling external effects or paid services.
