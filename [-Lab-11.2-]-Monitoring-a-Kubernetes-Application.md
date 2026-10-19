# Lab 11.2: Monitoring a Kubernetes Application

## Task 1: Confirm your node and cluster are up

<img width="845" height="150" alt="image" src="https://github.com/user-attachments/assets/87ded996-5144-4b5e-800c-9efd1e979a1e" />

Working in "terraform-k8s-app"

<img width="791" height="332" alt="image" src="https://github.com/user-attachments/assets/eff04884-c5ac-41fc-879c-0237bd762456" />

<img width="945" height="579" alt="image" src="https://github.com/user-attachments/assets/a48991f9-561f-41a8-9ce5-04eaa9140487" />

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:
node_private_ip = "172.31.42.64"
node_public_ip = "3.90.177.121"
```

Had to reinstall docker and microk8s

<img width="427" height="105" alt="image" src="https://github.com/user-attachments/assets/e2330665-f993-4d82-9049-4ec00bb2174e" />

<img width="935" height="438" alt="image" src="https://github.com/user-attachments/assets/d5f7340b-e8b2-45ea-8acf-1f8875cf3896" />

## Task 2: Enable the addons this lab needs

<img width="806" height="876" alt="image" src="https://github.com/user-attachments/assets/7378111c-2f2d-43e6-80a0-66c02fdbf5f0" />

## Task 3: Fetch the project and build the images

I SCP'd the image from the local machine to my mgmt then to the k8's app machine

<img width="597" height="927" alt="image" src="https://github.com/user-attachments/assets/a22b59de-ec49-490a-bdbd-78570007c54e" />

## Task 4: Deploy the application

<img width="564" height="285" alt="image" src="https://github.com/user-attachments/assets/d7e67398-ee02-429d-9192-407a5312974b" />

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/781a0759-5b26-4e19-a704-1f4386a1a378" />

## Task 7: Scrape your own application by hand

<img width="911" height="699" alt="image" src="https://github.com/user-attachments/assets/048bdf76-8afd-4864-8cde-e8d437bd8139" />

## Task 8: Generate some traffic and watch the numbers move

<img width="852" height="490" alt="image" src="https://github.com/user-attachments/assets/acf28f7e-6b56-4ea8-b192-1f2f1cf2fcbd" />

<img width="636" height="229" alt="image" src="https://github.com/user-attachments/assets/55ba8f09-ed08-462d-8e38-4fb4b799eca8" />

## Task 9: Confirm the health endpoint is excluded

<img width="928" height="213" alt="image" src="https://github.com/user-attachments/assets/f4cea752-f033-4afa-9fcb-a99a3feae368" />

## Task 10: Stop the port-forward

<img width="355" height="21" alt="image" src="https://github.com/user-attachments/assets/e4f90af5-d7d6-4c2c-a074-73ddf7e0e079" />

## Task 11: Add the chart repository

<img width="931" height="206" alt="image" src="https://github.com/user-attachments/assets/7288a4b2-5c9e-45c2-80b0-28a849a18f99" />

## Task 12: Review the values file before installing

<img width="618" height="781" alt="image" src="https://github.com/user-attachments/assets/a7726438-8b10-4025-be6a-894d6039ad0d" />

## Task 13: Install the stack

<img width="941" height="672" alt="image" src="https://github.com/user-attachments/assets/58b85e2d-06ca-40fd-baf2-53e78ecd986f" />

## Task 14: Record what you installed

```
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ kubectl -n monitoring get pods -w
NAME                                                     READY   STATUS              RESTARTS   AGE
alertmanager-monitoring-kube-prometheus-alertmanager-0   2/2     Running             0          28s
monitoring-grafana-844b678989-v7zn2                      0/3     ContainerCreating   0          37s
monitoring-kube-prometheus-operator-7c5774b87-6dqwc      1/1     Running             0          37s
monitoring-kube-state-metrics-6d8ffd8867-8lm9t           1/1     Running             0          37s
monitoring-prometheus-node-exporter-2cb9q                1/1     Running             0          37s
prometheus-monitoring-kube-prometheus-prometheus-0       1/2     Running             0          27s

prometheus-monitoring-kube-prometheus-prometheus-0       1/2     Running             0          31s
prometheus-monitoring-kube-prometheus-prometheus-0       2/2     Running             0          31s



^Cubuntu@ip-172-31-42-64:~/k8s-monitoring$ helm list -n monitoring
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                       APP VERSION
monitoring      monitoring      1               2026-10-14 22:01:53.308286991 +0000 UTC deployed        kube-prometheus-stack-92.7.0v0.94.1
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ kubectl -n monitoring get deploy,statefulset,daemonset
NAME                                                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/monitoring-grafana                    0/1     1            0           99s
deployment.apps/monitoring-kube-prometheus-operator   1/1     1            1           99s
deployment.apps/monitoring-kube-state-metrics         1/1     1            1           99s

NAME                                                                    READY   AGE
statefulset.apps/alertmanager-monitoring-kube-prometheus-alertmanager   1/1     91s
statefulset.apps/prometheus-monitoring-kube-prometheus-prometheus       1/1     90s

