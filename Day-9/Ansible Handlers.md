Ansible Handlers:
-----------------

What are handlers?

* A handler is a special type of Ansible task that runs only when another task notifies it.
* For example, imagine you're managing Nginx on an EC2 instance.

* You update the Nginx configuration file. After updating it, Nginx needs to reload its configuration.

* You could write a separate restart task, but that would restart Nginx every time the playbook runs—even when nothing changed.

Handlers solve this problem.

    - If the configuration changes → notify the handler.
    - If the configuration doesn't change → handler doesn't run.
    - If multiple tasks notify the same handler → it normally runs only once at the end of the play.

<img width="991" height="565" alt="image" src="https://github.com/user-attachments/assets/ebd8ebe7-78c0-4442-bffd-2f7a3f6ebc0d" />

Practical example: Configure Nginx using handlers
-------------------------------------------------
Let's use your Amazon Linux EC2 instance.

Create a playbook called handlers.yml.


    ---
    - name: Configure Nginx using handlers
      hosts: dev
      become: true
    
      tasks:
        - name: Ensure Nginx is running
          ansible.builtin.service:
            name: nginx
            state: started
            enabled: true
    
        - name: Update Nginx configuration
          ansible.builtin.copy:
            content: |
              server {
                  listen 8081;
                  server_name _;
    
                  location / {
                      return 200 "Empower application is running";
                  }
              }
            dest: /etc/nginx/conf.d/empower.conf
            owner: root
            group: root
            mode: '0644'
          notify: Reload Nginx
    
      handlers:
        - name: Reload Nginx
          ansible.builtin.service:
            name: nginx
            state: reloaded


Understand the important syntax

A. notify

    notify: Reload Nginx


This tells Ansible: "If this task changes the configuration file, trigger the handler named Reload Nginx."

B. handlers

handlers:

    - name: Reload Nginx

This defines the handler that gets triggered by the notification.

The handler name must match the notify name.

C. state: reloaded

    state: reloaded

This asks the service manager to reload the running service.

For Nginx, a reload applies configuration changes without performing a full service restart.

<img width="987" height="610" alt="image" src="https://github.com/user-attachments/assets/9161c364-1757-4a07-8b77-ea3741772e38" />
