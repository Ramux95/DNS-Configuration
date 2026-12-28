# DNS-Configuration

## Objective
- To configure DNS (Domain Name System) in Cisco Packet Tracer.
- To translate domain names into IP addresses within a local network.
- To allow client PCs to access servers using domain names instead of IP addresses.
- To verify that DNS name resolution works correctly from all client devices.

### Requirements
- Cisco Packet Tracer software
- 1 Switch
- 1 Server (configured as DNS Server)
- 2 or more PCs (clients)
- Copper Straight-Through Ethernet cables
- Configured IP network (network address and subnet mask)
- DNS service enabled on the server
- DNS records (A records) configured on the DNS server
- DNS server IP address configured on all client PCs

## Step 1: Connect The Devices
 
1. Open Cisco Packet Tracer.
   
2. Drag and place the following devices into the workspace:\
   i. 1 Switch\
   ii. 1 Server (DNS Server)\
   iii. 2 PCs (Client1 and Client2)

3. Connect all devices using Copper Straight-Through cables:

    - Server to Switch
    - PC0 to Switch
    - PC1 to Switch

 4. Wait until all device connections turn green, indicating that the network links are active.

  - This creates the basic network topology required for DNS configuration.
<img width="1920" height="1200" alt="Screenshot 2026-12-28 103527" src="https://github.com/user-attachments/assets/7c4856c8-8bf3-46c2-98d5-eb75402a5acf" />

# Step 2: Configure the Server Web Page
After connecting all devices, the next step is to configure the web page that will be hosted on the server. This page will later be accessed using a domain name through DNS resolution.

1. Click on Server to open the server configuration window.
2. Select the Services tab from the top menu.
3. From the list of available services on the left panel, click HTTP.
4. Make sure that the HTTP service is set to On so that the server can host web pages.
5. In the File Manager section, locate index.html, which is the default web page displayed when users access the server.
6. Click (edit) next to index.html to open the HTML editor.
7. Replace the default HTML content with your own webpage content.
   
# For example:
<title>My DNS Project</title>

# Welcome to My DNS Server
This web page is hosted on Server in Cisco Packet Tracer.

8. Save the changes and close the editor.
   
 - This step configures the default website on the server, which will be accessed later using a domain name after the DNS service is configured.

<img width="1920" height="1200" alt="Screenshot 2026-12-28 105141" src="https://github.com/user-attachments/assets/84ea276c-9415-4f16-9036-cbcba2db90c3" />
<img width="1920" height="1200" alt="Screenshot 2026-12-28 105238" src="https://github.com/user-attachments/assets/076ec5c8-f9d3-4a0f-b5ae-e6c74ebe226f" />


# Step 3: Configure DNS Service
After configuring the web page on the server, the next step is to enable the DNS service and create a domain name that points to the server’s IP address.

1. Click on Server.
2. Open the Services tab.
3. Select DNS from the left panel.
4. Turn the DNS Service to On.
5. In the Name field, enter the domain name you want to use, for example: www.Ram.com.
6. In the Address field, enter the IP address of the server: 192.168.1.11.
7. Click Add to create the DNS record.

Example DNS Record:

| Name |	Address |
|-----------|------------|
|www.Ram.com|	192.168.1.11|

 - This step creates a DNS record that maps the domain name www.Ram.com to the server IP address 192.168.1.11, allowing client PCs to access the website using the domain name instead of the IP address.

<img width="1920" height="1200" alt="Screenshot 2026-12-28 105454" src="https://github.com/user-attachments/assets/c72da5f7-321e-428b-814e-114f190f5e44" />
<img width="1920" height="1200" alt="Screenshot 2026-12-28 105518" src="https://github.com/user-attachments/assets/0f48a6ca-b4ef-48cb-abc7-5da17f8cce17" />



# Step 4: Configure IP Address on the Server
After configuring the DNS service, assign an IP address to the server so that it can function as both the web server and the DNS server.

1. Click on Server0.<br/>

2. Open the Desktop tab.<br/>

3. Select IP Configuration.<br/>

4. Enter the following IP settings:<br/>

    - IP Address: 192.168.1.11
    - Subnet Mask: 255.255.255.0
    - DNS Server: 192.168.1.11

5. Close the IP Configuration window after entering the values.

  - This step assigns the IP address 192.168.1.11 to the server and configures the server to use itself as the DNS server for domain name resolution.

<img width="1920" height="1200" alt="Screenshot 2026-12-28 114000" src="https://github.com/user-attachments/assets/5a594388-c456-42d4-9d02-e3335efaf1c3" />



