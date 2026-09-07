# Lab 8.1: Docker

## Task 1: Confirm Docker is installed, and stop needing sudo for it

<img width="948" height="464" alt="image" src="https://github.com/user-attachments/assets/7c68beb0-80a7-4077-9574-7eac3261788a" />

Installed Docker

<img width="619" height="843" alt="image" src="https://github.com/user-attachments/assets/f9f4d4d4-3afd-4a75-8cbf-e686a810bba8" />

## Task 2: Run your first container

<img width="760" height="425" alt="image" src="https://github.com/user-attachments/assets/956d2a89-752f-4ed1-bd4b-325419322d8b" />

<img width="942" height="487" alt="image" src="https://github.com/user-attachments/assets/1d7a5798-0e10-42dc-9538-be4bd389204d" />

## Task 3: Compare the container’s view of the system with the host’s

Docker container: 

<img width="939" height="490" alt="image" src="https://github.com/user-attachments/assets/0b11a7e0-e30a-446e-baa7-81c8e18680d8" />

<img width="786" height="194" alt="image" src="https://github.com/user-attachments/assets/5d8a0b62-d062-4608-a0d6-9b4697546a86" />

Host: 

<img width="943" height="496" alt="image" src="https://github.com/user-attachments/assets/6bbe83f1-6475-409a-bca8-d428175c41ef" />

<img width="950" height="484" alt="image" src="https://github.com/user-attachments/assets/140da906-6074-4aaa-a54a-3f0789a57eae" />

## Task 4: Exit, then inspect the stopped container

<img width="835" height="103" alt="image" src="https://github.com/user-attachments/assets/d9971be6-ddb0-41b8-a69e-816f8b76d41f" />

## Task 5: Look inside the container’s metadata

<img width="964" height="961" alt="image" src="https://github.com/user-attachments/assets/4c7f98bf-4169-4fe8-835b-9de6b196624c" />

<img width="728" height="60" alt="image" src="https://github.com/user-attachments/assets/eb3ad687-94eb-4627-94c0-5839afaac6d0" />

## Task 6: Restart and reattach

<img width="755" height="123" alt="image" src="https://github.com/user-attachments/assets/bec7aafc-8df7-446f-af56-8b9ab8b0676d" />

## Task 7: Create a build context

<img width="374" height="63" alt="image" src="https://github.com/user-attachments/assets/8cfef5e3-9ab0-470d-a578-dfaefe9b611c" />

## Task 8: Start a Dockerfile

<img width="942" height="77" alt="image" src="https://github.com/user-attachments/assets/ff645361-dd9c-4d34-8f28-30ebb1c9bf26" />

## Task 9: Install and configure Apache

<img width="936" height="243" alt="image" src="https://github.com/user-attachments/assets/4f455607-5169-4bed-9a4e-e30c5af478d9" />

## Task 10: Copy in your web page

<img width="939" height="260" alt="image" src="https://github.com/user-attachments/assets/da827b66-742c-46a8-ab34-c710ecf13d5e" />

## Task 11: Expose the port and set the startup command

<img width="940" height="317" alt="image" src="https://github.com/user-attachments/assets/210b0f67-3120-4529-87c4-fb746c43fdf6" />

```
FROM ubuntu:20.04
LABEL org.opencontainers.image.authors=smitja21@student.op.ac.nz

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get -y install apache2
ENV APACHE_RUN_USER=www-data
ENV APACHE_RUN_GROUP=www-data
ENV APACHE_LOG_DIR=/var/log/apache2
ENV APACHE_LOCK_DIR=/var/lock/apache2
ENV APACHE_PID_FILE=/var/run/apache2/apache2.pid
ENV APACHE_RUN_DIR=/var/run/apache2
RUN mkdir -p /var/run/apache2 && chown -R www-data:www-data /var/run/apache2
RUN mkdir -p /var/lock/apache2 && chown -R www-data:www-data /var/lock/apache2

COPY index.html /var/www/html/index.html

EXPOSE 80
ENTRYPOINT [/usr/sbin/apache2ctl]
CMD [-D, FOREGROUND]
```

