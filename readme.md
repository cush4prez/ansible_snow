# `ansible_snow` — ServiceNow Incident Automation for Ansible Automation Platform (AAP)

An Ansible role and wrapper playbook for automating the full ServiceNow Incident (`incident`) lifecycle—**open**, **update**, **close**, **attach**, and **failure reporting**—inside **Red Hat Ansible Automation Platform (AAP)** workflows. Built to integrate seamlessly with downstream compliance, hardening, and operational playbooks (such as RHEL and Windows Server DISA STIG remediation) via `ansible.builtin.set_stats` and centralized role imports.

---

## Repository Structure

```text
ansible_snow/
├── ansible.cfg                          # Configures roles_path and collections_path for AAP
├── playbooks/
│   └── manage_snow_ticket.yml           # AAP entry-point playbook delegating to ansible_snow
└── roles/
    └── ansible_snow/
        └── tasks/
            ├── main.yml                 # Validates action and dynamically routes task execution
            ├── snow_open_ticket.yml     # Creates/assigns incident and publishes ticket number via set_stats
            ├── snow_update_ticket.yml   # Updates state, hold_reason, work_notes, or closes/cancels
            ├── snow_close_ticket.yml    # Resolves or closes incident with resolution code and notes
            ├── snow_attach_ticket.yml   # Attaches local or base64-encoded files to an incident
            └── snow_fail_ticket.yml     # Captures failed task/error details inside rescue: blocks
```

---

## Prerequisites

1. **Ansible Collection:** `servicenow.itsm` installed in your AAP Execution Environment (or declared in `collections/requirements.yml`).
2. **ServiceNow Instance & Service Account:**
   * A reachable ServiceNow instance (e.g., `https://<instance>.service-now.com`).
   * A dedicated local integration user (e.g., `ansible_api`) with:
     * **Active:** `true`
     * **Web service access only:** `true`
     * **Role:** `itil` (grants read, write, assign, resolve, and cancel permissions on the `incident` table)
3. **AAP Localhost Inventory:**
   * Because `servicenow.itsm` executes REST API calls directly from the AAP Execution Environment, create a dedicated inventory (e.g., `ServiceNow API Inventory`) containing a single `localhost` host with:
     ```yaml
     ansible_connection: local
     ansible_python_interpreter: "{{ ansible_playbook_python }}"
     ```

---

## AAP Custom Credential Type Setup

The `servicenow.itsm` collection reads connection details from environment variables injected by an AAP Custom Credential Type.

### 1. Create the Custom Credential Type
In AAP, go to **Administration > Credential Types > Create credential type** and configure:

* **Name:** `ServiceNow API`
* **Input Configuration:**
  ```yaml
  fields:
    - id: sn_host
      type: string
      label: ServiceNow Instance URL
      help_text: Full URL without trailing slash (e.g., https://dev395418.service-now.com)
    - id: sn_username
      type: string
      label: ServiceNow Username
    - id: sn_password
      type: string
      label: ServiceNow Password
      secret: true
  required:
    - sn_host
    - sn_username
    - sn_password
  ```
* **Injector Configuration:**
  ```yaml
  env:
    SN_HOST: "{{ sn_host }}"
    SN_USERNAME: "{{ sn_username }}"
    SN_PASSWORD: "{{ sn_password }}"
  ```

### 2. Create the Credential
Go to **Resources > Credentials > Create credential**, select **Credential Type: `ServiceNow API`**, and enter your ServiceNow URL, `ansible_api` username, and password.

---

## Role Variables

All variables use the `ansible_snow_` prefix and can be supplied via AAP Job Template **Extra Variables**, **Surveys**, Inventory **Host/Group Variables**, or upstream **`set_stats`** artifacts.

