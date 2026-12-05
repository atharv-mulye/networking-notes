# What Is a Network?

## 1. What Is a Network?

A **computer network is a collection of two or more devices connected together so they can communicate and share information or resources.**

These devices can include:

- Computers and laptops
- Smartphones
- Servers
- Printers
- Routers
- Switches
- Security cameras
- IoT devices

Devices can connect through:

### Wired Connections

These use physical cables such as:

- Ethernet (Twisted Pair) – most common in LANs
- Coaxial Cable – cable TV, some internet connections
- Fiber Optic Cable – uses light signals for very high-speed, long-distance communication

### Wireless Connections

Wireless communication uses electromagnetic signals, such as:

- **Radio waves** (Wi-Fi, Bluetooth, Cellular (4G/5G))
- **Infrared signals** (TV remote controls, short-range communication)

### Real-World Example

<img width="600" height="400" alt="Network example" src="https://github.com/user-attachments/assets/c5f97b00-8188-47cc-8f2a-0d9e6c3f14f9" />

Imagine you have:

- One laptop
- One desktop computer
- One printer

All three devices are connected to the same Wi-Fi router.

You want to print a document from your laptop.

Your laptop sends the document through the network to the printer, and the printer prints it.

#### How is this possible?

Because all three devices are connected to the same network and can communicate with each other.

The network allows devices to exchange information without physically transferring files using USB drives.

---

## 2. Why Do We Need Networks?

Imagine networks didn't exist.

- Computers couldn't easily share files.
- Employees couldn't access shared company resources.
- Organizations couldn't centrally manage their systems.
- Users couldn't easily access remote systems.
- Devices couldn't communicate through network connections.

Networks solve these problems.

### A. Communication

Devices can exchange information with each other.

**Example:** Your laptop communicates with a web server when you open a website.

### B. Resource Sharing

Multiple devices can use the same resource.

**Example:** Ten employees can use one network printer instead of having ten separate printers.

### C. Data Sharing

Devices can exchange files and information.

**Example:** An employee accesses a shared company folder from their computer.

### D. Centralized Management

Organizations can manage multiple devices and systems through centralized infrastructure.

**Example:** An organization manages hundreds of employee computers through centralized management systems.

### E. Remote Access

Users can access systems located somewhere else.

**Example:** An employee working from home connects to their company's internal network through a VPN (Virtual Private Network).

---

## 3. How Does a Network Work?

<img width="600" height="400" alt="Network communication" src="https://github.com/user-attachments/assets/5fc20a55-66ee-4698-8ed9-eee077764087" />

Let's understand this through a simple example.

Suppose:

- Computer A wants to send a file to Computer B.
- Both computers are connected to the same network.

### Step-by-Step Process

1. Computer A has some information it wants to send.
2. It prepares the information for transmission.
3. The information travels through the network using a wired or wireless connection.
4. Network devices help deliver the information to Computer B.
5. Computer B receives the information.

That's the basic idea of network communication.

**Important:** This is only a high-level explanation. We will understand the internal mechanisms in upcoming topics, including MAC addresses, IP addresses, switches, routers and network protocols.

---

## 4. Communication Between Devices on Same and Different Networks

Two devices do not always need to be connected to the same network to communicate.

### A. Devices on the Same Network

- Devices connected to the same local network (LAN) can communicate through the local network.
- An Internet connection is not necessary for local communication, provided the network is functioning.

**Example:** Two laptops connected to the same Wi-Fi router can share files even when the Internet is disconnected.

### B. Devices on Different Networks

- Devices connected to different networks can also communicate.
- They need a communication path connecting those networks.
- This connection can be through the public Internet or a private network such as a company's WAN.
- Routers forward data between different networks. This process is called **Routing**.

**Example:** A laptop in Mumbai can communicate with a computer in Pune through the Internet, provided the necessary connectivity and access permissions are available.

### Key Difference

| Same Network | Different Networks |
|---|---|
| Local communication is possible | Requires a path connecting the networks |
| Internet is not necessary | Internet or a private network can provide connectivity |
| Example: Two devices on the same Wi-Fi | Example: Devices in different cities |

