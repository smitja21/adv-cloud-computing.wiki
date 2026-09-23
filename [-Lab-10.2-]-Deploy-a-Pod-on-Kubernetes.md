# Lab 10.2: Lab 10.2: A Multi-Tier Application on Kubernetes

## Task 1: Confirm your Learner Lab credentials are active

<img width="775" height="143" alt="image" src="https://github.com/user-attachments/assets/7833a5f4-9987-4891-bf22-66a30f206d82" />

## Task 2: Write the Terraform configuration

<img width="605" height="358" alt="image" src="https://github.com/user-attachments/assets/13390cd2-abf8-4074-8a6b-f335747c9594" />

<img width="921" height="231" alt="image" src="https://github.com/user-attachments/assets/965388f7-2751-490e-aca6-29449b8901e3" />

main.tf:

```
data "aws_ssm_parameter" "ubuntu_ami" {
  name = "/aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }

  filter {
    name   = "availability-zone"
    values = ["us-east-1a"]
  }
}

resource "aws_key_pair" "k8s_app" {
  key_name   = "smitja21-k8s-app-key"
  public_key = file("k8s-app-key.pub")
}

resource "aws_security_group" "k8s_app" {
  name   = "smitja21-k8s-app-sg"
  vpc_id = data.aws_vpc.default.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Kubernetes NodePort range"
    from_port   = 30000
    to_port     = 32767
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "k8s_node" {
  ami                    = data.aws_ssm_parameter.ubuntu_ami.value
  instance_type          = "t3.medium"
  subnet_id              = data.aws_subnets.default.ids[0]
  key_name               = aws_key_pair.k8s_app.key_name
  vpc_security_group_ids = [aws_security_group.k8s_app.id]

  root_block_device {
    volume_size = 30
  }

  tags = {
    Name = "smitja21-k8s-app-node"
  }
}

output "node_public_ip" {
  value = aws_instance.k8s_node.public_ip
}

output "node_private_ip" {
  value = aws_instance.k8s_node.private_ip
}
```

<img width="954" height="468" alt="image" src="https://github.com/user-attachments/assets/efcdd107-b46c-4b89-8f87-325105422ed4" />

## Task 3: Apply and connect

<img width="761" height="349" alt="image" src="https://github.com/user-attachments/assets/b8786b93-a325-4177-a0ea-0d6640042c51" />

<img width="752" height="433" alt="image" src="https://github.com/user-attachments/assets/e0e256f8-6237-4f09-a4b2-37ea69d2e673" />

```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:

node_private_ip = "172.31.39.114"
node_public_ip = "54.224.44.184"

<img width="443" height="439" alt="image" src="https://github.com/user-attachments/assets/f898dd4c-aee9-4f61-877b-c4fc786fdb84" />
```

## Task 4: Install Docker and MicroK8s

<img width="425" height="161" alt="image" src="https://github.com/user-attachments/assets/703da24b-9a80-4eb2-84c1-80b360050358" />

<img width="649" height="236" alt="image" src="https://github.com/user-attachments/assets/d33ab180-9b29-4171-9fb0-833329eb8734" />

## Task 5: Enable the addons this lab needs

<img width="916" height="680" alt="image" src="https://github.com/user-attachments/assets/4d21b813-dd3b-4176-8e12-1af60b6306db" />

## Task 6: Create the build context

<img width="495" height="51" alt="image" src="https://github.com/user-attachments/assets/363ef9a4-53c2-4219-aabf-b83f74f969e9" />

## Task 7: Write app.py

```
import os
import socket

from flask import Flask, render_template
from redis import Redis
from redis.exceptions import RedisError

from app_secrets import secret, SecretNotFoundError


app = Flask(__name__)

# The hostname 'redis' is resolved by cluster DNS to the Redis
# Service's ClusterIP. It is NOT a Pod IP and never changes.
REDIS_HOST = os.environ.get("REDIS_HOST", "redis")

redis = Redis(
    host=REDIS_HOST,
    port=6379,
    socket_connect_timeout=2,
)

# The Pod name, courtesy of Kubernetes setting the container hostname.
container_id = socket.gethostname()


def get_db_password():
    """Prefer the mounted secret file; fall back to the env var."""
    try:
        return secret("db_password")
    except SecretNotFoundError:
        return os.environ.get("DB_PASSWORD", "NOT SET")


@app.route("/")
def home():
    try:
        num_requests = redis.incr("num_requests")
        redis_ok = True
    except RedisError:
        num_requests = 0
        redis_ok = False

    return render_template(
        "home.html",
        container_id=container_id,
        num_requests=num_requests,
        db_password=get_db_password(),
        redis_ok=redis_ok,
    )


@app.route("/healthz")
def healthz():
    """Liveness/readiness endpoint. Deliberately does NOT touch Redis."""
    return "ok", 200


if __name__ == "__main__":
    # Local development only. In the cluster, gunicorn runs the app.
    app.run(host="0.0.0.0", port=5000)
```