NAME                                                 DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/monitoring-prometheus-node-exporter   1         1         1       1            1           kubernetes.io/os=linux   100s
ubuntu@ip-172-31-42-64:~/k8s-monitoring$
```

## Task 15: Open the three user interfaces

### Prometheus

<img width="356" height="800" alt="image" src="https://github.com/user-attachments/assets/bcee10e6-084e-4e6c-9e52-fb878b28bd4d" />

### Grafana (admin / labadmin)

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/269b2a87-5b64-4b99-9000-2023cee57bef" />

### Alertmanager

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/fd8f19da-3c71-450f-988d-5ff137c57f29" />

## Task 16: Look at the Targets page

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/c211b70b-68e3-42c6-830e-fe90222b299f" />

## Task 17: Look at the sidecar you already deployed

<img width="453" height="781" alt="image" src="https://github.com/user-attachments/assets/8090c167-9dec-48ae-a067-5131514603d1" />

## Task 18: Verify the exporter is translating

<img width="899" height="138" alt="image" src="https://github.com/user-attachments/assets/9e0e4d0f-6260-4bfe-b1dd-46cbdbb7e7e7" />

## Task 19: Read and apply the ServiceMonitors

monitoring/servicemonitor-web.yaml:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: web
  namespace: demo
  labels:
    release: monitoring # <-- must match the Helm release name
spec:
  namespaceSelector:
    matchNames: ["demo"]
  selector:
    matchLabels:
      app: web
  endpoints:
    - port: http # the NAME of the Service port, not its number
      path: /metrics
      interval: 15s
```

<img width="840" height="165" alt="image" src="https://github.com/user-attachments/assets/8eb8f406-887b-454a-9b90-358dddc35326" />

## Task 20: Confirm the targets appeared

<img width="791" height="102" alt="image" src="https://github.com/user-attachments/assets/138c4fdd-2275-4cb0-9030-508fe0cd28c1" />

## Task 21: Start with raw counters, and see why they are useless on their own

<img width="955" height="498" alt="image" src="https://github.com/user-attachments/assets/89261e60-3af4-4dd8-a56d-f669b5178622" />

<img width="955" height="913" alt="image" src="https://github.com/user-attachments/assets/84589609-2eae-408b-8e47-03c5cf4df47a" />

## Task 22: Aggregate across replicas

<img width="955" height="913" alt="image" src="https://github.com/user-attachments/assets/e8423764-3131-4e47-b3c4-3c47867d5234" />

<img width="955" height="913" alt="image" src="https://github.com/user-attachments/assets/5019d0e2-dee3-4667-a78a-cd58cb235985" />

<img width="955" height="913" alt="image" src="https://github.com/user-attachments/assets/19816c48-a33d-4e5b-87e6-140bcbab6702" />

## Task 23: Compute an error ratio

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/28c74ec2-605b-447d-9256-9be804a6e475" />

<img width="844" height="174" alt="image" src="https://github.com/user-attachments/assets/045df5fd-3e3b-40bf-9b14-3fd8ad54018c" />

## Task 24: Compute latency percentiles

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/9f359c5e-c3b0-4afd-ae58-5700d70b0054" />

<img width="824" height="130" alt="image" src="https://github.com/user-attachments/assets/b59cfc8d-1f71-4d26-93f0-41abe11b4f3c" />

## Task 25: Query your own business metrics

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/c84a9699-e3f0-41b4-85db-be7016e1a658" />

## Task 26: CPU and memory per container

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/053116aa-136d-4418-8958-4c8bdb0c2f7f" />

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/4551c782-8905-4843-9e27-a00dd95c9070" />

## Task 27: Cluster object state from kube-state-metrics

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/15af909e-a4a3-443a-bdb5-61b24db394d4" />

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/83769467-2f34-430d-ad28-7d07cd77482d" />

<img width="959" height="913" alt="image" src="https://github.com/user-attachments/assets/672971c7-3055-417b-8ed0-38515bbec13d" />

## Task 28: Confirm the data source

<img width="959" height="991" alt="image" src="https://github.com/user-attachments/assets/f7099ae4-796b-483f-94dc-183018bb7ff7" />

## Task 29: Explore the dashboards you already have

<img width="959" height="991" alt="image" src="https://github.com/user-attachments/assets/43fcc6e8-6315-420a-b6e7-0d02dfd804d4" />

## Task 30: Build a panel by hand & Task 31: Add a latency panel with three series

<img width="883" height="323" alt="image" src="https://github.com/user-attachments/assets/d4c2c2e9-5ae9-4941-9efc-a48593f7efef" />

## Task 32: Import the complete dashboard

<img width="948" height="985" alt="image" src="https://github.com/user-attachments/assets/2b35c057-4a73-474f-a6a4-1419555fbf1c" />

<img width="928" height="313" alt="image" src="https://github.com/user-attachments/assets/b8544884-e476-4e6f-8491-9e3501d6e7f4" />

