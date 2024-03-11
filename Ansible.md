### Ansible
  Ansible is a general purpose IT automation platform.
***
### Install Ansible
[ Installing Ansible on specific operating systems](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-specific-operating-systems)
***
### Getting Started with ansible commands.
#### Ansible Version
```yml
ansible --version
```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/a68c01ab-f913-4cd8-9f51-faeb075be79d)
*** 
### Let's play with ansible playbook (.yml) .

#### Local Variables in absible playbook.

```yml
#create {playbook_name}.yml for ansible playbook. 
---
- name: local_variable_in_ansible
  hosts: localhost
  vars:
    - username: Ronak
  tasks:
    - name: console user data
      debug: 
        msg:
          "hello {{username}}"
#To Run:
#ansible-playbook {playbook_name}.yml
```

![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/95e82e8c-c000-4884-acb7-f26c00f243a1)
***

#### Inventory Variables in absible playbook.

```yml
#play1.yml
---
- name: inventory_variable_in_ansible
  hosts: localhost
  vars_files:
    - ansible_inventory.yml
  tasks:
    - name: console  data
      debug: 
        msg:
          "inventory variable =  {{Ini_variable}}"

```

```yml
#ansible_inventory.yml
Ini_variable: "This is inventory variable"
```

![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/fc2ddfe8-2e92-44b0-b859-0aab2a65cb8b)
***

#### Special/Magic variable.

```yml
---
- name: magic_variable_in_ansible
  hosts: localhost
  tasks:
    - name: console data
      debug: 
        msg:
          - "inventory hostname =  {{inventory_hostname}}"
          - "ansible data time  =  {{ansible_date_time.date}}"
          - "ansible system     =  {{ansible_system}}"
          - "ansible user id    =  {{ansible_user_id}}"

#Get more magic variable from here https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html
```

![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/4bce2f9a-3fd7-49ab-9b2a-b75abbf7a770)

***

#### Register as Variable in ansible.

```yml
---
- name: register_variable_in_ansible
  hosts: localhost
  tasks:
    - name: get versions
      shell: |
        python3 --version
        git --version
        ansible --version
      register: version_list
    - name: console the versions
      debug:
        msg : "{{version_list.stdout_lines}}"

```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/91987798-dd25-4300-a82a-b5676585a4f3)

***

#### interactive input:prompt

```yml
---
- name: promt_from_user_in_ansible
  hosts: localhost
  vars_prompt:
    - name: username
      prompt: enter your name
      private: false
    
  tasks:
    - name: console output
      debug: 
        msg:
          "Hello {{username}} ."

```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/820a3c13-24a2-4eec-a5bb-f56c6d41b6be)

***

#### when condition in ansible.

```yml
---
- name: promt_from_user_in_ansible
  hosts: localhost
  vars_prompt:
    - name: username
      prompt: enter your name
      private: false
    - name: password
      prompt: enter your password
  tasks:
    - name: console output
      debug: 
        msg:
          "Logged-in as {{username}} ."
      when: password == "1234"

```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/999c0412-a7a5-4b78-b2d5-b907b298dbf3)

***

#### with_items for multiple items.

```yml
---
- name: multiple_items
  hosts: localhost
  tasks:
    - name: console multiple list of items
      debug: 
        msg: "Items {{item}}"
      with_items:
        - name: ronak
          age: 21
        - name: michale
          age: 38
        - name: dwight
          age: 33
        - name: jim
          age: 30

```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/fc8eecd6-2792-4737-ac2e-c8b03965f2c9)

***

#### Verifying packages installation.

```yml
---

- name: play_for_installation_checking
  hosts: localhost

  tasks:
    - name: checking installation
      apt:
        name: "{{item}}"
        state: present
      with_items:
        - python3
        - ansible
        - git
      
```
![image](https://github.com/Ronak-Ronu/73772127142-Devops-Assignment-2/assets/112187817/a627f2e1-6cbb-4c48-a1f6-498c950bef64)

***
