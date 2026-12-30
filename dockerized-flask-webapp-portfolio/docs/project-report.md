# Dockerized Flask Web Application
## Cisco DEVASC Hands-on Lab Portfolio Report

**Project type:** Application deployment and containerization  
**Platform:** Cisco DEVASC VM / Ubuntu Linux  
**Technologies:** Python, Flask, Jinja2, HTML, CSS, Bash, Docker, VMware

---

## 1. Executive Summary

This project documents the development and containerization of a small Flask web application using Docker. The application displays the client's IP address in an HTML page, renders the page through a Jinja2 template, and serves a CSS stylesheet.

A Bash script automates preparation of the application files, generation of a Dockerfile, image building, and container startup. The completed application was tested through the host's mapped port, and the container's internal files and lifecycle operations were verified.

During the lab, two environment issues were diagnosed and corrected: the virtual machine initially used VMware Host-only networking, which did not provide internet access, and a thread-creation limitation affected pip's progress display and Flask's threaded request handling. The final lab verification succeeded.

## 2. Objectives

- Understand why applications are packaged into containers.
- Create a simple Flask web application.
- Use Jinja2 to insert dynamic values into HTML.
- Separate HTML templates and static CSS files.
- Automate Docker preparation and deployment with Bash.
- Build a Docker image from a Dockerfile.
- Run and inspect a container with port mapping.
- Test the application and manage the container lifecycle.
- Diagnose basic virtual-machine, DNS, Docker build, and runtime issues.

## 3. Lab Environment

| Component | Lab configuration |
|---|---|
| Virtual machine | Cisco DEVASC VM |
| Hypervisor | VMware |
| Guest operating system | Ubuntu Linux |
| VM network adapter | Changed from Host-only to NAT |
| Main VM interface | `ens32` |
| VM address after NAT | `192.168.106.128/24` |
| Default gateway after NAT | `192.168.106.2` |
| Application framework | Flask |
| Application port | TCP 8080 |
| Docker image | `sampleapp:latest` |
| Container name | `samplerunning` |

The base image used was `python:latest` (the Dockerfile used `FROM python`, which resolves to the current `latest` tag at build time). Flask was installed in the image using pip.

## 4. Project Structure

The working directory was:

```text
~/labs/devnet-src/sample-app/
├── sample_app.py
├── sample-app.sh
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── tempdir/
    ├── Dockerfile
    ├── sample_app.py
    ├── templates/
    │   └── index.html
    └── static/
        └── style.css
```

`tempdir` is the Docker build context created by the Bash script. Docker reads the Dockerfile and the files in this directory when building the image.

## 5. Build the Flask Application

### 5.1 Application source

File: `sample_app.py`

```python
from flask import Flask
from flask import request
from flask import render_template

sample = Flask(__name__)

@sample.route("/")
def main():
    return render_template("index.html")

if __name__ == "__main__":
    sample.run(host="0.0.0.0", port=8080, threaded=False)
```

**Explanation:**

- `Flask(__name__)` creates the Flask application.
- `@sample.route("/")` maps the root URL to the `main()` function.
- `render_template("index.html")` renders the HTML template.
- `host="0.0.0.0"` makes the development server listen on all container network interfaces. This is required for access through Docker's published port.
- `port=8080` selects the application port.
- `threaded=False` was added during troubleshooting because the container environment raised `RuntimeError: can't start new thread` when Flask attempted to create a request thread. This is a lab workaround, not a production server configuration.

### 5.2 HTML template

File: `templates/index.html`

```html
<html>
<head>
    <title>Sample app</title>
    <link rel="stylesheet" href="/static/style.css" />
</head>
<body>
    <h1>You are calling me from {{request.remote_addr}}</h1>
</body>
</html>
```

The expression `{{request.remote_addr}}` is Jinja2 template syntax. Flask renders the template and substitutes the request's remote address into the HTML.

### 5.3 CSS stylesheet

File: `static/style.css`

```css
body {background: lightsteelblue;}
```

Flask serves files placed in the `static` directory through the `/static/` URL path by default.

### 5.4 Local application verification

Start the application from the project directory:

```bash
python3 sample_app.py
```

In a second terminal, test the page:

```bash
curl http://127.0.0.1:8080
```

Test the stylesheet:

```bash
curl http://127.0.0.1:8080/static/style.css
```

The Flask process must remain running while these requests are tested. Stop it with `Ctrl+C` when finished.

## 6. Automate the Build with Bash

File: `sample-app.sh`