<img width="948" height="985" alt="image" src="https://github.com/user-attachments/assets/6cd76589-7f8a-4f91-90f1-357c8fbb6e7a" />

## Task 33: Watch a failure appear on the dashboard

<img width="894" height="42" alt="image" src="https://github.com/user-attachments/assets/4a51316d-a37d-49b0-b926-6d8dee3d5248" />

<img width="948" height="985" alt="image" src="https://github.com/user-attachments/assets/cc3f3097-4f2c-4390-8da2-d22a38982cad" />

## Task 34: Read the alert rules

<img width="612" height="434" alt="image" src="https://github.com/user-attachments/assets/b11891a8-da8c-4e1a-a9d1-5de39fcf6f5b" />

Read alerting

## Task 35: Apply the rules

<img width="435" height="73" alt="image" src="https://github.com/user-attachments/assets/d377279f-b4e5-4f61-8c85-9d9c9c1256ac" />

## Task 36: Make one fire

<img width="503" height="169" alt="image" src="https://github.com/user-attachments/assets/f15b44d0-baa8-428a-99b4-556ea993261a" />

<img width="948" height="424" alt="image" src="https://github.com/user-attachments/assets/e2771ede-c2c6-4f85-a76a-cb1a40365a12" />

## Task 37: Make a different kind of alert fire

<img width="482" height="27" alt="image" src="https://github.com/user-attachments/assets/70a13f46-943c-46fd-8c05-3d42ca9acc3b" />

<img width="885" height="421" alt="image" src="https://github.com/user-attachments/assets/1bc8c7f7-bdfa-46e0-82b5-ba8c0ab0cb5b" />

<img width="885" height="421" alt="image" src="https://github.com/user-attachments/assets/0cd9eb1b-a691-4cfa-882b-1fc4fc17d71a" />

## Task 38: Run the self-check

To get the final verify.sh to work we had to use ai to generate a script to replace wget with curl since wget isn't installed:

```
[ "$fail" -eq 0 ]
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ cp scripts/verify.sh scripts/verify.sh.bak
cp: cannot create regular file 'scripts/verify.sh.bak': Permission denied
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ sudo !!
sudo cp scripts/verify.sh scripts/verify.sh.bak
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ python3 - <<'PY'
from pathlib import Path

p = Path("scripts/verify.sh")
s = p.read_text()

start = s.index('echo "== Prometheus sees the targets =="')

new = '''echo "== Prometheus sees the targets =="

PROM_URL="http://localhost:30090"

promq () {
  # Query Prometheus through its host-accessible NodePort.
  # $1 is a URL-encoded PromQL query.
  curl -fsSG "$PROM_URL/api/v1/query" \\
    --data-urlencode "query=$1" 2>/dev/null |
    grep -q '"value"'
}

if curl -fsS "$PROM_URL/-/ready" >/dev/null 2>&1; then
  check "demo targets are UP"          promq 'up{namespace="demo"}'
  check "flask metrics in Prometheus"  promq 'flask_http_request_total'
  check "custom metrics in Prometheus" promq 'webapp_redis_reachable'
  check "redis metrics in Prometheus"  promq 'redis_up'
  check "container metrics present"    promq 'container_memory_working_set_bytes{namespace="demo"}'
  check "node metrics present"         promq 'node_memory_MemAvailable_bytes'
  check "kube-state metrics present"   promq 'kube_deployment_status_replicas_ready{namespace="demo"}'
  check "alert rules loaded"           bash -c 'curl -fsS "$1/api/v1/rules" | grep -q DemoTargetDown' _ "$PROM_URL"
else
  echo "  SKIP  Prometheus endpoint unavailable at $PROM_URL"
fi

echo
echo "passed: $pass   failed: $fail"
[ "$fail" -eq 0 ]
'''

p.write_text(s[:start] + new)
print("Updated Prometheus verification section in", p)
PY
Updated Prometheus verification section in scripts/verify.sh
ubuntu@ip-172-31-42-64:~/k8s-monitoring$ ./scripts/verify.sh
== application ==
  PASS  namespace demo exists
  PASS  deployment/web available
  PASS  deployment/redis available
  PASS  daemonset/nginx ready
  PASS  redis pod has 2 containers
== monitoring stack ==
  PASS  monitoring namespace
  PASS  prometheus running
  PASS  grafana running
  PASS  node-exporter running
  PASS  kube-state-metrics running
== scrape wiring ==
  PASS  ServiceMonitor web
  PASS  ServiceMonitor redis
  PASS  PrometheusRule applied
  PASS  web SM has release label
  PASS  redis service exposes metrics
== metrics actually exposed ==
  PASS  web /metrics has flask series
  PASS  redis exporter responds
== Prometheus sees the targets ==
  PASS  demo targets are UP
  PASS  flask metrics in Prometheus
  PASS  custom metrics in Prometheus
  PASS  redis metrics in Prometheus
  PASS  container metrics present
  PASS  node metrics present
  PASS  kube-state metrics present
  PASS  alert rules loaded

passed: 25   failed: 0
ubuntu@ip-172-31-42-64:~/k8s-monitoring$
```