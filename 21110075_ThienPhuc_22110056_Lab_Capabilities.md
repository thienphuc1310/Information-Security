# 21110075 Phạm Thien Phúc

# 22110056 Lê Minh Ngọc

# Exercise 1: Understanding the Problem

## Step 1: Create a Simple Web Server

<span style="color:blue">I created secure_server.py on Ubuntu 22.04 and ran chmod +x secure_server.py. The script listens on port 80 and prints the process ID, user IDs and capability sets.</span>

## Step 2: Try Running as Normal User

<span style="color:blue">With the initial port threshold of 0, student could bind to port 80. I recreated the container with the threshold set to 1024. The same script then failed at bind() with errno 13.</span>

![Lab screenshot 1](Process-Capabilities-21110075-22110056-images/anh-01.png)

## Step 3: Verify It Works as Root

![Lab screenshot 2](Process-Capabilities-21110075-22110056-images/anh-02.png)

*What's wrong with running the web server as root?*

<span style="color:blue">The server started as UID 0. A flaw in the request handler could expose files or allow changes that require root privileges.</span>

# Exercise 2: Granting Capabilities

## Step 1: Create a Capability-Enabled Python Binary

<span style="color:blue">I copied /usr/bin/python3 to /usr/local/bin/webserver-python and used setcap to grant CAP_NET_BIND_SERVICE to the copy.</span>

## Step 2: Verify the Capability

<span style="color:blue">getcap returned /usr/local/bin/webserver-python cap_net_bind_service=ep.</span>

## Step 3: Run the Server with Capabilities

<span style="color:blue">PID 2845 opened port 80. UID and effective UID remained 1000. CapPrm and CapEff both contained 0x400.</span>

![Lab screenshot 3](Process-Capabilities-21110075-22110056-images/anh-03.png)

# Exercise 3: Testing the Server

## Step 1: Test Basic Functionality

<span style="color:blue">I opened a second shell in capabilities-lab and switched to student. The request to localhost returned “Hello from Capabilities Lab!” because index.html was still present from the previous run.</span>

![Lab screenshot 4](Process-Capabilities-21110075-22110056-images/anh-04.png)

## Step 2: Create a Test File

<span style="color:blue">Bash reported “event not found” when it interpreted the exclamation mark inside double quotes. I used single quotes to keep the HTML unchanged. The server returned the updated file.</span>

![Lab screenshot 5](Process-Capabilities-21110075-22110056-images/anh-05.png)

<span style="color:blue">The server log showed UID 1000 and HTTP 200 for both GET / and GET /index.html.</span>

![Lab screenshot 6](Process-Capabilities-21110075-22110056-images/anh-06.png)

# Exercise 4: Security Verification

## Step 1: Check Process Information

<span style="color:blue">The PID was 2845, matching Exercise 2. UID and GID were both 1000.</span>

## Step 2: Decode Capability Bitmask

<span style="color:blue">capsh decoded 0000000000000400 as cap_net_bind_service. This was the only effective capability.</span>

![Lab screenshot 7](Process-Capabilities-21110075-22110056-images/anh-07.png)

## Step 3: Verify File Access Restrictions

<span style="color:blue">The server returned HTTP 404 without exposing /etc/shadow. The request path was normalized before lookup. This response alone cannot establish that Linux denied a direct read of the system file.</span>

![Lab screenshot 8](Process-Capabilities-21110075-22110056-images/anh-08.png)

## Step 4: Check File Descriptors

<span style="color:blue">Descriptors 0, 1 and 2 pointed to /dev/pts/0. Descriptor 3 pointed to socket:[141663]. The container lacked both netstat and ss, so neither command could display the listening port.</span>

![Lab screenshot 9](Process-Capabilities-21110075-22110056-images/anh-09.png)

## Step 5: Attempt Privileged Operations

<span style="color:blue">CapEff lacked CAP_SYS_TIME and CAP_SYSLOG. The process could not set the system clock. Access to kernel logs depends on the kernel restrictions. These are inferences from CapEff. I did not change the clock or read kernel logs.</span>

# Exercise 5: Capability Management

## Step 1: View All Capabilities