## Task 12: Build the image

<img width="934" height="448" alt="image" src="https://github.com/user-attachments/assets/ed4d25eb-8bb4-4cb7-9e2f-1050d5a94896" />

<img width="269" height="48" alt="image" src="https://github.com/user-attachments/assets/b8f37f37-9f99-48ad-8249-8a3bc41c5d6e" />

## Task 13: Run it, detached, with a published port

<img width="553" height="40" alt="image" src="https://github.com/user-attachments/assets/936dd54d-bb7f-4789-a14c-ba8d35df93c7" />

## Task 14: Open the port in your OpenStack security group

<img width="875" height="125" alt="image" src="https://github.com/user-attachments/assets/ebfd68df-2132-44e1-b06b-e11dfb674298" />

<img width="779" height="135" alt="image" src="https://github.com/user-attachments/assets/575fc029-e1e2-4f2b-a519-30aaacb9729e" />

## Task 15: Verify it in a browser

It failed because the ENTRYPOINT and CMD needed quotes:

```
FROM ubuntu:20.04
LABEL org.opencontainers.image.authors=smitja21@student.op.ac.nz

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get -y install apache2
ENV APACHE_RUN_USER=www-data
ENV APACHE_RUN_GROUP=www-data
ENV APACHE_LOG_DIR=/var/log/apache2
ENV APACHE_LOCK_DIR=/var/lock/apache2
ENV APACHE_PID_FILE=/var/run/apache2/apache2.pid
ENV APACHE_RUN_DIR=/var/run/apache2
RUN mkdir -p /var/run/apache2 && chown -R www-data:www-data /var/run/apache2
RUN mkdir -p /var/lock/apache2 && chown -R www-data:www-data /var/lock/apache2

COPY index.html /var/www/html/index.html

EXPOSE 80
ENTRYPOINT ["/usr/sbin/apache2ctl"]
CMD ["-D", "FOREGROUND"]
```

Rebuilt and ran:

<img width="876" height="86" alt="image" src="https://github.com/user-attachments/assets/bda3f804-5530-45e5-8105-3791ed7b697b" />

<img width="416" height="171" alt="image" src="https://github.com/user-attachments/assets/7b01bec4-8639-44ee-a019-db270de1d00d" />

<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/e1f645fd-8372-4964-a479-925861ad51c7" />

## Task 16: Confirm Compose is available

Had to run:

```
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
docker-buildx-plugin docker-compose-plugin
```

<img width="338" height="69" alt="image" src="https://github.com/user-attachments/assets/c498d747-0f9a-4bd3-a116-806fea34bc6c" />
`

## Task 17: Create the project layout

<img width="490" height="47" alt="image" src="https://github.com/user-attachments/assets/0aa8a7d7-c96e-4d4c-8246-8100950e2cb0" />

## Task 18: Write the backend service

<img width="932" height="177" alt="image" src="https://github.com/user-attachments/assets/e1b0a90e-1473-4750-a68f-221bec8a899b" />

<img width="927" height="152" alt="image" src="https://github.com/user-attachments/assets/88485d6d-5cee-4202-81bb-7954b1ede4ea" />

## Task 19: Write the proxy service

<img width="933" height="161" alt="image" src="https://github.com/user-attachments/assets/fe299805-6250-42da-86dd-8419fd064ed1" />

## Task 20: Write docker-compose.yml

<img width="933" height="222" alt="image" src="https://github.com/user-attachments/assets/fdeb0f0d-bb1d-4f3a-9572-c263deb6e1c9" />

## Task 21: Bring the example up and down

<img width="758" height="442" alt="image" src="https://github.com/user-attachments/assets/53ebc1a4-8dd6-4afb-8304-2a2a15e06f3b" />

## Task 23: Remove everything you created

<img width="902" height="186" alt="image" src="https://github.com/user-attachments/assets/aebd93e0-c3c4-45bf-9d35-9bffe8a517cc" />

## Task 24: Reclaim disk space

<img width="489" height="412" alt="image" src="https://github.com/user-attachments/assets/acc798c9-78f8-4588-acbf-51f272fbb5a7" />

