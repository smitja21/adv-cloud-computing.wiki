# Lab 8.2: Docker Networking

## Task 1: Survey what already exists

<img width="412" height="505" alt="image" src="https://github.com/user-attachments/assets/da1c8af4-d195-496a-b9c2-a93ec053a56b" />

## Task 2: Launch two containers on the default bridge

<img width="340" height="71" alt="image" src="https://github.com/user-attachments/assets/7eef6dc1-5b90-439c-9f27-75ea019d00ff" />

## Task 3: Create a user-defined bridge network

<img width="372" height="43" alt="image" src="https://github.com/user-attachments/assets/76ae5c70-499f-425d-a416-66c09846d6d9" />

## Task 4: Launch two more containers on it

<img width="425" height="54" alt="image" src="https://github.com/user-attachments/assets/03bdfdb4-1738-45fc-b814-3da2e36c54d2" />

<img width="518" height="535" alt="image" src="https://github.com/user-attachments/assets/6fbb6a7c-a719-4d67-b7f6-90294fcd6735" />

## Task 5: Test the matrix predicted above

<img width="961" height="798" alt="image" src="https://github.com/user-attachments/assets/0f2d466e-268c-4986-9e70-863216122365" />

<img width="382" height="234" alt="image" src="https://github.com/user-attachments/assets/571a7783-b78e-46c3-9e7b-cf5a7447271b" />

<img width="384" height="257" alt="image" src="https://github.com/user-attachments/assets/e87513c1-121a-4429-a361-a1d01a3a4320" />

## Reflection

When testing connectivity between the containers, containers on the same Docker network were able to communicate with each other by IP address. For example, `lab8a` could ping `lab8b` on the default `bridge` network, and `lab8c` could ping `lab8d` on the `lab-net` network.

However, containers on different Docker networks could not reach each other directly. For example, `lab8a` could not ping `lab8c`, and `lab8c` could not ping `lab8b`. This is because Docker bridge networks are isolated from each other by default.

The default `bridge` network behaved differently from the user-defined `lab-net` network because Docker provides automatic container-name DNS resolution on user-defined networks. For example, `lab8c` could resolve and communicate with `lab8d` by using the name `lab8d`. The default `bridge` network does not provide the same automatic DNS-based name resolution between containers.

If I wanted the two networks to be able to reach each other while keeping them as separate networks, I would need to configure routing between the two networks. In this case, routing would need to be configured between the `172.17.0.0/16` network and the `172.18.0.0/16` network. Alternatively, if network separation was not required, I could have placed all four containers on the same user-defined bridge network when creating them.

## Task 6: Set up the build context

<img width="219" height="31" alt="image" src="https://github.com/user-attachments/assets/9231bb99-d66a-47fe-a3c8-d2d26b40b933" />

<img width="450" height="249" alt="image" src="https://github.com/user-attachments/assets/81cdef47-fe6c-4a80-878d-9e8bfe4e3394" />

I SCP'd the file onto the machine

## Task 7: Write the Dockerfile

<img width="958" height="159" alt="image" src="https://github.com/user-attachments/assets/102f6c47-2a3f-408c-bed3-6996a09dae3e" />

## Task 8: Build, run, and verify

<img width="970" height="249" alt="image" src="https://github.com/user-attachments/assets/b8048059-7f55-499c-80b9-cbd75f994549" />

<img width="556" height="41" alt="image" src="https://github.com/user-attachments/assets/07d42e9d-e83b-4cd5-b2f2-1494c6679720" />

## Task 9: Lay out the project

<img width="477" height="45" alt="image" src="https://github.com/user-attachments/assets/29ddcdc5-4e01-411b-81cb-106ac39f40a5" />

## Task 10: Write the proxy configuration

<img width="962" height="162" alt="image" src="https://github.com/user-attachments/assets/b8c8a5fc-43d1-4433-b432-ebcde5b0a6cb" />

## Task 11: Write docker-compose.yml

<img width="940" height="234" alt="image" src="https://github.com/user-attachments/assets/fc35050f-7b2c-4c87-ad0d-6818f612dabf" />

## Task 12: Bring it up and verify

<img width="962" height="380" alt="image" src="https://github.com/user-attachments/assets/c3de790c-7811-4a1b-948e-538559912b87" />

I had issues starting the Flask container because startup.sh was not executable. The Dockerfile also initially had incorrect ENTRYPOINT syntax, using ENTRYPOINT [./startup.sh] instead of ENTRYPOINT ["./startup.sh"]. Because the Flask container failed to start, Nginx could not connect to the flaskapp service, which caused the localhost:8080 connection failure.

## Reflection

### 1. Why could lab8a never reach lab8c?

`lab8a` and `lab8c` were on different Docker networks. Docker networks isolate containers, so they could not communicate using either an IP address or container name.

### 2. What does a user-defined bridge network provide?

A user-defined bridge network allows containers to communicate with each other and provides automatic DNS name resolution using container names.

### 3. Why could proxy reach flaskapp without `-p`?

`flaskapp` and `proxy` were on the same Compose network, so `proxy` could access `flaskapp:5000` directly. `-p` is only needed to make a container port accessible from the host.