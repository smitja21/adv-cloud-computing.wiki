# Lab 11.1: Deploying a Flask Application as Microservices

## Part 1 – Provision Your AWS Node

## Task 1: Confirm your Learner Lab credentials are active

<img width="800" height="144" alt="image" src="https://github.com/user-attachments/assets/513f1140-5cc0-4bda-a930-66d118547b5f" />

## Task 2: Create the key pair and apply the Terraform configuration

<img width="636" height="305" alt="image" src="https://github.com/user-attachments/assets/4828f115-a036-4098-97b2-f268c3bedef5" />

<img width="565" height="335" alt="image" src="https://github.com/user-attachments/assets/c27281cf-4cef-4307-ac11-97f5fc281e56" />

<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/4e05e830-727f-4e7e-94ad-375d7d6bc9bf" />

<img width="944" height="463" alt="image" src="https://github.com/user-attachments/assets/152d65b1-bd7d-4d46-a4b8-050d835e67c3" />

```
app_url = "http://98.92.8.253:30080"
node_private_ip = "172.31.39.207"
node_public_ip = "98.92.8.253"
```

## Task 3: Connect to the node

<img width="492" height="387" alt="image" src="https://github.com/user-attachments/assets/074cad73-1bea-4f89-9b82-b608bb7e4598" />

## Task 4: Install Docker and MicroK8s

<img width="953" height="137" alt="image" src="https://github.com/user-attachments/assets/184ed4f7-964f-4391-8892-3279b1d2317c" />

<img width="791" height="353" alt="image" src="https://github.com/user-attachments/assets/5a5393c4-e15d-4f62-b610-cdf73225dd9e" />

## Task 5: Enable DNS and the image registry

<img width="616" height="449" alt="image" src="https://github.com/user-attachments/assets/3b48ac3b-052a-45ba-9041-6e8c9ff16a58" />

```
microk8s enable dns
microk8s enable registry
microk8s status --wait-ready
```


<img width="903" height="536" alt="image" src="https://github.com/user-attachments/assets/bb45ea3b-9699-4daf-aef2-d9812b2b87d1" />

SCP'd the code on app machine 

<img width="276" height="59" alt="image" src="https://github.com/user-attachments/assets/d0284bf3-2745-4e7b-8acf-ef68e931673b" />

## Task 6: Build and push all three services

<img width="735" height="420" alt="image" src="https://github.com/user-attachments/assets/f5f0fbaf-ab33-4f2c-85d6-6894766d8121" />

<img width="593" height="464" alt="image" src="https://github.com/user-attachments/assets/2ab9ba7d-30fc-4f4a-8fd2-a0557122cfc9" />

## Task 7: Confirm the registry holds all three

<img width="566" height="48" alt="image" src="https://github.com/user-attachments/assets/c41a94fc-52d4-4e64-a275-99f176310d6f" />

## Task 8: Apply all four manifests

<img width="545" height="457" alt="image" src="https://github.com/user-attachments/assets/abef1c12-a3fb-412a-a7d1-357063ef5ccf" />

## Task 9: Inspect what you created

<img width="433" height="249" alt="image" src="https://github.com/user-attachments/assets/e2b1abc0-5283-45a5-ba6e-c2845ae6b6e1" />

## Task 10: Verify cluster DNS is doing its job

<img width="702" height="84" alt="image" src="https://github.com/user-attachments/assets/487c1c6c-7fda-49e7-a55a-e9f3c5897e68" />

## Task 11: Open the application

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/c6da1e8e-986d-467b-9e20-16445c730853" />

## Task 12: Scale only the catalog service

<img width="678" height="284" alt="image" src="https://github.com/user-attachments/assets/5e2f3f09-bf06-4bae-97a1-142308a92624" />

## Task 13: Count which catalog Pods answered