| Variable | Required | Default | Used In | Description |
| :--- | :---: | :--- | :--- | :--- |
| `ansible_snow_action` | **Yes** | — | `main.yml` | Action to perform: `open`, `update`, `close`, or `attach` (case-insensitive). |
| `ansible_snow_ticket_number` | **Yes** *(for update/close/attach)* | — | `update`, `close`, `attach`, `fail` | Incident number (e.g., `INC0010001`). Auto-populated in workflows via `set_stats`. |
| `ansible_snow_short_desc` | No | `'Automated incident created by AAP'` | `open` | Short description of the incident. |
| `ansible_snow_description` | No | `'Opened automatically via Ansible Automation Platform.'` | `open` | Detailed description of the incident. |
| `ansible_snow_impact` | No | `'medium'` | `open`, `fail` | Incident impact (`low`, `medium`, `high`). |
| `ansible_snow_urgency` | No | `'medium'` | `open`, `fail` | Incident urgency (`low`, `medium`, `high`). |
| `ansible_snow_caller` | No | `'admin'` | `open`, `fail` | ServiceNow User ID recorded as the caller. |
| `ansible_snow_assignee` | No | *omitted* | `open`, `fail` | ServiceNow username or `sys_id` to assign the incident to. |
| `ansible_snow_assignment_group` | No | *omitted* | `open`, `fail` | ServiceNow assignment group name or `sys_id`. |
| `ansible_snow_state` | No | `'new'` (`open`) / `'in_progress'` (`update`) | `open`, `update` | Target state (`new`, `in_progress`, `on_hold`, `resolved`, `closed`, `canceled`). |
| `ansible_snow_hold_reason` | No | `'awaiting_caller'` | `update` | Hold reason when `ansible_snow_state` is `on_hold`. |
| `ansible_snow_work_notes` | No | `'Updated automatically via Ansible Automation Platform.'` | `open`, `update` | Internal work note added via `other.work_notes`. |
| `ansible_snow_close_state` | No | `'resolved'` | `close` | Target terminal state (`resolved`, `closed`, `canceled`). |
| `ansible_snow_close_code` | No | `'Solution provided'` | `update`, `close`, `fail` | Valid ServiceNow `close_code` choice. |
| `ansible_snow_close_notes` | No | `'Issue resolved automatically via Ansible Automation Platform.'` | `update`, `close` | Resolution notes recorded upon closure. |
| `ansible_snow_attachment_path` | No | — | `attach` | Local file path on the AAP runner to upload. |
| `ansible_snow_attachment_b64` | No | — | `attach` | Base64-encoded file content passed via `set_stats`. |
| `ansible_snow_attachment_filename` | No | `'stig_report.html'` | `attach` | Filename displayed on the ServiceNow attachment. |
| `ansible_snow_attachment_type` | No | `'text/html'` | `attach` | MIME type for the uploaded attachment. |

### Published Workflow Artifacts (`set_stats`)
When `snow_open_ticket.yml` or `snow_fail_ticket.yml` completes, it publishes workflow artifacts via `ansible.builtin.set_stats`:

* `ansible_snow_ticket_number` — Created or updated incident number (e.g., `INC0010001`)
* `ansible_snow_ticket_sys_id` — Internal ServiceNow 32-character `sys_id` (published by `snow_open_ticket.yml`)
* `ansible_snow_failure_handled` — Boolean (`true`) indicating `snow_fail_ticket.yml` already updated or opened the failure ticket

---

## Centralized Role Reuse (Importing `ansible_snow` into Other Repositories)

Rather than duplicating ServiceNow tasks across multiple playbooks or repositories (such as RHEL STIG, Windows STIG, or patching repos), you can import `ansible_snow` directly into any external repository during AAP Project Sync.

### 1. Add `roles/requirements.yml` to the Consuming Repository
In the root of any repository that needs ServiceNow integration (alongside `site.yml`), create `roles/requirements.yml`:

```yaml
---
roles:
  - name: ansible_snow
    src: https://github.com/<your-org>/ansible_snow.git
    scm: git
    version: main
```

*(If your AAP Execution Environment does not already include `servicenow.itsm`, also add `collections/requirements.yml` in the consuming repository with `- name: servicenow.itsm`.)*

### 2. Configure AAP Project & Job Template Settings
* **Private Repository Access:** If `ansible_snow.git` is private, attach a **Source Control** credential with read access to `ansible_snow.git` on each consuming AAP Project so `ansible-galaxy role install -r roles/requirements.yml` succeeds during **Project Sync**.
* **Job Template Credentials:** Attach your **`ServiceNow API`** credential to the consuming Job Template alongside your Machine credential so `snow_fail_ticket.yml` can authenticate to ServiceNow.
* **Extra Variables Prompting:** Check **Prompt on launch** next to **Extra Variables** on the consuming Job Template so workflow artifacts (`ansible_snow_ticket_number`) pass into the job.

