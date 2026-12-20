# ee-cis-example

A sample CIS-style baseline for Red Hat family servers, built to show one
idea: **the rules live in the role, the decisions live in your variables.**

It audits a host, optionally fixes it, and reports the score before and
after. Which rules run, how strict they are, and which exceptions apply are
all set in `defaults/main.yml` and overridden from your inventory. You do
not edit the role to tailor it.

The layout follows the conventions of the open-source ansible-lockdown
roles: one switch per rule, section and level switches, and tunable values,
all in defaults. Rule numbers follow the CIS Red Hat Enterprise Linux 9
Benchmark v3.0.0.

This is a teaching sample of 77 rules with simplified checks. It is not the
full benchmark and makes no claim of certification. For production
hardening, use the benchmark itself and a complete implementation.

## Try it

```bash
# audit one host, change nothing
ansible-playbook site.yml -e cis_target=192.0.2.10 -u admin -k -K

# fix what is enabled, then audit again
ansible-playbook site.yml -e cis_target=192.0.2.10 -u admin -k -K -e eecis_run_mode=remediate
```

`-k` and `-K` ask for the login and sudo passwords (needs `sshpass`). With
an inventory, drop `cis_target` and use `-i inventory`.

Output ends with a score and the rules that still fail:

```
fedora-server-04: before 35/78 (44.9%), after 78/78 (100.0%)
```

The full result for every rule is written to
`/var/log/ee-cis-example/report.json` on the host.

## The four ways to tailor it

Everything below is a variable in `defaults/main.yml`.

### 1. Coarse switches

```yaml
eecis_level_2: false     # practical baseline only
eecis_section6: false    # leave a whole benchmark section out
eecis_is_router: true    # this host forwards packets, skip the rules that forbid it
```

### 2. One switch per rule

Every rule has a switch named after its number. Rule 5.1.21 is
`eecis_rule_5_1_21`.

```yaml
# The legacy backup agent logs in as root with a key. Ticket OPS-123.
eecis_rule_5_1_21: false
```

A rule that is off is left out of the audit, the fixes and the score. Keep
the reason next to the override: the variables file becomes the exception
record.

### 3. Values

The rules read their numbers from variables, so tightening a rule is a
one-line override.

```yaml
eecis_sshd_maxauthtries: 3
eecis_pass_minlen: 16
eecis_pass_max_days: 90
```

### 4. Your own rules

Add house rules as data. They are audited, scored and reported like the
built-in ones, get their own switch, and most kinds are fixed automatically.

```yaml
eecis_custom_rules:
  - id: EE.1
    title: Kernel log is readable by root only
    kind: sysctl
    key: kernel.dmesg_restrict
    value: 1
```

| kind | checks | fixed in remediate mode |
|---|---|---|
| `module` | kernel module cannot be loaded (`name`) | yes |
| `sysctl` | kernel parameter (`key`, `value`) | yes |
| `sshd` | effective sshd setting (`key`, `value`) | yes |
| `package` | installed or absent (`name`, `state`) | yes |
| `service` | starts at boot (`name`) | yes |
| `file` | mode with owner and group root (`path`, `mode`) | yes |
| `command` | command output matches a pattern (`argv`, `expected`) | no, audit only |
| `number` | a number in the output is at least or at most a value (`argv`, `op`, `value`) | no, audit only |

`examples/` has a ready-made file for each of the four.

## Where overrides belong

Ansible reads role defaults first and lets everything else override them.
That ordering is what makes this work:

```
defaults/main.yml            the role's baseline (lowest priority)
group_vars/all.yml           your organisation's baseline
group_vars/webservers.yml    exceptions for one kind of host
host_vars/web01.yml          exceptions for one host
-e / survey / extra vars     one run only (highest priority)
```

A typical project:

```
inventory/
  hosts.ini
  group_vars/
    all.yml           eecis_level_2: false, banner text, password policy
    container_hosts.yml   eecis_is_router: true
    legacy.yml        eecis_rule_5_1_21: false, with the ticket number
```

The role is identical for every team that uses it. Only these files differ.

## How it works

- `vars/main.yml` is the rule catalog: number, level, title, kind and what
  to check. Values written as `"{{ eecis_... }}"` come from defaults.
- `tasks/prelim.yml` selects the active rules from the switches.
- `tasks/audit.yml` runs one read-only command per rule and scores it. SSH
  is judged on the effective configuration (`sshd -T`), so a setting counts
  wherever it was set. The audit also runs under `--check`.
- `tasks/remediate.yml` fixes whole kinds of rule from the catalog, then has
  one task per rule that needs its own handling, named and tagged by rule
  number.
- `tasks/report.yml` prints the score and writes the JSON report.

## Safety

- Every change lands in a drop-in file named `60-ee-cis` (sshd uses
  `00-ee-cis.conf`). Backing a change out is deleting one file.
- The sshd drop-in is tested with `sshd -t`. If it fails, the file is
  removed and sshd keeps its previous settings.
- Password login over SSH is not touched.
- Not changed: existing accounts' password ageing, PAM lockout, audit
  rules, and a host with SELinux fully disabled.

## Using it from your own project

Do not copy the role. Reference it and keep your decisions in your own
repository:

```yaml
# roles/requirements.yml
roles:
  - name: ee_cis_example
    src: https://github.com/engexcellence-co/ee-cis-example.git
    scm: git
    version: main
```

```bash
ansible-galaxy role install -r roles/requirements.yml -p roles/
```

AWX, Ascender and Ansible Automation Platform install `roles/requirements.yml`
on every project sync, so a job template needs nothing extra.

## Checks

```bash
ansible-playbook --syntax-check site.yml
ansible-lint
```
