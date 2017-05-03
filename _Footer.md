User creation using ansible
---
- hosts: route
  user: root
  become: yes
  tasks:
   - name:  user creation
     user: name=YA370742 shell=/bin/bash createhome=yes group=users uid=1009 state=present password=$1$O6l2OS9E$xLTqWYSuXzJlHQKK6cZb1. update_password=on_create