### 3. Use `snow_fail_ticket.yml` Inside a `rescue:` Block
Because AAP drops `set_stats` artifacts from any job node that finishes with a `Failed` status, calling `snow_fail_ticket.yml` inside a `rescue:` block captures `ansible_failed_task` and `ansible_failed_result` before the play exits:

* **If `ansible_snow_ticket_number` exists:** `snow_fail_ticket.yml` updates the existing incident with the exact failed task name and error message in `work_notes` and `close_notes`, and sets its state to `canceled`.
* **If `ansible_snow_ticket_number` is empty:** `snow_fail_ticket.yml` opens a **new** incident containing the failed Job Template name, target host, failed task, and error message, and assigns it via `ansible_snow_assignee` / `ansible_snow_assignment_group`.

```yaml
---
- name: "{{ playbook_display_name | default(awx_job_template_name | default('Automated Playbook Execution')) }}"
  hosts: all
  gather_facts: false

  tasks:
    - name: Execute workload with ServiceNow failure reporting
      block:
        - name: Verify target host is reachable
          ansible.builtin.wait_for_connection:
            connect_timeout: 10
            timeout: 20
          become: false

        - name: Gather facts from target host
          ansible.builtin.setup:

        - name: Execute target role
          ansible.builtin.include_role:
            name: "{{ target_role_name }}"

      rescue:
        - name: Report failure details to ServiceNow
          ansible.builtin.include_role:
            name: ansible_snow
            tasks_from: snow_fail_ticket.yml

        - name: Re-fail play so AAP marks the job Failed
          ansible.builtin.fail:
            msg: "{{ ansible_failed_task.name | default('Task') }} failed: {{ ansible_failed_result.msg | default('See job log') }}"
```

---

## AAP Job Templates & Workflow Architecture

Create Job Templates pointing to **`playbooks/manage_snow_ticket.yml`**, using **`ServiceNow API Inventory`** (`localhost`) and your **`ServiceNow API`** credential, with **Prompt on launch** unchecked on Extra Variables:

1. **`ServiceNow - Open Ticket`**
   ```yaml
   ansible_snow_action: "open"
   ansible_snow_short_desc: "Windows Server DISA STIG hardening execution"
   ansible_snow_description: "Automated DISA STIG baseline remediation started via AAP."
   ```
2. **`ServiceNow - Update Ticket`**
   ```yaml
   ansible_snow_action: "update"
   ansible_snow_work_notes: "DISA STIG remediation status update."
   ```
3. **`ServiceNow - Close Ticket`**
   ```yaml
   ansible_snow_action: "close"
   ansible_snow_close_code: "Solution provided"
   ansible_snow_close_notes: "Windows DISA STIG remediation and operational verification passed."
   ```

### Recommended AAP Workflow Topologies

#### Option 1: Full Lifecycle Tracking (Pre-Opened Ticket)
```text
[Node 1: ServiceNow - Open Ticket]
                │
                ▼ (On Success — passes ansible_snow_ticket_number)
[Node 2: Target Playbook / STIG Hardening (with snow_fail_ticket.yml in rescue:)]
        ├──(On Success)──▶ [Node 3A: ServiceNow - Close Ticket]
        └──(On Failure)──▶ (Handled directly in Node 2 rescue: block — cancels ticket with exact error)
```

#### Option 2: Failure-Only Ticket Creation & Assignment
```text
[Node 1: Target Playbook / STIG Hardening (with snow_fail_ticket.yml in rescue:)]
        ├──(On Success)──▶ (Workflow completes — no ticket opened)
        └──(On Failure)──▶ (Handled in Node 1 rescue: block — opens & assigns new incident with exact error)
```

---

## Standalone CLI / Local Execution Examples

You can test the playbook directly from a jump host by exporting the ServiceNow environment variables:

```bash
export SN_HOST="https://dev395418.service-now.com"
export SN_USERNAME="ansible_api"
export SN_PASSWORD="<your-api-password>"

# 1. Open and assign a new incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=open" \
  -e "ansible_snow_short_desc='Test automated incident'" \
  -e "ansible_snow_assignment_group='Server Operations'"

# 2. Update an existing incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=update" \
  -e "ansible_snow_ticket_number=INC0010001" \
  -e "ansible_snow_work_notes='Hardening step 1 completed.'"

# 3. Close the incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=close" \
  -e "ansible_snow_ticket_number=INC0010001" \
  -e "ansible_snow_close_code='Solution provided'"
```