# F26-devops-final
This set of code creates a local docker container that runs a url-shortener at "http://localhost:PORT/". This also conatins the necessary code to deploy to ansible managed nodes from a control node given the inventory.ini is configured to the users local information.

# 1. Docker Build and run
If the user wants to just build and run the docker container locally, clone the repo and traverse into the directory and run...

```bash
sudo docker build -t url-shortener .
```
Then to run the docker container
```bash
sudo docker run -d --name url-shortener -p 3000:3000 url-shortener
```
# 2. Configure Ansible Inventory and any req collections
There are three variables that can be changed inside the ansible inventory.ini file
1. "ansible_host"
2. "ansible_user"
3. "ansible_ssh_private_key_file"

All of these variables need to be customized to the users ansible configuration

The user also needs the collection "community.docker"
```bash
ansible-galaxy collection install community.docker
```

# 3. Execute ansible playbook
From your ansible control machine, execute;
```bash
ansible-playbook -i inventory.ini deploy.yml
```

# 4. Test deployment using curl

Run these **on the machine the playbook deployed to** (SSH into it first). `localhost` refers to that VM, not your own computer.

### Test 1: Verify the application is running
```bash
curl -i http://localhost:3000/
```
Expected: `HTTP/1.1 200 OK` and the HTML for the frontend.

### Test 2: Create a shortened URL
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```
Expected: `HTTP/1.1 201 Created` and JSON containing `originalUrl` and `shortUrl`. The six-character code at the end of `shortUrl` is random.

### Test 3: Verify duplicate prevention
Send the same request again:
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```
Expected: `HTTP/1.1 200 OK` and the same `shortUrl` as Test 2.

### Test 4: Verify redirection
Replace `CODE` with the six-character code from Test 2:
```bash
curl -i http://localhost:3000/CODE
```
Expected: `HTTP/1.1 302 Found` with the header `Location: https://example.com/`.

### Test 5: Verify invalid input handling
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"not-a-url"}'
```
Expected: `HTTP/1.1 400 Bad Request` and `{"error":"Please provide a valid HTTP or HTTPS URL."}`.

# 5. AI disclosure
I did use Claude Opus 5.5 as an AI assistant to explain Dockerfile and Ansible yml formatting and design. It provided Dockerfile and deploy.yml content and explained how each task/step worked so that if something were to fail I could go back and examine where the issue resides. I verified these changes by manually building the image on a VM and using curl to verify that the docker container works on localhost:3000. I also ran the playbook against a test managed node VM twice to first make sure the necessary requirements are installed and then a second time to ensure the playbook verifies existing requirements. Then on the managed node I ran all 5 curl command checks which all came back successful. After reviewing the given files written by Claude and making sure they would work for my specific environment, the complete ansible playbook and dockerfile work as intended.

# 6. Evidence
Evidence of a successful deployment is in the [`proof/`](proof/) folder:
- [`proof/playbook-first-run.png`](proof/playbook-first-run.png): first playbook run against a fresh managed node (`changed=4`: Docker installed, repository cloned, image built, container started).
- [`proof/playbook-second-run.png`](proof/playbook-second-run.png): second run of the same playbook (`changed=0`), showing it is safe to rerun and does not create duplicate containers.
- [`proof/curl-tests.txt`](proof/curl-tests.txt): output of all five curl tests, run on the managed node the playbook deployed to.
