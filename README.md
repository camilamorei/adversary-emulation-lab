# Adversary Emulation Lab

Adversary emulation on Linux mapped to MITRE ATT&CK, where every technique I run as an attacker is paired with the detection that catches it.

## Idea

Red team shows what an attacker does, blue team shows what the defender sees. Purple team puts the two together: for each ATT&CK technique I run the attack, capture the telemetry it leaves in the logs, and write a Sigma detection for it. The rules convert to Splunk and Elastic with `sigma-cli`.

This repo is the bridge between my offensive practice and my [detection-as-code](https://github.com/camilamorei/detection-as-code) work.

## Lab

- Host: Linux (Arch based).
- Telemetry: `auditd` with an execve rule, which records every process execution (the Linux equivalent of Sysmon process creation).
  ```bash
  sudo auditctl -a exit,always -F arch=b64 -S execve -k redteam
  ```
- Finding the attack in the noise:
  ```bash
  sudo ausearch -k redteam -ts recent -i | grep -E 'EXECVE.*(passwd|group)'
  ```

The audit rule is not persistent, so it clears on reboot and leaves the system untouched.

## Techniques

| Tactic | Technique | ATT&CK ID | Detection | Status |
| --- | --- | --- | --- | --- |
| Discovery | Local Account Discovery | T1087.001 | [rule](techniques/T1087.001-account-discovery/local-account-discovery.yml) | Done |
| Execution | Unix Shell | T1059.004 | [rule](techniques/T1059.004-unix-shell/reverse-shell-dev-tcp.yml) | Done |
| Persistence | Cron | T1053.003 | [rule](techniques/T1053.003-cron/cron-persistence.yml) | Done |
| Credential Access | /etc/shadow access | T1003.008 | [rule](techniques/T1003.008-etc-shadow/shadow-file-read.yml) | Done |

Each technique folder holds the Sigma rule, and notes on the attack and the telemetry it produces.

## Validating and converting

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

sigma check techniques/
sigma convert -t splunk --without-pipeline techniques/T1087.001-account-discovery/local-account-discovery.yml
```

## Safety

Everything here runs in a lab I own, using harmless discovery commands. Adversary emulation is only safe and legal against systems you are authorized to test.

## Status

Work in progress. Techniques are added one tactic at a time.
