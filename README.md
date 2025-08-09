# Ansible RealTime Project

This project demonstrates how to automate AWS EC2 instance creation, configure passwordless SSH, and conditionally manage instance state using Ansible.

## Tasks Overview

### Task 1: Create EC2 Instances Using Ansible Loops

- **Objective:** Launch 3 EC2 instances on AWS:
  - 2 instances with Ubuntu distribution
  - 1 instance with CentOS distribution
- **Method:** Use Ansible's `loop` feature in the playbook to create instances dynamically.
- **Hint:** The control node (where Ansible runs) should use `connection: local` to interact with AWS APIs.

### Task 2: Set Up Passwordless Authentication

- **Objective:** Enable passwordless (key-based) SSH authentication from the Ansible control node to all newly created EC2 instances.
- **Method:** Use Ansible modules to copy the public SSH key to remote instances, ensuring seamless automation.

### Task 3: Automate Shutdown of Ubuntu Instances Only

- **Objective:** Shut down only the Ubuntu EC2 instances using Ansible.
- **Method:** Utilize Ansible's `when` conditional based on gathered facts (`ansible_facts['os_family']`) to target Ubuntu machines for shutdown.

---

## Directory Structure

```
ansible-realtime-project/
│
├── playbooks/
│   ├── create_ec2_instances.yml
│   ├── setup_passwordless_ssh.yml
│   └── shutdown_ubuntu_instances.yml
├── inventory/
│   └── dynamic_aws_ec2.yml
├── group_vars/
│   └── all.yml
├── files/
│   └── your_public_key.pub
└── README.md
```

---

## How To Use

### Prerequisites

- AWS account with appropriate permissions (EC2, VPC, Key Pair, etc.)
- Ansible installed on the control node
- Python `boto3` and `botocore` libraries installed on the control node
- AWS CLI configured with access keys on the control node
- An existing SSH key pair or generate a new one for Ansible to use

### Step 1: Create EC2 Instances

Run the playbook to launch the required instances:
```bash
ansible-playbook playbooks/create_ec2_instances.yml
```
- This playbook uses loops to provision 2 Ubuntu and 1 CentOS EC2 instance.

### Step 2: Set Up Passwordless SSH

After the instances are ready, copy your public key to all instances for passwordless access:
```bash
ansible-playbook -i inventory/dynamic_aws_ec2.yml playbooks/setup_passwordless_ssh.yml
```
- The playbook uses the `authorized_key` module for all hosts.

### Step 3: Shutdown Ubuntu Instances Conditionally

To shut down only the Ubuntu instances:
```bash
ansible-playbook -i inventory/dynamic_aws_ec2.yml playbooks/shutdown_ubuntu_instances.yml
```
- Uses Ansible `when` conditionals based on `ansible_facts`.

---

## Example Playbook Snippets

### 1. EC2 Creation with Loop

```yaml
- name: Launch EC2 instances
  hosts: localhost
  connection: local
  gather_facts: no
  tasks:
    - name: Provision Ubuntu EC2 instances
      ec2_instance:
        # AWS parameters here...
      loop: "{{ range(0, 2) }}"
    - name: Provision CentOS EC2 instance
      ec2_instance:
        # AWS parameters for CentOS...
```

### 2. Setup Passwordless SSH

```yaml
- name: Setup passwordless SSH
  hosts: all
  become: yes
  tasks:
    - name: Add public key to authorized_keys
      authorized_key:
        user: ubuntu_or_centos_user
        state: present
        key: "{{ lookup('file', 'files/your_public_key.pub') }}"
```

### 3. Shutdown Ubuntu Instances Conditionally

```yaml
- name: Shutdown Ubuntu instances
  hosts: all
  become: yes
  tasks:
    - name: Shutdown instance
      shell: shutdown -h now
      when: ansible_facts['os_family'] == "Debian"
```

---

## Notes

- Update AWS region, credentials, VPC, subnet, and key information as per your environment.
- The dynamic inventory (`inventory/dynamic_aws_ec2.yml`) can be set up using `aws_ec2` Ansible plugin.
- Ensure security groups permit SSH from your control node.

---

## References

- [Ansible AWS Guide](https://docs.ansible.com/ansible/latest/scenario_guides/guide_aws.html)
- [ec2_instance Module](https://docs.ansible.com/ansible/latest/collections/amazon/aws/ec2_instance_module.html)
- [authorized_key Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/authorized_key_module.html)
- [Ansible Conditionals](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_conditionals.html)

---