```bash
#!/bin/bash

mkdir tempdir
mkdir tempdir/templates
mkdir tempdir/static

cp sample_app.py tempdir/.
cp -r templates/* tempdir/templates/.
cp -r static/* tempdir/static/.

echo "FROM python" > tempdir/Dockerfile
echo "RUN pip install --progress-bar off flask" >> tempdir/Dockerfile
echo "RUN mkdir -p /home/myapp" >> tempdir/Dockerfile
echo "COPY ./sample_app.py /home/myapp/" >> tempdir/Dockerfile
echo "COPY ./templates/index.html /home/myapp/templates/" >> tempdir/Dockerfile
echo "COPY ./static/style.css /home/myapp/static/" >> tempdir/Dockerfile
echo "EXPOSE 8080" >> tempdir/Dockerfile
echo "CMD python3 /home/myapp/sample_app.py" >> tempdir/Dockerfile

cd tempdir
docker build -t sampleapp .
docker run -t -d -p 8080:8080 --name samplerunning sampleapp
```

### 6.1 Bash command explanation

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Selects Bash as the script interpreter. |
| `mkdir tempdir` | Creates the Docker build-context directory. |
| `mkdir tempdir/templates` | Creates the template directory. |
| `mkdir tempdir/static` | Creates the static asset directory. |
| `cp sample_app.py tempdir/.` | Copies the Flask source file. |
| `cp -r templates/* tempdir/templates/.` | Copies HTML template files. |
| `cp -r static/* tempdir/static/.` | Copies CSS and other static files. |
| `>` | Creates or overwrites the Dockerfile. |
| `>>` | Appends another instruction to the Dockerfile. |
| `cd tempdir` | Changes into the Docker build context. |
| `docker build -t sampleapp .` | Builds and tags the image as `sampleapp`. |
| `docker run ...` | Creates and starts the named container in detached mode. |

**Repeat-run note:** The lab script uses `mkdir` without `-p`, so rerunning it after `tempdir` exists prints “File exists” warnings. The script continued in this lab. For a more robust reusable script, directory creation and cleanup should be handled deliberately (for example, `mkdir -p` and controlled build-context refresh). That improvement was not part of the original script.

## 7. Dockerfile Explained

The Bash script generates this Dockerfile:

```dockerfile
FROM python
RUN pip install --progress-bar off flask
RUN mkdir -p /home/myapp
COPY ./sample_app.py /home/myapp/
COPY ./templates/index.html /home/myapp/templates/
COPY ./static/style.css /home/myapp/static/
EXPOSE 8080
CMD python3 /home/myapp/sample_app.py
```

| Instruction | Meaning |
|---|---|
| `FROM python` | Uses the official Python base image. |
| `RUN pip install --progress-bar off flask` | Installs Flask in the image. The progress bar was disabled to avoid the observed thread-creation error in this VM environment. |
| `RUN mkdir -p /home/myapp` | Creates the application directory inside the image. |
| `COPY` | Copies the application source, template, and stylesheet into the image. |
| `EXPOSE 8080` | Documents the port the application listens on. It does not publish the port by itself. |
| `CMD` | Defines the command used to start the application when the container starts. |

## 8. Build and Run the Container

Run the script from the project directory:

```bash
bash ./sample-app.sh
```

The build output confirmed:

```text
Successfully built 0dd9e72100c3
Successfully tagged sampleapp:latest
```

The image identifier may differ if the image is rebuilt. The important verification is the successful build and tag.

The container is started by:

```bash
docker run -t -d -p 8080:8080 --name samplerunning sampleapp
```

| Option | Meaning |
|---|---|
| `-t` | Allocates a pseudo-terminal. |
| `-d` | Runs the container in the background. |
| `-p 8080:8080` | Publishes host port 8080 to container port 8080. |
| `--name samplerunning` | Assigns a predictable container name. |
| `sampleapp` | Uses the image built in the previous step. |

## 9. Testing and Verification

### 9.1 Check container status

```bash
docker ps -a
```

The successful result showed `samplerunning` with status `Up` and port mapping:

```text
0.0.0.0:8080->8080/tcp
```

### 9.2 Test the web page

```bash
curl http://localhost:8080
```

Successful response included:

```html
<h1>You are calling me from 172.17.0.1</h1>
```

The address `172.17.0.1` is the Docker bridge gateway address observed by the container for this request. It is different from `127.0.0.1`, which was seen during the earlier direct local test.

### 9.3 Test the stylesheet

```bash
curl http://localhost:8080/static/style.css
```

Successful response:

```css
body {background: lightsteelblue;}
```

### 9.4 Inspect files inside the container

```bash
docker exec -it samplerunning /bin/bash
ls -R /home/myapp
exit
```

The inspection confirmed:

```text
/home/myapp:
sample_app.py  static  templates

/home/myapp/static:
style.css

/home/myapp/templates:
index.html
```

This verified that the expected application files were copied into the container image.