<img width="953" height="480" alt="image" src="https://github.com/user-attachments/assets/b74cdb31-e01d-4403-9e51-fa61339360b6" />

## Task 8: Write app_secrets.py

<img width="1204" height="772" alt="image" src="https://github.com/user-attachments/assets/c361195f-68e0-44e1-a8e6-fe9516779e0d" />

## Task 9: Write wsgi.py

<img width="927" height="84" alt="image" src="https://github.com/user-attachments/assets/f3a88b63-8602-4a47-9e8c-6c67673ed0b9" />

## Task 10: Write requirements.txt

<img width="615" height="72" alt="image" src="https://github.com/user-attachments/assets/d3c69f5b-a41f-4ba6-87c7-ad65b8385aea" />

## Task 11: Write templates/home.html

<img width="710" height="887" alt="image" src="https://github.com/user-attachments/assets/6835aaaf-9e2f-435b-af5e-6bb3d916ead6" />

## Task 12: Write deployment/nginx.conf

<img width="747" height="248" alt="image" src="https://github.com/user-attachments/assets/4f8e1baf-c3ce-4d07-a774-cf507c382b37" />

## Task 13: Write deployment/Dockerfile.nginx


## Task 14: Write deployment/Dockerfile.web

<img width="653" height="272" alt="image" src="https://github.com/user-attachments/assets/eb1bd50f-e69f-4eb0-bec1-1d6ca7f0ad80" />

## Task 15: Build both images

<img width="826" height="405" alt="image" src="https://github.com/user-attachments/assets/30c2337a-2b63-41a4-9da6-5affbfc5f839" />

<img width="943" height="463" alt="image" src="https://github.com/user-attachments/assets/d58239e2-943e-46f1-a566-d226648a2e49" />

<img width="557" height="58" alt="image" src="https://github.com/user-attachments/assets/355cc4b0-e423-4967-9ca6-4acbc79a0b27" />

## Task 16: Push both images to the MicroK8s registry

<img width="664" height="332" alt="image" src="https://github.com/user-attachments/assets/e869daf7-b8fb-4889-b8a0-598027b64381" />

## Task 17: Create the secret value and secret.yaml

<img width="455" height="43" alt="image" src="https://github.com/user-attachments/assets/f57eef75-9281-4e8f-be46-5fd47f6dc26d" />

<img width="565" height="48" alt="image" src="https://github.com/user-attachments/assets/054f21f5-e5b6-4cec-8188-42de66efeeb8" />

## Task 18: Write redis-deployment.yaml

<img width="610" height="112" alt="image" src="https://github.com/user-attachments/assets/5cdb44cf-a952-4e2b-9ae5-4708354f28d4" />

<img width="659" height="427" alt="image" src="https://github.com/user-attachments/assets/973bf2f1-55c8-4f95-a934-cbff8ddbada8" />

## Task 19: Write web-deployment.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: localhost:32000/flask-demo-web:v1
          ports:
            - containerPort: 5000
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-password
                  key: db_password
          volumeMounts:
            - name: db-password
              mountPath: /run/secrets/db_password
              subPath: db_password
              readOnly: true
          readinessProbe:
            httpGet:
              path: /healthz
              port: 5000
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 20
      volumes:
        - name: db-password
          secret:
            secretName: db-password
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
```

<img width="948" height="473" alt="image" src="https://github.com/user-attachments/assets/373674be-8835-4be8-98b2-3749a36882f6" />

## Task 20: Write nginx-deployment.yaml

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: localhost:32000/flask-demo-nginx:v1
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 80
      nodePort: 30080
```

<img width="653" height="436" alt="image" src="https://github.com/user-attachments/assets/6385d6da-6216-46f1-b9a1-f77fc7ff3544" />

## Task 21: Apply the manifests in dependency order

<img width="486" height="139" alt="image" src="https://github.com/user-attachments/assets/31111b9b-95cd-441c-a8c8-348b7257ca9b" />

## Task 22: Watch everything come up

<img width="801" height="375" alt="image" src="https://github.com/user-attachments/assets/9b59db20-5867-44e8-9a99-82a3ce4136ba" />

