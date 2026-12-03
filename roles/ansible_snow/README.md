# `ansible_snow` — ServiceNow Incident Automation for Ansible Automation Platform (AAP)

An Ansible role and wrapper playbook for automating the full ServiceNow Incident (`incident`) lifecycle—**open**, **update**, and **close**—inside **Red Hat Ansible Automation Platform (AAP)** workflows. Built to integrate seamlessly with downstream compliance and hardening workflows (such as Windows Server DISA STIG remediation) via `ansible.builtin.set_stats`.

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
            ├── snow_open_ticket.yml     # Creates incident and publishes ticket number via set_stats
            ├── snow_update_ticket.yml   # Moves incident to In Progress and appends work notes
            └── snow_close_ticket.yml    # Closes incident with resolution code and notes
```

---

## Prerequisites

1. **Ansible Collection:** `servicenow.itsm` installed in your AAP Execution Environment (or declared in `collections/requirements.yml`).
2. **ServiceNow Instance & Service Account:**
   * A reachable ServiceNow instance (e.g., `https://<instance>.service-now.com`).
   * A dedicated local integration user (e.g., `ansible_api`) with:
     * **Active:** `true`
     * **Web service access only:** `true`
     * **Role:** `itil` (grants read/write/close permissions on the `incident` table)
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
      help_text: Full URL without trailing slash (e.g., [https://dev395418.service-now.com](https://dev395418.service-now.com))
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

All variables use the `ansible_snow_` prefix and can be supplied via AAP Job Template **Extra Variables**, **Surveys**, or upstream **`set_stats`** artifacts.

| Variable | Required | Default | Used In | Description |
| :--- | :---: | :--- | :--- | :--- |
| `ansible_snow_action` | **Yes** | — | `main.yml` | Action to perform: `open`, `update`, or `close` (case-insensitive). |
| `ansible_snow_ticket_number` | **Yes** *(for update/close)* | — | `update`, `close` | Incident number (e.g., `INC0010001`). Auto-populated in workflows via `set_stats`. |
| `ansible_snow_short_desc` | No | `'Automated incident created by AAP'` | `open` | Short description of the incident. |
| `ansible_snow_description` | No | `'Opened automatically via Ansible Automation Platform.'` | `open` | Detailed description of the incident. |
| `ansible_snow_impact` | No | `'medium'` | `open` | Incident impact (`low`, `medium`, `high`). |
| `ansible_snow_urgency` | No | `'medium'` | `open` | Incident urgency (`low`, `medium`, `high`). |
| `ansible_snow_caller` | No | `'admin'` | `open` | ServiceNow User ID recorded as the caller. |
| `ansible_snow_work_notes` | No | `'Updated automatically via Ansible Automation Platform.'` | `update` | Internal work note added via `other.work_notes`. |
| `ansible_snow_close_code` | No | `'Solved (Permanently)'` | `close` | ServiceNow resolution/close code. |
| `ansible_snow_close_notes` | No | `'Issue resolved automatically via Ansible Automation Platform.'` | `close` | Resolution notes recorded upon closure. |

### Published Workflow Artifacts (`set_stats`)
When `ansible_snow_action: "open"` completes, `snow_open_ticket.yml` publishes two workflow artifacts via `ansible.builtin.set_stats`:

* `ansible_snow_ticket_number` — Created incident number (e.g., `INC0010001`)
* `ansible_snow_ticket_sys_id` — Internal ServiceNow 32-character `sys_id`

---

## AAP Job Templates & Workflow Architecture

Create three Job Templates pointing to **`playbooks/manage_snow_ticket.yml`**, using **`ServiceNow API Inventory`** (`localhost`) and your **`ServiceNow API`** credential, with **Prompt on launch** unchecked on Extra Variables:

1. **`ServiceNow - Open Ticket`**
   ```yaml
   ansible_snow_action: "open"
   ansible_snow_short_desc: "Windows Server DISA STIG hardening execution"
   ansible_snow_description: "Automated DISA STIG baseline remediation started via AAP."
   ```
2. **`ServiceNow - Update Ticket`**
   ```yaml
   ansible_snow_action: "update"
   ansible_snow_work_notes: "DISA STIG remediation encountered an error or triggered rollback. Manual review required."
   ```
3. **`ServiceNow - Close Ticket`**
   ```yaml
   ansible_snow_action: "close"
   ansible_snow_close_code: "Solved (Permanently)"
   ansible_snow_close_notes: "Windows DISA STIG remediation and operational verification passed."
   ```

### Recommended AAP Workflow Topology

```text
[Node 1: ServiceNow - Open Ticket]
                │
                ▼ (Always — passes ansible_snow_ticket_number)
[Node 2: Windows Server STIG Hardening]
        ├──(On Success)──▶ [Node 3A: ServiceNow - Close Ticket]
        └──(On Failure)──▶ [Node 3B: ServiceNow - Update Ticket]
```

---

## Standalone CLI / Local Execution Examples

You can test the playbook directly from a jump host by exporting the ServiceNow environment variables:

```bash
export SN_HOST="[https://dev395418.service-now.com](https://dev395418.service-now.com)"
export SN_USERNAME="ansible_api"
export SN_PASSWORD="<your-api-password>"

# 1. Open a new incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=open" \
  -e "ansible_snow_short_desc='Test automated incident'"

# 2. Update an existing incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=update" \
  -e "ansible_snow_ticket_number=INC0010001" \
  -e "ansible_snow_work_notes='Hardening step 1 completed.'"

# 3. Close the incident
ansible-playbook -i localhost, -c local playbooks/manage_snow_ticket.yml \
  -e "ansible_snow_action=close" \
  -e "ansible_snow_ticket_number=INC0010001"
```