# Step 5: Configure IP Address on PC0
After configuring the server, the next step is to assign an IP address to PC0 and configure the DNS server address so that the PC can resolve domain names.

1. Click on PC0.<br/>

2. Open the Desktop tab.<br/>

3. Select IP Configuration.<br/>

4. Enter the following IP settings:<br/>

    - IP Address: 192.168.1.1
    - Subnet Mask: 255.255.255.0
    - DNS Server: 192.168.1.11
      
5. Close the IP Configuration window after entering the values.

 - This step configures PC0 with the IP address 192.168.1.1 and sets 192.168.1.11 as the DNS server, allowing the PC to access the website using the domain name www.Ram.com.
<img width="1920" height="1200" alt="Screenshot 2026-12-28 114134" src="https://github.com/user-attachments/assets/6edb9e2e-2379-406b-aaf2-189a1eac8344" />
<img width="1920" height="1200" alt="Screenshot 2026-12-28 114332" src="https://github.com/user-attachments/assets/39afb28e-e583-4fce-8fdc-daedb5e0925e" />




# Step 6: Configure IP Address on PC1
After configuring PC0, assign an IP address to PC1 and configure the DNS server address so that it can communicate with the DNS server.

1. Click on PC1.<br/>

2. Open the Desktop tab.<br/>

3. Select IP Configuration.<br/>

4. Enter the following IP settings:<br/>

    - IP Address: 192.168.1.2<br/>
    - Subnet Mask: 255.255.255.0<br/>
    - DNS Server: 192.168.1.11<br/>
5. Close the IP Configuration window after entering the values.<br/>

  - This step configures PC1 with the IP address 192.168.1.2 and sets 192.168.1.11 as the DNS server, allowing the PC to resolve and access the domain name www.Ram.com.

<img width="1920" height="1200" alt="Screenshot 2026-12-28 114537" src="https://github.com/user-attachments/assets/a222b76e-784b-4124-8588-fbb89ac9e882" />



# Step 7: Verify DNS Configuration on PC0
After configuring the IP address and DNS settings, verify that the DNS configuration is working correctly by accessing the website from PC0.

1. Click on PC0.<br/>
2. Open the Desktop tab.<br/>
3. Select Web Browser.<br/>
4. In the address bar, enter www.Ram.com.<br/>
5. Click Go or press Enter.<br/>
6. The browser should display the web page hosted on Server0.<br/>
   
# Expected Output:
      Welcome to My DNS Server
      This page is hosted on Server in Cisco Packet Tracer.
      
  - This confirms that PC0 has successfully resolved the domain name www.Ram.com through the DNS server (192.168.1.11) and accessed the hosted web page successfully.

<img width="1920" height="1200" alt="Screenshot 2026-12-28 114926" src="https://github.com/user-attachments/assets/a30840c9-1caa-4d9d-95d0-99f8232b2769" />


# Step 8: Verify DNS Configuration on PC1
After configuring the IP address and DNS settings, verify that the DNS configuration is working correctly by accessing the website from PC1.

1. Click on PC1.<br/>
2. Open the Desktop tab.<br/>
3. Select Web Browser.<br/>
4. In the address bar, enter www.Ram.com.<br/>
5. Click Go or press Enter.<br/>
6. The browser should display the web page hosted on Server0.<br/>
   
# Expected Output:
    Welcome to My DNS Server
    This  page is hosted on Server in Cisco Packet Tracer.
    
   - This confirms that PC1 has successfully resolved the domain name www.tejas.com through the DNS server (192.168.1.11) and accessed the hosted web page successfully.

     <img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/28ae4571-467b-4973-89be-67182ae662b8" />

# Result
The DNS configuration was successfully implemented in Cisco Packet Tracer. The DNS server was configured with the IP address 192.168.1.11, and the domain name www.Ram.com was mapped to the server IP address. Both PC0 (192.168.1.1) and PC1 (192.168.1.2) were configured with the DNS server address 192.168.1.11. When the domain name www.Ram.com was entered in the web browser of both PCs, the hosted web page was displayed successfully.

This confirms that the DNS server correctly resolved the domain name to the corresponding IP address and that the network communication between the server and client devices was functioning properly.

# Conclusion
The DNS configuration project was completed successfully in Cisco Packet Tracer. A DNS server was configured with the IP address 192.168.1.11, and the domain name www.Ram.com was mapped to the server’s IP address. Both client systems were configured with the correct IP and DNS settings and were able to access the hosted web page using the domain name. This project demonstrated how DNS translates human-readable domain names into IP addresses and enables efficient communication between client devices and the server within a local network.

# Regards
Tejas Kale

Cyber Security Student

