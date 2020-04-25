```yml
---
- 
  hosts: localhost
  gather_facts: false
  connection: local
  become: yes
    
  tasks:
  - name: install packages
    apt:
      name: "{{ packages }}"
    vars:
      packages:
      - python3-pip
      - python3-setuptools 
      - python3-wheel
      - apache2
      - mysql-server
      - mysql-common
      - mysql-client

  - name: install pips
    pip:
      name: "{{pips}}"
    vars:
      pips:
      - pwntools
      
  - name: gits
    git:
      name: "{{gits}}"
    vars:
      gits:
      - 'some git repository'
  
  - name: Restart Apache 
    service:
      name: apache2
      state: restarted

  - name: Confirm services are running
     service:
      name: "{{ item }}"
      state: running
     with_items: "{{ services }}"
```