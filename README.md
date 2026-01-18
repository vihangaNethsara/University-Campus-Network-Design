# 🎓 University Campus Network Design & Implementation

**(Cisco Packet Tracer Project)**

## 📌 Project Overview

This project demonstrates the design and implementation of a multi-building university campus network using Cisco Packet Tracer. The campus consists of three faculties (Engineering, Science, and Commerce), each with multiple departments, a centralized server room, and a secure student wireless network.

The network was designed using **VLAN segmentation**, **inter-VLAN routing**, **DHCP**, **ACL security**, **campus servers**, and **wireless integration** to simulate a real-world enterprise campus environment.

## 🏗️ Campus Structure

### Faculties & Buildings

- 🏢 **Engineering Faculty** – Building 01
- 🏢 **Science Faculty** – Building 02
- 🏢 **Commerce Faculty** – Building 03

Each faculty contains **3 departments**, and each department has:
- 1 PC
- 1 Network Printer

Additionally:
- 🗄️ **Central Server Room** (VLAN 99)
- 📡 **Student Wi-Fi Network** (VLAN 50)

## 🌐 Network Design

### 🔹 VLAN & IP Addressing Plan

| Area | VLAN | Network | Gateway |
|------|------|---------|---------|
| Engineering Dept 1 | 10 | 10.10.10.0/24 | 10.10.10.1 |
| Engineering Dept 2 | 11 | 10.10.11.0/24 | 10.10.11.1 |
| Engineering Dept 3 | 12 | 10.10.12.0/24 | 10.10.12.1 |
| Science Dept 1 | 20 | 10.20.20.0/24 | 10.20.20.1 |
| Science Dept 2 | 21 | 10.20.21.0/24 | 10.20.21.1 |
| Science Dept 3 | 22 | 10.20.22.0/24 | 10.20.22.1 |
| Commerce Dept 1 | 30 | 10.30.30.0/24 | 10.30.30.1 |
| Commerce Dept 2 | 31 | 10.30.31.0/24 | 10.30.31.1 |
| Commerce Dept 3 | 32 | 10.30.32.0/24 | 10.30.32.1 |
| Server Room | 99 | 10.99.99.0/24 | 10.99.99.1 |
| Student Wi-Fi | 50 | 10.50.50.0/24 | 10.50.50.1 |

## ⚙️ Implemented Features

### ✅ Core Networking
- VLAN segmentation for all departments
- Trunking between switches and router
- Inter-VLAN routing (Router-on-a-Stick)
- Structured multi-building campus topology

### ✅ DHCP
- Centralized DHCP on the router
- Separate DHCP pool for each VLAN
- Automatic IP, Gateway, and DNS assignment

### ✅ Printers
- Static IP configuration for all printers
- Department-based printer allocation

### ✅ Campus Servers (VLAN 99)
- 🌍 **Web Server** (HTTP)
- 📘 **DNS Server** (domain resolution)
- 📧 **Email Server** (SMTP & POP3)

### ✅ Wireless Network
- Student Wi-Fi using Access Point
- WPA2-PSK secured SSID
- Dedicated Student VLAN (VLAN 50)
- Wireless clients receive IPs via DHCP

### ✅ Security
- Extended ACLs on router subinterfaces
- Each faculty allowed to access only its own printers
- Inter-faculty printer access restricted

## 🧪 Testing & Verification

The following tests were successfully performed: 

✔ PCs obtained IP addresses via DHCP  
✔ Inter-VLAN connectivity verified (ping tests)  
✔ Department printers reachable  
✔ Printer access restricted across faculties  
✔ Server reachable from all faculties  
✔ DNS resolution (www.campus.local)  
✔ Campus website accessible via browser  
✔ Email communication between faculties  
✔ Student Wi-Fi clients received DHCP addresses  
✔ Wireless clients accessed campus services  

Screenshots of all tests and configurations are available in the `/screenshots` folder.

## 🖼️ Topology

![Campus Network Topology](campus-network.png)

## 🛠️ Tools & Technologies

- **Cisco Packet Tracer**
- **VLAN, Trunking, Inter-VLAN Routing**
- **DHCP, DNS, HTTP, SMTP, POP3**
- **ACL Security**
- **Wireless Networking (WPA2-PSK)**

## 📂 Repository Contents

```
/screenshots/               → Configuration & testing proof  
university_lan_project.pkt → Cisco Packet Tracer simulation file  
campus-network.png         → Network topology diagram
README.md                  → Project documentation  
```

## 🚀 Getting Started

### Prerequisites
- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (version 7.3 or higher)
- Basic understanding of networking concepts
- Knowledge of Cisco IOS commands

### Usage

1. **Clone this repository:**
   ```bash
   git clone https://github.com/vihangaNethsara/University-Campus-Network-Design.git
   ```

2. **Open Cisco Packet Tracer**

3. **Load the project file:**
   - Go to `File` → `Open`
   - Navigate to the cloned repository
   - Select `university_lan_project.pkt`

4. **Explore the network:**
   - View the topology
   - Inspect device configurations
   - Run connectivity tests
   - Access campus servers

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

- Designing enterprise-style campus networks
- VLAN-based segmentation
- Router-on-a-stick configuration
- DHCP and DNS integration
- Server deployment in campus environments
- Wireless network implementation
- Access Control Lists (ACLs)
- Network testing and troubleshooting

## 📚 Key Concepts Demonstrated

- **Hierarchical Network Design**
- **Network Segmentation & Isolation**
- **Scalability & Modularity**
- **Security Through ACLs**
- **Service Integration (DNS, DHCP, Web, Email)**
- **Wireless Infrastructure**

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  Feel free to check the [issues page](https://github.com/vihangaNethsara/University-Campus-Network-Design/issues).

## 📝 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Vihanga Nethsara**  
Computer Science Undergraduate – University of Jaffna  
Interested in Networking, Cloud, and Infrastructure Technologies

- GitHub: [@vihangaNethsara](https://github.com/vihangaNethsara)
- Repository: [University-Campus-Network-Design](https://github.com/vihangaNethsara/University-Campus-Network-Design)

## ⭐ Show Your Support

Give a ⭐️ if this project helped you learn about network design!

## 📞 Contact

For any questions or feedback, please open an issue in this repository.

---

*This project was created to demonstrate enterprise-level network design and implementation skills using Cisco technologies.*