**Remember:** Different networks do not necessarily need the Internet. They need a route or communication path connecting them.

---

## 5. Understanding Wi-Fi, LAN and Internet

One important thing to understand is that **Wi-Fi connected does not necessarily mean Internet connected.**

Wi-Fi, LAN and Internet are related, but they are not the same thing.

### A. What Is Wi-Fi?

Wi-Fi is a wireless technology that allows devices to connect to a network through a wireless router or access point.

**Example:**

- Laptop A connects to a Wi-Fi router.
- Laptop B connects to the same Wi-Fi router.
- Both laptops are now connected to the local network.

### B. What Is LAN?

LAN (Local Area Network) connects devices within a limited geographical area, such as a home, office or building.

Devices connected to the same LAN can communicate and share resources without requiring an Internet connection.

### C. What Is the Internet?

The Internet is a global network of interconnected networks.

It allows devices and networks across different geographical locations to communicate.

### How Are They Connected?

Consider this example:

- Laptop A connects wirelessly to the router.
- Laptop B connects wirelessly to the same router.
- The router connects the local network to the Internet through an ISP (Internet Service Provider).

There are two separate things happening:

1. Devices connecting to the router through Wi-Fi.
2. The router connecting the local network to the Internet.

**Important:** A router can continue providing local network connectivity even if its Internet connection is unavailable.

### What Happens When Wi-Fi Is Connected but There Is No Internet?

Sometimes our laptop displays:

`Connected to Wi-Fi, No Internet`

This means:

- The laptop is still connected to the Wi-Fi router.
- The local network may still be working.
- Devices on the same LAN can still communicate.
- External Internet services like Google and Gmail may not be accessible.

---

## 6. How Local File Sharing Works Without Internet

A common question is: If Gmail and WhatsApp require the Internet to send files, how can two laptops transfer files without the Internet?

The answer is that they use different communication methods.

### A. File Sharing Through Gmail or WhatsApp

Gmail and WhatsApp normally use remote servers to communicate over the Internet.

**Example:**

1. Laptop A sends a file to Gmail's server.
2. The file travels through the Internet.
3. Gmail processes and stores the message.
4. Laptop B retrieves the file through the Internet.

That's why an Internet connection is required for normal cloud-based communication.

### B. Local File Sharing

Local file sharing works differently.

Devices communicate through their local network without sending data to an external server.

**Example:**

Suppose Laptop A and Laptop B are connected to the same Wi-Fi router.

1. Laptop A shares a folder.
2. Laptop B accesses that shared folder through the local network.
3. The router or network switch forwards the data.
4. Laptop B receives the file.

No Internet connection is required.

### Methods of Local File Sharing

**1. SMB (Server Message Block)**

- Commonly used in Windows networks.
- Allows computers to share files and folders.
- Another computer on the same network can access the shared folder.

**Example:** Laptop A shares a folder, and Laptop B accesses that folder over the LAN.

**2. FTP (File Transfer Protocol)**

- Used to transfer files between computers.
- One computer runs an FTP server.
- Another computer connects using an FTP client.

**Example:** Laptop A runs an FTP server, and Laptop B connects to download files.

**3. Bluetooth**

- Allows nearby devices to transfer files wirelessly.
- Does not require Internet.
- Uses Bluetooth communication rather than Wi-Fi LAN.

**Example:** Sending a photo from your laptop to another nearby laptop.

### Quick Comparison

| Method | Internet Required? |
|---|---|
| SMB | No |
| FTP | No |
| Bluetooth | No |
| Gmail | Yes, for normal cloud-based communication |
| WhatsApp | Yes, for normal cloud-based communication |

**Important:** SMB and FTP are protocols that define how file sharing or transfer happens. Wi-Fi and Ethernet provide the network connection over which those protocols can communicate.

---

## 7. Real-World Example: Accessing YouTube

<img width="1417" height="640" alt="YouTube network communication" src="https://github.com/user-attachments/assets/6a3bcede-a0d4-4d7d-ba5a-abab7765981e" />

