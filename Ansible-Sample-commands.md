1. ansible all --inventory=10.10.10.5, -m ping --extra-vars "ansible_user=root ansible_password=default@admin"

2. ansible-playbook -i 10.10.10.5, bigiplogs.yaml -u root --ask-pass (run a playbook by providing username and prompt for password to be asked)

3. ansible-playbook --connection=local --inventory 127.0.0.1, playbook.yml

4. ansible-playbook docker_ubuntu.yaml -i 192.168.86.50, -u ubuntu -k --extra-vars "ansible_become_pass=ubuntu" (NOTE: prompts for password to connect to node, sudo password is passed as an extra-var )