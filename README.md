# AAP network demo: firewall change from request to drift protection

A 15–20 minute demo of Red Hat Ansible Automation Platform for a network team. A ServiceNow
firewall request is validated against NetBox, raised as a change, approved, implemented on a
FortiGate, tested and closed with evidence. A manual change on the firewall is then detected
and reverted within a minute.

The whole environment is built, reset and torn down as code.

```
ServiceNow PDI ──(EDA polls RITMs)──► AAP 2.7 on OpenShift ──(REST API :8443)──► FortiGate-VM 8.0 (permanent trial)
      ▲   change / incident / RITM            │   ▲                                   │ config-change webhook
      └───────────────────────────────────────┘   └──── EDA event stream ◄────────────┘
                                              └──(REST API :8080)──► NetBox 4.7 + Custom Objects ("Firewall Rule" = intent)

One EC2 lab host (RHEL 9, nested virtualization, no Marketplace image) running containerlab + NetBox:

   app-web 10.100.10.10 ──eth1── port2 [ fgt-demo  FortiGate-VM (KVM) ] port3 ──eth1── db-prod 10.100.20.10:5432
   (python, status page :80)          (vrnetlab, built from your qcow2)        (postgres)
   app↔db traffic can only cross the FortiGate; baseline = implicit deny
```

## Repository layout

| Path | What it is |
|---|---|
| `0-lab_setup/site.yml` | Builds everything, steps 01–08 in order (idempotent) |
| `0-lab_setup/playbooks/01…08_*.yml` | AWS lab host → containerlab (FortiGate, app, db) → FortiGate licence/API → NetBox → ServiceNow → AAP/EDA → FortiGate webhook → smoke test |
| `0-lab_setup/templates/topology.clab.yml.j2` | containerlab topology. Add Cisco or Aruba CX nodes here later |
| `0-lab_setup/aap-resources/` | AAP controller and EDA objects for `infra.aap_configuration` |
| `0-lab_setup/reset_demo.yml` / `teardown.yml` | Reset between sessions / remove everything |
| `demo/playbooks/` | The automation the customer sees (job templates in AAP) |
| `extensions/eda/rulebooks/` | EDA rulebooks: ServiceNow requests, FortiGate drift (EDA only scans this path) |
| `demo/files/firewall_rule_schema.yml` | NetBox Custom Objects schema for the Firewall Rule type |
| `execution-environment/`, `decision-environment/` | ansible-builder definitions |

## One-time prerequisites

1. **FortiGate-VM KVM image:** `fortios.qcow2` from the FortiGate-VM KVM zip on support.fortinet.com.
   Set `v_fortios_qcow2` and `v_fortios_version` in `common.yml`. Step 02 copies it to the lab host
   and builds the `vrnetlab/vr-fortios` container image there with [vrnetlab](https://github.com/srl-labs/vrnetlab).
   The image never leaves the lab host, because Fortinet's licence doesn't allow redistributing it.
2. **FortiCloud account** (free), used to activate the FortiGate permanent trial. Alternatively, put a
   Fortinet evaluation licence at `0-lab_setup/files/fortigate.lic`, which makes licensing fully
   automatic.
3. **AWS CLI** on the machine running the build. Step 01 uses it to turn on nested virtualization,
   which `amazon.aws` can't set yet. The lab host must be a type that supports it (C7i/M7i/R7i or
   C8i/M8i/R8i).