<span style="color:blue">In the student session, capsh --print showed Current: = and an empty ambient set. The bounding set lists potential grants.</span>

![Lab screenshot 10](Process-Capabilities-21110075-22110056-images/anh-10.png)

## Step 2: Remove Capability

<span style="color:blue">After setcap -r, getcap returned no entry. CapPrm and CapEff were zero on the next run. The bind call failed with errno 13.</span>

![Lab screenshot 11](Process-Capabilities-21110075-22110056-images/anh-11.png)

## Step 3: Re-add Capability with Different Flags

![Lab screenshot 12](Process-Capabilities-21110075-22110056-images/anh-12.png)

*Why doesn't it work with only +p?*

<span style="color:blue">CapPrm contained 0x400, but CapEff was zero. The script did not activate the permitted capability. Linux checked CapEff at bind time and denied the request.</span>

<span style="color:blue">I restored +ep and verified that getcap returned cap_net_bind_service=ep.</span>

![Lab screenshot 13](Process-Capabilities-21110075-22110056-images/anh-13.png)

# Discussion Questions

## 1. Security Trade-offs

*What are the risks of granting capabilities to binaries?*

<span style="color:blue">Anyone who can run the Python copy can use its privilege with other scripts. A flaw in one of those scripts could expose the same privilege.</span>

*How does this compare to using sudo for the entire process?*

<span style="color:blue">With CAP_NET_BIND_SERVICE, the server can bind to port 80 while running as student. Running the entire server as root through sudo also gives its request handlers broad administrative privileges.</span>

## 2. Real-world Applications

*What other services could benefit from capabilities?*

<span style="color:blue">A DNS server on port 53 and an SMTP server on port 25 can use CAP_NET_BIND_SERVICE to open their ports under a regular account.</span>

*When would you NOT want to use capabilities?*

<span style="color:blue">Avoid granting a capability when the service already works with ordinary permissions. With the lab threshold set to 1024, Linux treats ports 0 through 1023 as privileged. The server needed CAP_NET_BIND_SERVICE to bind to port 80 as a regular user. A service on port 8080 would not need that capability.</span>

## 3. Capability Management

*Why might you want to grant capabilities to a copy of a binary rather than the original?*

<span style="color:blue">Granting the capability to webserver-python leaves system Python unchanged. Scripts that use /usr/bin/python3 do not receive the extra privilege.</span>

*What happens if a capability-enabled binary is moved or copied?*

<span style="color:blue">A move within one filesystem usually preserves the file’s capability attribute. A copy or a move across filesystems can lose it. Use getcap to check the destination.</span>

## 4. Attack Scenarios

*If an attacker exploits a vulnerability in our web server, what can they do?*

<span style="color:blue">If the attacker can execute code in the server process, they can access files allowed to student and bind other available privileged ports. In this lab, passwordless sudo could also give them root access.</span>

*How do capabilities limit the damage?*

<span style="color:blue">CAP_NET_BIND_SERVICE only grants permission to bind privileged ports. It does not bypass file permissions or authorize clock changes. The lab’s separate sudo grant weakens this protection.</span>

# Assessment Questions

*1. What command is used to grant capabilities to a binary?*

<span style="color:blue">sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/webserver-python</span>

*2. What is the hexadecimal value for CAP_NET_BIND_SERVICE in the capability bitmask?*

<span style="color:blue">0x400. Capability number 10 corresponds to bit 10, or 1024 in decimal.</span>

*3. Why is it safer to run a web server with capabilities instead of as root?*

<span style="color:blue">It reduces the privileges available to request-handling code. The service needs to bind a low port without also gaining general administrative authority.</span>

*4. What does the +ep flag mean in setcap 'cap_net_bind_service=+ep'?*

<span style="color:blue">The p adds the capability to the file permitted set. The e enables the file effective flag, so the resulting permitted capabilities become effective when the executable starts.</span>

*5. Can a capability-enabled process read any file on the system? Why or why not?*

<span style="color:blue">No. CAP_NET_BIND_SERVICE only grants permission to bind to privileged ports. File access still depends on the process credentials, permissions and other applicable controls.</span>