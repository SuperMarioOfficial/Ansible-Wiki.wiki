```yml
---
- hosts: localhost
  gather_facts: false
  connection: local
  become: yes

  vars:
    packages:
      - apache2
      - mysql-server
      - mysql-common
      - mysql-client

    services:
      - apache2
      - mysql

  tasks:
    - name: Install our packages
      apt:
        name: "{{ item }}"
        state: present
      with_items: "{{ packages }}"

    - name: Confirm services are running
      service:
        name: "{{ item }}"
        state: running
      with_items: "{{ services }}"

   - name: Restart Apache 
      service:
        name: apache2
        state: restarted


```