4. **Build and push the EE and DE** to a registry AAP can pull from:
   ```bash
   # AAP on OpenShift runs x86_64: always build linux/amd64 (required on Apple Silicon Macs,
   # otherwise jobs and activations fail with "exec format error").
   podman login registry.redhat.io
   export ANSIBLE_GALAXY_SERVER_AUTOMATION_HUB_TOKEN=<offline token from console.redhat.com>
   cd execution-environment && ansible-builder build -t quay.io/<you>/network-demo-ee:1.0 \
       --build-arg ANSIBLE_GALAXY_SERVER_AUTOMATION_HUB_TOKEN \
       --extra-build-cli-args="--platform linux/amd64"
   podman push quay.io/<you>/network-demo-ee:1.0
   cd ../decision-environment && ansible-builder build -f decision-environment.yml \
       -t quay.io/<you>/network-demo-de:1.0 --extra-build-cli-args="--platform linux/amd64"
   podman push quay.io/<you>/network-demo-de:1.0
   # check: both must print linux/amd64
   podman image inspect quay.io/<you>/network-demo-ee:1.0 quay.io/<you>/network-demo-de:1.0 --format '{{.Os}}/{{.Architecture}}'
   ```
   Make both quay.io repositories **public** (quay creates them private), or set `v_registry_auth: true`.
5. **Push this repo** to the Git URL in `v_git_repo_url`. AAP and EDA sync their projects from it.

## Build

```bash
cp 0-lab_setup/vars/common.yml.template  0-lab_setup/vars/common.yml    # fill it
cp 0-lab_setup/vars/secrets.yml.template 0-lab_setup/vars/secrets.yml   # fill it (optionally ansible-vault encrypt)
ansible-galaxy collection install -r collections/requirements-local.yml -p collections
# Python libs the plays need in Ansible's own Python (Homebrew: $(brew --prefix ansible)/libexec/bin/python -m pip install ...)
#   boto3 botocore netaddr jsonschema
# macOS only: avoids "A worker was found in a dead state" (Python fork safety + system proxy lookup)
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES no_proxy='*'
ansible-playbook 0-lab_setup/site.yml
```

Things to get right in `common.yml`:
- `v_mgmt_cidrs` must include the OpenShift cluster's **NAT egress IPs**, because AAP jobs run
  there, and your own IP. The security groups and the FortiGate API trusted hosts use this list.
- `aap_hostname` is the AAP **gateway** URL.

On the first run, step 03 **pauses once**: log in to the FortiGate GUI, choose
**Evaluation License**, and sign in with FortiCloud. To skip the pause, use a `.lic` file or set
`v_fgt_trial_activation_commands`. Everything else is unattended, and any step can be re-run on
its own.

## Before every session

```bash
ansible-playbook 0-lab_setup/reset_demo.yml   # runs "Demo - Reset" in AAP, then the smoke test
```

Wake the ServiceNow PDI first, because it hibernates. The smoke test must end with **Demo ready**.

Open these tabs:
1. App status page: `http://<lab host>`. It should be **red**. `<lab host>` is the lab EC2 public IP:
   `g_lab_public_ip` in `0-lab_setup/vars/generated.yml` (the smoke test prints all the URLs).
   From a terminal: `curl http://<lab host>/api` returns `{"db_reachable": false, ...}`.
2. ServiceNow Service Portal: the **Firewall Access Request** catalog item.
3. AAP: **Jobs** view.
4. NetBox: **Firewall Rules** list.
5. FortiGate GUI (`https://<lab host>:8443`): **Policy & Objects → Firewall Policy**.

NetBox is at `http://<lab host>:8080`.

## Demo script (~17 min)

**Opening (1 min).** "This is the most common ticket your team gets: an app needs to reach a
database. Today it means emails, a CLI change and no evidence. Watch the status page: right now
the app can't reach its database, because the firewall denies it."

**Act 1: Request (2 min, ServiceNow).** Order **Firewall Access Request**:
- Source: `app-web`
- Destination: `db-prod`
- Protocol and port: TCP 5432
- Add a justification.

"The requester never talks to the network team, and they don't need to know IPs, interfaces or
policy IDs."

**Act 2: Validated change (7 min, AAP).** Within about 10 seconds, EDA launches **FW Change - E2E**.
1. **Intake & Validate.** The request is checked against a JSON schema and guardrails (no `any`,
   no insecure ports, nothing wider than /24). `app-web` and `db-prod` are resolved in **NetBox**,
   and the FortiGate interfaces are worked out from NetBox. The playbook also checks whether the
   flow is already allowed. The RITM shows each step.
   - Show the new **planned** Firewall Rule in NetBox, linked to the IP objects.