```
for i in $(seq 1 30); do
  microk8s kubectl exec "$POD" -- \
    python -c "import requests; print(requests.get('http://catalog:5000/products').json()['served_by'])"
done | sort | uniq -c
```

<img width="551" height="150" alt="image" src="https://github.com/user-attachments/assets/776f3641-bb16-4bd9-a8d1-7a4adc1ceb7e" />

## Task 14: Scale back down

<img width="525" height="50" alt="image" src="https://github.com/user-attachments/assets/93f9b59e-0c0c-47c1-a01a-7dcfa422e6c8" />

## Task 15: Change the catalog, and only the catalog

<img width="459" height="316" alt="image" src="https://github.com/user-attachments/assets/19857ec9-62f2-4b00-bde8-b0be2319ae3b" />

Added 5th product

<img width="949" height="418" alt="image" src="https://github.com/user-attachments/assets/7ff49fc8-719f-4fa6-9fc5-f3b3b94b3e24" />

<img width="695" height="134" alt="image" src="https://github.com/user-attachments/assets/679ab4bd-7070-4a14-bdec-89a686b72eac" />

## Task 16: Confirm nothing else restarted

<img width="392" height="119" alt="image" src="https://github.com/user-attachments/assets/1ea3d373-aba9-4e0a-8dbf-728190ea74d1" />

## Task 17: Experiment A — kill the catalog service

<img width="521" height="122" alt="image" src="https://github.com/user-attachments/assets/e7b92c55-6fd8-4c0d-8f94-e1cc2cdaab4c" />

## Task 18: Experiment B — bring it back

<img width="541" height="43" alt="image" src="https://github.com/user-attachments/assets/ec8db488-b9ea-4778-aa1d-db690757d627" />

## Task 19: Experiment C — kill the datastore, not the service

<img width="532" height="100" alt="image" src="https://github.com/user-attachments/assets/9c2a4b9e-bbfe-4145-8b16-6420eddc1196" />

## Task 20: Experiment D — restore, and confirm what was lost

<img width="561" height="44" alt="image" src="https://github.com/user-attachments/assets/0dbd6977-95a2-4a7c-80ed-b0a31a19c63b" />

## Task 21: Remove the Kubernetes resources

<img width="582" height="384" alt="image" src="https://github.com/user-attachments/assets/459534e3-7830-431e-8e1e-968e0e5b5f43" />

## Task 22: Destroy the AWS node

<img width="1101" height="506" alt="image" src="https://github.com/user-attachments/assets/ec108cb3-3e31-4dca-bd71-7a57ea09c80b" />

<img width="736" height="575" alt="image" src="https://github.com/user-attachments/assets/141e3579-572b-4245-a701-30e599f63033" />

<img width="580" height="66" alt="image" src="https://github.com/user-attachments/assets/3a056e02-8227-4a7f-aa70-8d20e3803a8c" />
## Reflection

**1. The frontend connects to `http://catalog:5000` and never to an IP address. Explain the full chain: what publishes that name, what it resolves to, and why the answer stays valid when every catalog Pod is deleted and replaced.**

The `catalog` Kubernetes Service publishes the name in cluster DNS (CoreDNS). The name resolves to the Service's stable ClusterIP, not a Pod IP. The Service uses its label selector to forward traffic to whichever healthy Pods match. When Pods are replaced, they get new IPs, but the Service's endpoints update automatically and the ClusterIP never changes, so the name still works.

**2. In Part 6 you scaled the catalog to five replicas while everything else stayed at two. State one concrete benefit of this that Lab 9.1's single-image deployment could not have delivered.**

Only the busy part gets more resources. In Lab 9.1 you would have to scale the whole app (frontend, orders and all) just to handle more catalog traffic, which wastes CPU and memory.

**3. In Part 7 the AGE column showed only catalog Pods were replaced. Why does this matter more as an application and the team maintaining it grow larger?**

Each team can deploy its own service on its own schedule without redeploying or risking the others. A bad release only affects one service, and rollbacks are smaller. With many teams, this avoids everyone waiting on one big coordinated release.

