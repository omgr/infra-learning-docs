# 📅 Stage 1 – Docker Weekly Learning Plan (Interactive Style)

Each module below has 4 parts:

1. **Concepts explained clearly** (theory + why it matters)
2. **Core syntax / patterns** (cheatsheet style)
3. **Guided tasks** (do step by step with me)
4. **Self-practice tasks** (easy, medium, hard — for you to try & submit back for feedback)

---

## 🔹 Week 1 – Docker Basics & Images

**Concepts**

* Client ↔ Daemon ↔ Runtime.
* Containers are isolated processes, not VMs.
* Images are layered filesystems (read-only).
* Containers = running instances of images (with a writable layer).

**Syntax you must know**

* `docker run [options] image [command]`
* `docker ps` / `docker stop` / `docker rm`
* `docker pull` / `docker images` / `docker rmi`
* `docker inspect`

**Guided Tasks**

* Run Ubuntu, enter shell, inspect OS files.
* Run Nginx, map ports, curl locally.
* Inspect the image history (`docker history nginx`).

**Self-Practice Tasks**

* **Easy:** Run an `alpine` container, install curl inside it, curl google.com.
* **Medium:** Run Redis container, connect to it with redis-cli (second container).
* **Hard:** Use `busybox` to simulate a ping container continuously pinging google.com.

---

## 🔹 Week 2 – Dockerfiles & Custom Images

**Concepts**

* Dockerfiles are *recipes* for images.
* Each line creates a **layer** → immutable → cached.
* Common instructions:

  * `FROM` (base image)
  * `RUN` (execute a command at build time)
  * `COPY` / `ADD` (copy files into image)
  * `WORKDIR` (set working dir)
  * `CMD` (default run command at container start)
  * `ENTRYPOINT` (mandatory start process)

**Why matters**

* Lets you package code + dependencies → portable app.
* Different ways to write a Dockerfile affect performance & reusability.

**Guided Tasks**

* Build a Python app Dockerfile (like your `app.py`).
* Experiment: replace `CMD ["python", "/app.py"]` with `ENTRYPOINT`.
* Rebuild, run → notice difference.

**Self-Practice Tasks**

* **Easy:** Write Dockerfile for Node.js app printing “Hello World”.
* **Medium:** Write Dockerfile for Python app that reads from a file (mount host file).
* **Hard:** Write Dockerfile for a Flask webserver that returns “Welcome to Docker!” on port 5000.

---

## 🔹 Week 3 – Data Persistence (Volumes & Bind Mounts)

**Concepts**

* Containers are *ephemeral* → once deleted, data gone.
* Volumes: managed by Docker, stored outside container lifecycle.
* Bind mounts: directly map host folder into container.

**Syntax you must know**

* `-v volume_name:/path/in/container` (named volume)
* `-v $(pwd):/app` (bind mount)
* `docker volume ls` / `docker volume inspect`

**Guided Tasks**

* Run MySQL with volume, check persistence after restart.
* Bind mount a local file → edit on host → see inside container.

**Self-Practice Tasks**

* **Easy:** Run container writing logs to a volume, check persistence.
* **Medium:** Run WordPress + MySQL with volumes, restart → site persists.
* **Hard:** Build custom app container writing to `/data`, bind mount host dir, edit host files and see reflected.

---

## 🔹 Week 4 – Networking & Compose

**Concepts**

* Containers are isolated → networks let them talk.
* Bridge network (default), custom bridge = better DNS resolution.
* Docker Compose = Infrastructure as Code for containers.

**Syntax you must know**

* `docker network create mynet`
* `docker run --network=mynet ...`
* `docker-compose up` / `docker-compose down`

**Guided Tasks**

* Create custom network, run MySQL + Adminer, connect via container name.
* Define same in `docker-compose.yml`.

**Self-Practice Tasks**

* **Easy:** Write Compose for Nginx + static HTML.
* **Medium:** Write Compose for Python app + Redis (cache).
* **Hard:** Write Compose for Node.js app + MongoDB, with persistent data volume.

---

# ✅ Stage 1 Milestone (End of Week 4)

* You can explain **what** Dockerfiles, volumes, networks, compose are, and **why** they exist.
* You can build, run, debug containers/apps intuitively.
* You’ve done easy → hard self-practice tasks.

👉 At that point, you’ll be ready to step into **Terraform + Ansible (Stage 2)**.