2. **Pre-checks & Raise Change.** The FortiGate policy lookup reports *implicit deny*, and a live
   TCP test from app-web is blocked. A **normal change** is raised with plans and this evidence,
   and moved to Assess (awaiting approval).
3. **Approval node.** "Your network lead approves here." Approve in AAP; the approval is mirrored
   to ServiceNow.
4. **Snapshot.** The change moves to Implement (AAP records the approval on ServiceNow's approval
   records). The managed policies are snapshotted and the full config backup is attached to the change.
5. **Implement.** Address objects, service and policy are created from the NetBox intent.
6. **Post-check.** The config diff against the snapshot contains only the new policy, the policy lookup
   matches it, and the live TCP test connects. **The status page turns green.**
7. **Close Out.** The NetBox rule becomes **active**, the change is closed *successful* with
   evidence, and the RITM is closed complete.

**Act 3: Drift (5 min).** "Friday night, someone 'just quickly' fixes something by hand."
1. In the FortiGate GUI, edit policy `AAP-RITM…` and set Service to **ALL**.
2. The FortiGate automation stitch fires a webhook to the EDA event stream, and
   **FW Drift - Detect & Remediate** starts.
3. Show the ServiceNow **incident** with the diff (`- TCP-5432` / `+ ALL`).
4. The policy is restored from NetBox and verified, and the incident is resolved, all in under a minute.

"NetBox is the source of truth. The firewall is kept honest automatically."

**Optional Act 4: Guardrail (1 min).** Order a request with source `any`. It is rejected, the RITM
is closed with the reason, and nothing changes.

**Optional: Automatic rollback (great on the workflow graph).** In AAP, add the extra var
`demo_inject_failure: true` to the **FW - Post-check** job template, then order a new request in
ServiceNow as usual (remove the extra var afterwards).
Post-check tests the wrong port and fails, the workflow visibly takes the **Rollback** branch, AAP removes
exactly what the change created (based on the snapshot), proves the deny is back, and **Close Failed
Change** closes the change as *unsuccessful* with the reason in the work notes.

**Close.** "Everything you saw, including this environment, is code in Git. Next steps are your
F5 and your Cisco/HP switches: same pattern, different collections."

## Running a node by hand

Every job template prompts for variables. For example, to run intake against an existing request,
launch **FW Change - E2E** with `ritm_number: RITM0010001`.

## Teardown

```bash
ansible-playbook 0-lab_setup/teardown.yml
```

This removes the AAP objects, deactivates the ServiceNow catalog item (tickets are kept), and
deletes every AWS resource tagged `demo=<v_demo_name>`, including the lab host and everything on it.

## Things verified only on a live build

These are flagged in the code, with fallbacks:
- **FortiGate trial licence:** Fortinet supports the permanent trial on KVM, but documents only GUI
  activation. The build pauses once for it, or a `.lic` file skips the pause. The licence lives on the
  running VM. `Demo - Reset` keeps it; `containerlab destroy` loses it. The fixed `v_fgt_uuid`
  keeps the VM identity stable if you ever redeploy.
- **FortiOS 8.0 in vrnetlab:** the FortiGate kind is community-maintained and lists FortiOS 8.0
  support. It hasn't been run end to end with this repo yet.
- **Drift log IDs:** `v_fgt_drift_logids` (44546–44548) must match your FortiOS build's
  configuration-change log IDs.
- **Webhook reachability:** the FortiGate must reach the EDA event stream route. If it can't, set
  `v_drift_schedule_enabled: true` for a 2-minute scheduled drift check.
- **ServiceNow state model:** the playbooks walk normal changes one legal state at a time, and
  approve generated approvals before Scheduled. Check this on your PDI release.