### 9.5 Stop, restart, and remove the container

Stop:

```bash
docker stop samplerunning
```

Restart:

```bash
docker start samplerunning
```

Verify:

```bash
docker ps -a
```

Stop and remove:

```bash
docker stop samplerunning
docker rm samplerunning
```

Verify removal:

```bash
docker ps -a
```

The final output no longer listed `samplerunning`. Removing a container does not remove its image. The `sampleapp:latest` image remains available until explicitly removed.

## 10. Troubleshooting Record

### Issue 1: Docker could not reach Docker Hub

**Observed symptoms:**

- `Temporary failure in name resolution`
- Docker could not resolve `registry-1.docker.io`.
- `ping google.com` failed.
- `ping 8.8.8.8` was also unreachable.

**Diagnosis:** The VM used VMware Host-only networking and had no default route.

**Resolution:** Changed the VMware network adapter from Host-only to NAT, restarted the VM, and verified a default route:

```text
default via 192.168.106.2 dev ens32
```

Then tested IP connectivity and DNS:

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Both tests succeeded.

### Issue 2: pip failed to start a thread during image build

**Observed error:**

```text
RuntimeError: can't start new thread
```

**Resolution used in the lab:** Changed the Dockerfile generation command to disable pip's progress bar:

```bash
echo "RUN pip install --progress-bar off flask" >> tempdir/Dockerfile
```

Flask then installed successfully.

### Issue 3: Flask returned an empty reply

**Observed symptom:**

```text
curl: (52) Empty reply from server
```

**Diagnosis:** `docker logs samplerunning` showed Flask could not start a request thread:

```text
RuntimeError: can't start new thread
```

**Resolution used in the lab:** Changed the Flask startup line to:

```python
sample.run(host="0.0.0.0", port=8080, threaded=False)
```

Then stopped and removed the old container and reran the Bash script to rebuild the image and start a replacement container. The subsequent `curl` request returned the expected HTML.

### Issue 4: Existing temporary directories on a second script run

**Observed message:**

```text
mkdir: cannot create directory ‘tempdir’: File exists
```

**Explanation:** The script had already created the directories during the first attempt. This warning did not prevent the later copy and build steps in this run. A production-quality automation script should be designed to run repeatedly without stale files or avoidable warnings.

## 11. Use Cases and Real-World Relevance

Containerization is commonly used to:

- Package an application with its runtime dependencies.
- Keep development and deployment environments more consistent.
- Simplify application delivery between developer machines, test systems, and servers.
- Run multiple isolated application services on one host.
- Support automated build and deployment workflows.
- Make application versions easier to rebuild, tag, test, and roll back.

This lab demonstrates the fundamentals of building and running one containerized web application. It is a learning project, not a production deployment.

## 12. Security and Production Improvements

The lab intentionally uses a simple development setup. Before using a similar application in production, consider:

1. Pin a supported Python base-image version instead of using the moving `python:latest` tag.
2. Pin application dependencies in a requirements file.
3. Run the application as a non-root user.
4. Use a production WSGI server such as Gunicorn rather than Flask's built-in development server.
5. Add health checks, structured logs, and resource limits.
6. Avoid exposing unnecessary ports and apply host firewall rules.
7. Scan images for vulnerabilities and rebuild them regularly.
8. Add automated tests and CI/CD checks.
9. Make the Bash script idempotent and fail fast on errors.
10. Review container networking and secrets handling before deployment.

These are recommendations for future work; they were not implemented as part of this lab.

## 13. Conclusion

The lab provided hands-on practice in developing a Flask application, templating dynamic HTML with Jinja2, serving static CSS, automating deployment steps with Bash, creating a Docker image, and managing a container.

It also provided practical troubleshooting experience across VMware networking, DNS, Docker image retrieval, pip installation, and Flask runtime behavior.

The final verification demonstrated that the containerized application returned the expected HTML and CSS, that its files were present inside the container, and that the container could be stopped, restarted, and removed.

## 14. Evidence to Add to the Repository

Add your own screenshots or terminal captures for the following items. Do not present sample or recreated output as a screenshot of your environment.

- [ ] Flask application running locally.
- [ ] `sample-app.sh` and generated Dockerfile.
- [ ] Successful Docker image build.
- [ ] `docker ps -a` showing the running container and port mapping.
- [ ] `curl http://localhost:8080` showing the rendered page.
- [ ] CSS response from `/static/style.css`.
- [ ] `docker exec` inspection of `/home/myapp`.
- [ ] Container stop, restart, and removal verification.
- [ ] VMware NAT/default-route troubleshooting evidence (optional).

---

**Portfolio note:** This report records the lab work and troubleshooting actually completed. Future improvements are clearly identified separately from implemented features.