## Task 23: Confirm the Secret arrived, both ways

<img width="943" height="317" alt="image" src="https://github.com/user-attachments/assets/fac78a0e-790d-427a-948f-8dc78236e660" />

## Task 24: Confirm cluster DNS resolves the Service names

<img width="506" height="85" alt="image" src="https://github.com/user-attachments/assets/b4b8646b-e0ac-4b78-b2e8-5e86b20d3aaf" />

## Task 25: Access the application

<img width="352" height="39" alt="image" src="https://github.com/user-attachments/assets/3e54dd07-523c-4829-a30e-d78757981f70" />

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/9ca243dd-634c-4cad-a139-76353cc1a2ac" />

## Task 26: Scale the web tier

<img width="629" height="196" alt="image" src="https://github.com/user-attachments/assets/6ad9c53d-97be-45ad-b24e-41a0832dc4ee" />

## Task 27: Drive some load and count which pods answered

<img width="370" height="113" alt="image" src="https://github.com/user-attachments/assets/21f282d0-0d5d-46da-8a54-602ecc24bb5c" />

## Task 28: Scale back down

<img width="513" height="49" alt="image" src="https://github.com/user-attachments/assets/5ca0d52f-1100-43b7-90ed-743c9a81c5db" />

## Task 29: Remove the Kubernetes resources

<img width="686" height="379" alt="image" src="https://github.com/user-attachments/assets/1fd602cf-3d84-44f1-9a1c-588159d5c86a" />

## Task 30: Destroy the AWS node

<img width="458" height="40" alt="image" src="https://github.com/user-attachments/assets/742a83db-1618-4ece-91b9-8c918f8546b8" />

<img width="658" height="478" alt="image" src="https://github.com/user-attachments/assets/bf34374f-0549-435d-af17-1168888d7cff" />

## Relfection

1. app.py connects to the hostname `redis` and never to an IP address. Explain the full chain of resolution: what publishes that name, what it resolves to, and why that answer stays valid when the Redis Pod is deleted and recreated.

The Redis Service publishes the DNS name `redis`. Kubernetes DNS resolves `redis` to the Redis Service's ClusterIP. The Service forwards traffic to the Redis Pod. The ClusterIP stays the same when the Redis Pod is deleted and recreated because the Service exists independently of the Pod.

2. Why is the web Service ClusterIP rather than NodePort? Give one security reason and one architectural reason.

Security: ClusterIP keeps the web Service internal and prevents direct external access.

Architectural: Nginx is the external entry point, while the web Service provides internal access and load balancing between Flask Pods.

3. The Secret is exposed to the container as both an environment variable and a mounted file. Describe a concrete situation in which the file behaves better than the variable.

A mounted file is better when the application needs to detect updated Secret values. Kubernetes can update the mounted file, while an environment variable normally keeps its original value until the container is restarted.

4. What exactly would fail if selector.matchLabels in web-deployment.yaml said `app: web` but the selector on the web Service said `app: webapp`? Would the Pods run? Would Nginx return an error? Which command would identify the problem fastest?

The Pods would still run because the Deployment selector is independent of the Service selector. However, the Service would have no matching Pods, so Nginx would have no backend and would return an error such as `502 Bad Gateway`.

The fastest command is:

`microk8s kubectl get endpoints web`

5. Nginx is described as a load balancer in the original architecture diagram. Based on what you found in Part 5 and Stretch Goal 1, is that accurate? If not, what is doing the balancing, and what is Nginx genuinely contributing?

Not exactly. The Kubernetes web Service is doing the balancing between the Flask replicas. Nginx acts as the external reverse proxy and entry point, forwarding incoming HTTP requests to the web Service.

6. Contrast DaemonSet and Deployment. Why is a DaemonSet appropriate for Nginx here, and why would it be a poor choice for the Flask tier?

A DaemonSet runs one Pod on each node, so it is appropriate for Nginx when each node should have an Nginx instance.

A Deployment is better for Flask because Flask can be scaled independently by changing the number of replicas. A DaemonSet would tie the number of Flask Pods to the number of nodes.

7. The web tier scaled from 2 to 5 replicas without breaking the request counter, but the Redis tier is fixed at 1 replica. What property of the web tier makes it safe to scale, and what would have to change before Redis could be?

The web tier is stateless because the shared request-counter data is stored in Redis instead of inside the Flask Pods.

Redis would need a replication or clustering setup that maintains consistent shared state before it could safely run multiple replicas.
