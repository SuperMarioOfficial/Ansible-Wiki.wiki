```yml
---
- 
  hosts: localhost
  gather_facts: false
  connection: local
  become: yes
    
  tasks:
  - name: Update apt packages
    apt:
      update_cache: "yes"
      force_apt_get: "yes"

  - name: install packages
    apt:
      name: "{{ packages }}"
    vars:
      packages:
      - python3-pip
      - python3-setuptools 
      - python3-wheel

  - name: install docker-tools
    apt:
      name: "{{ packages }}"
    vars:
      packages:
      - apt-transport-https
      - ca-certificates
      - curl
      - gnupg2
      - software-properties-common

  - name: install pips
    pip:
      name: "{{pips}}"
    vars:
      pips:
      - pwntools

  - name: Add Docker GPG apt Key
    apt_key:
      url: https://download.docker.com/linux/ubuntu/gpg
      state: present

  - name: Save the current Ubuntu release version into a variable
    shell: lsb_release -cs
    register: ubuntu_version

  - name: Add Docker Repository
    apt_repository:
      repo: "deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ubuntu_version.stdout }} stable"
      state: present

  - name: Update apt packages
    apt:
      update_cache: "yes"
      force_apt_get: "yes"

  - name: install docker
    apt:
      name: "{{ packages }}"
    vars:
      packages:
      - docker-ce
      - docker-ce-cli
      - containerd.io

  - name: Bootstrap a host without python2 installed
    raw: groupadd docker ;  usermod -aG docker $USER ; newgrp docker 

  - name: Confirm services are running
     service:
      name: "{{ item }}"
      state: running
     with_items: "{{ services }}"



```