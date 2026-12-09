# CSC 2510 FINAL

## How to build and run Docker container:
### docker build -t url-shortener .
### docker run -d --name url-shortener -p 3000:3000 url-shortener

## Ansible Inventory
### EX:
#### [worker]
#### vm2 ansible-host=10.128.0.12 ansible_user=paykmurphy

## Ansible Roles and Collections
### ansible-galaxy role install geerlingguy.docker
### ansible-galaxy collection install community.docker

## Running the Playbook
### ansible_playbook -i inventory.ini deploy.yml

## Use of AI
### I also used ChatGPT to help understand the syntax of making a dockerfile and ansible playbook. I also used it for troubleshooting issues. I looked over the suggestions and made sure they worked and also asked questions to better understand those suggestions.

## GitHub repository link: https://github.com/pkmurphy42/F26-devops-final.git

## Evidence
### I added a screenshots directory to the repository which should have screenshots showing the ansible playbook success and all the tests
### Nevermind I'm sorry I wasn't able to add them in time