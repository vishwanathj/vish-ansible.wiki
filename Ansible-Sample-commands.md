1. ansible all --inventory=10.10.10.5, -m ping --extra-vars "ansible_user=root ansible_password=default@admin"

2. ansible-playbook -i 10.10.10.5, bigiplogs.yaml -u root --ask-pass (run a playbook by providing username and prompt for password to be asked)

3. ansible-playbook --connection=local --inventory 127.0.0.1, playbook.yml