Consider what happens when you open YouTube on your laptop.

### Step-by-Step Process

1. You open YouTube in your browser.
2. Your laptop sends a request through your network.
3. Your router forwards the traffic towards the Internet.
4. The request eventually reaches YouTube's infrastructure.
5. YouTube processes the request.
6. The requested content is sent back through the network.
7. Your browser displays the video.

Notice something important:

Your laptop and YouTube's servers are not physically connected with a cable.

They communicate through multiple interconnected networks.

This is the foundation of how the Internet works.

---

## 8. Networking in Cybersecurity

Networking is extremely important in cybersecurity because almost every digital interaction involves communication between devices and systems.

Let's understand how different cybersecurity fields use networking.

| Cybersecurity Area | How Networking Is Used |
|---|---|
| Penetration Testing | Discovering hosts, ports and services |
| Red Teaming | Understanding network paths and identifying exposed systems |
| SOC Operations | Monitoring network traffic and investigating suspicious connections |
| Network Defense | Configuring firewalls and preventing unauthorized access |
| Cloud Security | Securing communication between cloud resources |
| Network Forensics | Analyzing captured network packets |

**Important:** Offensive security testing must only be performed on systems and lab environments where you have permission.

---

## 9. Important Terminology

| Term | Meaning |
|---|---|
| Network | Connected devices that can communicate and share resources |
| Device | Physical or virtual equipment connected to a network |
| Communication | Exchange of information between devices |
| Wired Network | Network using physical cables |
| Wireless Network | Network using wireless signals |
| LAN | Local Area Network |
| Wi-Fi | Wireless technology used to connect devices to a network |
| Internet | Global network of interconnected networks |
| Router | Device that forwards traffic between networks |
| ISP | Internet Service Provider |
| VPN | Virtual Private Network |
| SMB | Protocol used for sharing files and resources |
| FTP | Protocol used for transferring files |
| Routing | Process of forwarding data between networks |

---

## 10. Difference Between Network and Internet

Network and Internet are related, but they are not the same.

### What Is a Network?

A network is a collection of connected devices that can communicate and share resources.

**Example:** Your home network containing your laptop, smartphone, smart TV and Wi-Fi router.

### What Is the Internet?

The Internet is a global network of interconnected networks.

It connects millions of private, public, educational, business and government networks worldwide.

### Key Differences

| Network | Internet |
|---|---|
| Connects two or more devices | Connects many networks globally |
| Can be small or large | Global in scope |
| Can work without Internet access | Provides connectivity between participating networks |
| Can be private or public | Globally interconnected system |
| Example: Home LAN | Example: Accessing Google |

### Practical Scenario

Suppose your Internet Service Provider (ISP) disconnects your Internet connection.

What happens?

**Your home network can remain active:**

- Your laptop can still connect to your Wi-Fi router.
- Your phone can still connect to your Wi-Fi router.
- Local devices may still communicate with each other if the required local services are available.

**However, Internet-hosted services may become unreachable:**

- Google websites won't load.
- YouTube won't load.
- Other Internet services won't be accessible.

### Remember

- **Network:** A group of connected devices.
- **Internet:** A massive collection of interconnected networks.

Every Internet connection involves networking, but not every network needs an Internet connection.

---

## 11. Important Points to Remember

1. A computer network connects two or more devices so they can communicate and share resources.
2. Networks can use wired or wireless connections.
3. Networks support communication, resource sharing, data sharing, centralized management and remote access.
4. Devices can communicate through a local network without an Internet connection.
5. Wi-Fi does not necessarily mean Internet connectivity.
6. LAN allows devices to communicate locally.
7. Local file sharing can happen using SMB, FTP and Bluetooth without Internet.
8. Different networks need a route or communication path to communicate.
9. The Internet is a global collection of interconnected networks.
10. Networking is a fundamental concept in penetration testing, red teaming, SOC operations, network defense and cloud security.
11. Detailed communication mechanisms will be covered in upcoming topics.