**4. Experiments A and C both removed a component, but the page reported them differently. Explain the difference, and why accurate reporting depended on the order service's Redis timeout settings.**

- **A:** the catalog service itself was gone, so the page said the catalog was unreachable and disabled the order form.
- **C:** the order service was still healthy, only Redis was gone. It answered fast with HTTP 200 and `store_available: false`, so the page said "order service healthy, datastore unreachable".

This only works because the Redis client fails fast (1s connect/socket timeout, no retries). If it had retried with backoff, the order service would take longer than the frontend's 3s timeout, and the page would wrongly report the order service as down.

**5. Service addresses are injected as environment variables rather than written into the images. Describe a concrete situation where this saves you a rebuild.**

If you rename the catalog Service (e.g. to `catalog-v2`) or move Redis to a managed database, you just change `CATALOG_URL` or `REDIS_HOST` in the manifest and re-apply. The same image works in dev, test and prod with different values.

**6. Why are catalog, orders and redis all ClusterIP while only frontend is NodePort? Give one security reason and one architectural reason.**

- **Security:** backend services and the database aren't exposed outside the cluster, so users can't call them or hit Redis directly. Smaller attack surface.
- **Architectural:** the frontend is the single entry point. Backends are internal details that can change without affecting users.

**7. The order service validates products by calling the catalog over HTTP. List two failure modes this introduces that a simple function call in a monolith would not have, and state how the supplied code handles each.**

- **Catalog is down or unreachable:** caught as `requests.RequestException`, returns `503 catalog service unavailable`.
- **Catalog is slow or hangs:** `timeout=3` on the request stops it holding workers open forever. A timeout also returns 503.
- (Also: the catalog returns an error code. A 404 returns "no product", anything else non-200 returns `502`.)

**8. After Experiment D your orders had vanished. What property of the Redis Deployment caused this, and what would you change?**

Redis had no persistent volume, so the data only lived in the container's memory and was lost when the Pod was deleted. I would run Redis as a StatefulSet with a PersistentVolumeClaim (and turn on Redis persistence such as AOF/RDB).

## Discussion

**This application needs three processes healthy to render one page, where Lab 9.1 needed one. What did that complexity buy, and at what size of system does the trade start to pay off? Would you build a four-person startup's first product this way?**

It bought independent scaling, independent deploys, and partial failure instead of total failure. It pays off when there are several teams or parts with very different load. For a four-person startup, no. A monolith is faster to build and simpler to run. Split it later when needed.

**Each service owns its own data here: the catalog holds products, Redis holds orders, and neither reaches into the other. What would go wrong if two services shared one database, and why is that considered an anti-pattern despite being easier?**

A schema change by one service could break the other, so they can't be deployed independently. One service's heavy queries also slow down the other, and the database becomes a single point of failure. It's an anti-pattern because it brings back monolith coupling while keeping microservice complexity.

**You observed graceful degradation when the catalog died. Which parts of that behaviour came from Kubernetes, and which came from how the application code was written? What does that tell you about what an orchestrator can and cannot give you for free?**

- **Kubernetes:** restarting and rescheduling Pods, Service routing, stable DNS, and automatic recovery when the catalog came back.
- **Application code:** timeouts, try/except blocks, returning 503s, and the page showing a clear message while still listing orders.

An orchestrator keeps things running and connected, but it can't make your app handle failures well. That has to be designed into the code.

**Every service-to-service call in this lab is unauthenticated: any Pod in the cluster could call the order service and place orders. Research NetworkPolicy briefly and suggest what you would restrict first, and why that problem barely existed in the monolith.**

First, lock down Redis so only order Pods can reach it on port 6379. Next, only allow the frontend to call orders, and only frontend and orders to call the catalog. The monolith barely had this problem because its components talked through in-process function calls, not over a network other Pods could reach.