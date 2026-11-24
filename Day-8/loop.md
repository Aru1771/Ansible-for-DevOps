Ansible Loops:
==============

Topic 1: Basic loop

Theory: What is a loop?
-----------------------
A loop allows Ansible to execute the same task multiple times using different values.

Without a loop:

Suppose you want to install Git, Tree and Nginx on an EC2 instance.

You might write three separate tasks:

    tasks:
      - name: Install Git
        ansible.builtin.package:
          name: git
          state: present
    
      - name: Install Tree
        ansible.builtin.package:
          name: tree
          state: present
    
      - name: Install Nginx
        ansible.builtin.package:
          name: nginx
          state: present

This works, but it creates unnecessary repetition.

With a loop:

You can write one task and provide a list of packages.

    vars:
      packages:
        - git
        - tree
        - nginx
    
    tasks:
      - name: Install packages
        ansible.builtin.package:
          name: "{{ item }}"
          state: present
        loop: "{{ packages }}"

Much simpler!

Understand item:
----------------

This is the most important part:

name: "{{ item }}"


item is a special variable Ansible provides for the current loop iteration.

Suppose your list is:

    packages:
      - git
      - tree
      - nginx

  <img width="855" height="481" alt="image" src="https://github.com/user-attachments/assets/a278c69d-4758-429f-9ae5-b56029c57359" />

Practical task: Install multiple packages on EC2:
-------------------------------------------------

Create a file named loops.yml.


    ---
    - name: Install packages using Ansible loops
      hosts: dev
      become: true
    
      vars:
        packages:
          - git
          - curl
          - unzip
          - tree
          - nginx
    
      tasks:
        - name: Install required packages
          ansible.builtin.package:
            name: "{{ item }}"
            state: present
          loop: "{{ packages }}"


Topic 2: Dictionary Loops
-------------------------

Theory: What is a dictionary?
------------------------------
A dictionary stores data in key-value pairs.

    Example:
    applications:
      Empower:
        version: FR7
        port: 8080
    
      Payment:
        version: FR2
        port: 9090


Here:

    - Empower and Payment are keys.
    - version and port are their associated values.
In a normal list loop, you use item.

In a dictionary loop, you can use item.key and item.value.


Practical example
Create dictionary-loop.yml:


    ---
    - name: Display application configurations
      hosts: dev
    
      vars:
        applications:
          Empower:
            version: FR7
            port: 8080
    
          Payment:
            version: FR2
            port: 9090
    
      tasks:
        - name: Display application details
          ansible.builtin.debug:
            msg: "Application={{ item.key }}, Version={{ item.value.version }}, Port={{ item.value.port }}"
          loop: "{{ applications | dict2items }}"


Understand dict2items
----------------------

This is important:

    loop: "{{ applications | dict2items }}"

dict2items converts a dictionary into a list of key-value objects so Ansible can iterate over it.

Topic 3: Nested Loops in Ansible.
---------------------------------

Theory: What is a nested loop?

* A nested loop means using one loop inside another loop.

Imagine you manage two environments:

    - Development
    - Production
And each environment needs three packages:

    - Git
    - Curl
    - Unzip

* You want to perform an operation for every package in every environment.
* Instead of writing six separate tasks, you can use nested loops.

<img width="981" height="677" alt="image" src="https://github.com/user-attachments/assets/27b847b5-5314-4399-92f5-632c07cc3049" />

Ansible can create these combinations using the product filter.

Practical example: Nested loops using product:

Create nested-loops.yml:


    ---
    - name: Learn nested loops
      hosts: dev
    
      vars:
        environments:
          - dev
          - prod
    
        packages:
          - git
          - curl
          - unzip
    
      tasks:
        - name: Display environment and package combinations
          ansible.builtin.debug:
            msg: "Environment={{ item.0 }}, Package={{ item.1 }}"
          loop: "{{ environments | product(packages) | list }}"


Expected output:

    Environment=dev, Package=git
    Environment=dev, Package=curl
    Environment=dev, Package=unzip
    Environment=prod, Package=git
    Environment=prod, Package=curl
    Environment=prod, Package=unzip

Understand the important syntax

This is the key line:

    loop: "{{ environments | product(packages) | list }}"

<img width="718" height="402" alt="image" src="https://github.com/user-attachments/assets/d2f0762a-d819-4cf5-b5b0-b497c7d2f811" />

For example:

item.0 = dev
item.1 = git


The next iteration:
item.0 = dev
item.1 = curl


And so on.

Remember: With this product() approach, Ansible creates every possible combination of the two lists.

<img width="982" height="446" alt="image" src="https://github.com/user-attachments/assets/7ecf7fca-d4a8-4668-bfde-3abda49232dd" />
