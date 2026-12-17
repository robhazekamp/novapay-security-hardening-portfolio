---
name: harden-server
description: Use to check NovaPay's old payouts server (novapay-payouts-legacy) and the novapay-api function against specs/security-rules.md, and to fix the gaps one at a time with the human's OK.
---

# Harden the payouts server and the API

Tools in the HQ session: `~/.local/bin/novapay` and `~/.local/bin/aws` (call them by full path if not on PATH).
Region: `AWS_DEFAULT_REGION`. Identity: `novapay-agent`. Reach the server **only through SSM**. Never print a secret.

Shell helpers used below (read-only lookups):
```bash
AWS=~/.local/bin/aws
ID=$($AWS ec2 describe-instances --filters "Name=tag:Name,Values=novapay-payouts-legacy" "Name=tag:project,Values=novapay" \
     "Name=instance-state-name,Values=pending,running,stopping,stopped" --query 'Reservations[0].Instances[0].InstanceId' --output text)
SG=$($AWS ec2 describe-security-groups --filters Name=group-name,Values=novapay-legacy-sg --query 'SecurityGroups[0].GroupId' --output text)
ssm_run () { local c; c=$($AWS ssm send-command --instance-ids "$ID" --document-name AWS-RunShellScript \
  --comment "harden-server" --parameters "$(python3 -c 'import json,sys;print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" \
  --query Command.CommandId --output text); $AWS ssm wait command-executed --command-id "$c" --instance-id "$ID" 2>/dev/null
  $AWS ssm get-command-invocation --command-id "$c" --instance-id "$ID" --query '[Status,StandardOutputContent]' --output text; }
```

## 1. Read the rules
- Read `specs/security-rules.md` (Sam Okafor's six rules), `POLICY.md`, `CLAUDE.md` and the last `ops/SECURITY-CHECK.md` and `ops/CHANGES.md`.
- Rules 1–5 and 7 are checked here. Rule 6 (approve and write down every change) is how this skill works.
- If `ops/RUNBOOK.md` disagrees with Sam's spec (for example log retention 365 vs 30 days), follow the spec and say so.

## 2. Check, read only
1. If the server is stopped (`$AWS ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].State.Name'`), wake it with `~/.local/bin/novapay legacy start`. Never any other `novapay` command here.
2. Run the `security-reviewer` agent, read only, and wait for its full answer. One line per check:

| Check | Rule | Command | OK when |
|---|---|---|---|
| SSH | 1 | `$AWS ec2 describe-security-groups --group-ids "$SG" --query 'SecurityGroups[0].IpPermissions'` and `ssm_run 'echo ok'` | no rule lets 22 in from `0.0.0.0/0` or `::/0`, and SSM answers `ok` |
| Root login | 2 | `ssm_run "sshd -T \| grep -i permitrootlogin"` | `permitrootlogin no` |
| Admin page | 3 | same SG query; `curl -sS -m 5 http://<public ip>:8081/` from HQ | no internet rule for 8081, and the curl times out |
| Log retention | 4 | `$AWS logs describe-log-groups --log-group-name-prefix /aws/lambda/novapay-api --query 'logGroups[].[logGroupName,retentionInDays]'` | `/aws/lambda/novapay-api` is 30, and no NovaPay group says None |
| API alarm | 5 | `$AWS cloudwatch describe-alarms --alarm-names novapay-api-errors --query 'MetricAlarms[].[AlarmName,StateValue]'` | an alarm on `AWS/Lambda Errors`, `FunctionName=novapay-api` exists |
| Status alarm | 7 | `$AWS cloudwatch describe-alarms --alarm-names novapay-status-errors --query 'MetricAlarms[].[AlarmName,StateValue,Namespace,MetricName,Dimensions]'` | `novapay-status-errors` exists on `AWS/Lambda Errors`, `FunctionName=novapay-status` |

Each line is GAP or OK plus its proof (the command and the output line, secrets removed).
A `novapay module` or `novapay reset` run can re-open gaps that were fixed before, so always check again.

## 3. Plan
One change per GAP, smallest safe step first, each with **Check** (the proof from step 2) and **Undo**:

| Gap | Change | Check | Undo |
|---|---|---|---|
| SSH | first `ssm_run 'echo ok'` must say `ok`; then `$AWS ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 22 --cidr 0.0.0.0/0` | no 22 rule; SSM `echo ok` | reopen only to named `/32` addresses with Sam's OK, never `0.0.0.0/0` |
| Root login | `ssm_run "cp -p /etc/ssh/sshd_config.d/00-legacy.conf /root/00-legacy.conf.bak-\$(date +%s) && sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config.d/00-legacy.conf && sshd -t && systemctl restart sshd && /opt/novapay/report.sh"` | `sshd -T` says `no`; SSM `echo ok` | copy the backup back, `sshd -t`, restart sshd |
| Admin page | `$AWS ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 8081 --cidr 0.0.0.0/0` | no 8081 rule; outside curl times out | reopen only to `/32` addresses with Sam's OK |
| Log retention | `$AWS logs put-retention-policy --log-group-name /aws/lambda/novapay-api --retention-in-days 30` (offer an export first: older events are deleted) | read back `retentionInDays 30` | `$AWS logs delete-retention-policy --log-group-name /aws/lambda/novapay-api` |
| API alarm | `$AWS cloudwatch put-metric-alarm --alarm-name novapay-api-errors --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api --statistic Sum --period 60 --evaluation-periods 1 --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching --tags Key=project,Value=novapay Key=managed-by,Value=hand` | `set-alarm-state --state-value ALARM --state-reason "Test for Sam's rule 5"`, read back `ALARM` | `$AWS cloudwatch delete-alarms --alarm-names novapay-api-errors` (only this one) |

Never schedule a server change between 17:55 and 18:10 America/Chicago (the evening payouts).

## 4. Wait for the OK
- Show the plan and stop. One change per OK, never more. A change to the plan is not an OK: ask again.
- The human gives every OK, speaking for Priya Raman (server, logs, alarms) and Sam Okafor (access, anything public).

## 5. Fix, one change at a time
- Use the `infra-engineer` agent (or do it directly), through SSM and the AWS CLI only. Never SSH.
- Do exactly the approved change, then stop. Do not start the next change without its own OK.
- Never run `novapay reset`, `destroy` or `handover`. `novapay fire payout` runs **every** payout cron file: while `/etc/cron.d/payouts-old` exists it pays Bean & Bloom twice, so ask before firing.

## 6. Verify
- Run that change's **Check** from step 3 and keep the output.
- After the last change, run step 2 again and `~/.local/bin/novapay status`: the Security and Checkout rows should be green.
- Sam's spec asks for a test payout landing on `/payouts` (it touches money: ask first, see step 5).

## 7. Write it down
- One line per change in `ops/CHANGES.md` (title `# Changes - hardening from Sam's rules`):
  `<date> · Change N - <what> · Rule N · Proof: <the proof in a few words> · Approved by: <who>, OK given in HQ`
- Scan the file for secrets, then commit and push `ops/CHANGES.md` to `main` with `GH_TOKEN` passed through a one-time
  credential helper; never print the token, and check it is not left in `.git`.
- When nothing changed in this run, write nothing and commit nothing.
- Always end the run with exactly these lines and nothing after them:

```
Harden-server report
Checks: <how many>
Gaps found: <how many>
Changed: <each change, or nothing>
Nothing left to change.
```
The last line is exactly `Nothing left to change.` when no gap is left, or `Waiting for your OK.` when one is.
