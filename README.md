- How to build and run the Docker container.

docker build -t url-shortener .

docker run -d --name url-shortener-test -p 3000:3000 url-shortener

- How to configure the Ansible inventory and any required collections.

[worker]
146.148.65.181 ansible_user=atj1596 ansible_ssh_private_key_file=/Users/andersonjones/.ssh/laptop_to_gcp

required docker: ansible-galaxy collection install community.docker

- How to execute the Ansible playbook.

From the project dir I run: ansible-playbook -i inventory.ini deploy.yml

- How to verify the deployed application using `curl`.

Test 1:
curl -i http://localhost:3000/
Result: 200 OK

Test 2:
curl -i -X POST http:localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"https://example.com"}'
Result: 200 OK

Test 3:
input and result same as test 2

Test 4:
curl -i http://localhost:3000/2d79fb
Result: 302 Found

Test 5:
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"not-a-url"}'
Result: 400 Bad Request

ChatGPT was used throughout the project by helping make the devops_final_exam.md file more readable as a step by step instruction format. It assisted with understanding in configuring Docker and setting up Ansible as well as troubleshooting SSH and Docker connection issues. The accuracy and functionallity were verified by being able to successfully build and run docker image locally, checking ansible playbook syntac and helping execute ansible deployment. Additionally, it assisted in submitting word doc with test proof to my repo.

repo link: https://github.com/AndyJo64/F26-devops-final


