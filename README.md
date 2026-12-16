# AWS SSH Honeypot – Real-World SSH Activity Analysis

## Project Overview

The purpose of this project was to deploy an SSH honeypot using Cowrie and Amazon Web Services (AWS) to capture, investigate, and visualize real-world SSH activity.

Before deploying the honeypot, I needed to verify that it worked correctly. To do this, I created an isolated virtual environment using VMware Workstation Pro to test its functionality and confirm that authentication attempts, connections, and commands were being logged correctly.

After validating the honeypot's functionality, I deployed Cowrie on an AWS EC2 instance and collected SSH activity over the course of 72 hours. I then collected and analyzed the logs using Python and Linux commands and created an interactive dashboard to visualize the results of the investigation.

## Interactive Dashboard

[View the Interactive SSH Honeypot Dashboard](https://nicholasmarshall1.github.io/AWS-SSH-Honeypot/)

The dashboard includes:

- An animated replay of connection paths
- Geographic distribution of connections by country
- Unique source IP statistics
- Authentication statistics
- Interactive timeline playback
- A Robinson projection world map

## Project Objectives

- To deploy and configure an SSH honeypot.
- Create an isolated virtual testing environment.
- Gain practical experience with the AWS cloud infrastructure.
- Configure AWS security groups and network restrictions.
- Collect and analyze real-world SSH activity.
- Parse and analyze JSON logs using Python.
- Visualize geographic connection data.
- Practice secure resource management and cloud infrastructure cleanup.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Local virtualization |
| Ubuntu Server 24.04 LTS | Honeypot and testing environment |
| Cowrie | SSH honeypot |
| AWS EC2 | Cloud hosting |
| AWS Security Groups | Network traffic management |
| Windows PowerShell | Remote administration |
| SSH | Secure remote connectivity |
| SCP | Secure file transfer |
| Python | Log parsing and data analysis |
| JSON | Security event logging |
| DB-IP Lite | IP geolocation |
| HTML, CSS and JavaScript | Interactive dashboard |
| GitHub Pages | Dashboard hosting |

## Phase 1 – Local Environment Configuration

Before exposing the honeypot to the internet, I created two Ubuntu Server virtual machines using VMware Workstation Pro.

| Virtual Machine | IP Address | Purpose |
|---|---|---|
| ssh-honeypot | 10.77.77.10 | Hosted the Cowrie honeypot |
| ssh-test-client | 10.77.77.20 | Simulated SSH connections |

Both virtual machines were connected through a VMware LAN segment to isolate the testing environment from my personal network.

![Honeypot Network Configuration](screenshots/01-honeypot-network.png)

![Client Connectivity Test](screenshots/02-client-connectivity.png)

### Honeypot Validation

![Cowrie Listener](screenshots/03-cowrie-listener.png)

Once Cowrie was installed, I established an SSH connection from the test client to the honeypot and entered several commands within the simulated shell.

The commands used were:

- whoami
- pwd
- ls -la
- exit

![SSH Decoy Session](screenshots/04-ssh-decoy-session.png)

I then reviewed the Cowrie JSON logs and correlated the recorded commands with the corresponding session ID.

This confirmed that Cowrie was successfully recording SSH connections, authentication events, and commands.

![Cowrie Session Events](screenshots/05-cowrie-session-events.png)

## Phase 2 – AWS Cloud Deployment

After successfully validating the local environment, I deployed a separate Cowrie honeypot on an AWS EC2 instance.

### EC2 Configuration

| Configuration | Value |
|---|---|
| Cloud Provider | Amazon Web Services |
| Region | US East (N. Virginia) |
| Instance Type | t3.micro |
| Operating System | Ubuntu Server |
| Storage | 16 GiB gp3 |
| Honeypot Port | TCP 2222 |
| Administrative Port | TCP 22 |
| IAM Role | None attached |
| IMDSv2 | Required |

![AWS Inbound Rules](screenshots/08-cloud-inbound-rules.png)

### Security Configuration

Knowing that there is an inherent risk associated with deploying a honeypot, I implemented network restrictions to reduce the risk of unauthorized access to my AWS instance. 

| Traffic Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | TCP 22 | My public IP /32 | Restricted administrative access |
| Custom TCP | TCP 2222 | 0.0.0.0/0 | Public honeypot activity |

Before gathering any data, I had to remove the outbound security group rules to restrict the instance's ability to initiate any external connections, and I verified that Cowrie was actively listening on TCP port 2222 (Alternative SSH port).

![AWS Outbound Restrictions](screenshots/06-cloud-outbound-restriction.png)

![Cloud Cowrie Listener](screenshots/07-cloud-cowrie-listener.png)

## Phase 3 – Data Collection

The honeypot was allowed to run over a 72-hour window.

| Collection Information | Details |
|---|---|
| Start Date | December 12, 2026 |
| Start Time | 05:25:21 UTC |
| End Date | December 15, 2026 |
| End Time | 05:25:21 UTC |
| Collection Duration | 72 Hours |
| Protocol | SSH |

Cowrie recorded the security events that occurred in JSON format across four log files.

The logs contained 80 connection events. Using Python, I filtered through the events by timestamp to ensure that only activity occurring within the designated 72-hour collection window was included in the analysis.

## Phase 4 – Log Analysis

I used Python and Linux command-line utilities to parse the collected logs and identify the security events.

### Events Investigated

| Cowrie Event ID | Description |
|---|---|
| cowrie.session.connect | Incoming connection |
| cowrie.client.version | SSH client identification |
| cowrie.client.kex | SSH key exchange |
| cowrie.login.failed | Failed authentication |
| cowrie.login.success | Successful honeypot authentication |
| cowrie.command.input | Commands entered |
| cowrie.session.closed | Session termination |

### Final Collection Results

| Metric | Results |
|---|---:|
| Total SSH Connections | 43 |
| Unique Source IP Addresses | 26 |
| Estimated Source Countries | 9 |
| Failed Authentication Attempts | 0 |
| Successful Honeypot Authentications | 1 |
| Commands Entered | 0 |
| Collection Duration | 72 Hours |

![72-Hour Collection Statistics](screenshots/09-cowrie-72hr-statistics.png)

## Phase 5 – Successful Authentication Investigation

During my investigation, I identified one successful authentication event recorded by Cowrie.

### Session Timeline

**Date:** December 15, 2026

| Timestamp (UTC) | Event |
|---|---|
| 02:14:51.680 | SSH connection established |
| 02:14:51.681 | SSH client version recorded |
| 02:14:51.779 | SSH key exchange |
| 02:14:52.759 | Successful honeypot authentication |
| 02:14:52.858 | Session terminated |

![Successful Authentication Timeline](screenshots/10-successful-login-timeline.png)

### Investigation Findings

| Finding | Result |
|---|---|
| SSH Client Banner | SSH-2.0-Go |
| Session Duration | Approximately 1.18 seconds |
| Time Connected After Authentication | Approximately 99 milliseconds |
| Commands Recorded | 0 |
| File Transfers Recorded | 0 |

## Phase 6 – Geographic Connection Analysis

I exported the connection timestamps and source IP addresses into a CSV file and used an offline IP geolocation database to estimate the locations of the connections.

### Geographic Distribution

| Country | Connections | Percentage |
|---|---:|---:|
| United States | 15 | 34.88% |
| Indonesia | 10 | 23.26% |
| United Kingdom | 7 | 16.28% |
| China | 3 | 6.98% |
| Canada | 2 | 4.65% |
| Thailand | 2 | 4.65% |
| Belgium | 2 | 4.65% |
| Bulgaria | 1 | 2.33% |
| Netherlands | 1 | 2.33% |
| **Total** | **43** | **100%** |

The United States, Indonesia, and the United Kingdom accounted for approximately 74.42% of all recorded connections. Down below is a geographic visualization of the connections received during the lab. Below is a vizualization of all of the unique connections the honeypot recieved during the 72 hour window.

[Launch Interactive Dashboard](https://nicholasmarshall1.github.io/AWS-SSH-Honeypot/)

[![Geographic Connection Map](screenshots/12-geographic-connection-map.png)](https://nicholasmarshall1.github.io/AWS-SSH-Honeypot/)

## Phase 7 – Infrastructure Cleanup

After completing the collection period, I performed a cleanup of the AWS infrastructure and local administrative credentials.

The cleanup process included:

- Removing the public access to TCP port 2222.
- Stopping the Cowrie honeypot service.
- Exporting and verifying the collected connection data.
- Terminating the AWS EC2 instance.
- Verifying that no EBS volumes remained in the region.
- Checking for Elastic IP addresses.
- Checking for remaining EBS snapshots.
- Deleting the honeypot security group.
- Deleting the AWS SSH key pair.
- Removing the local private key file.

![EC2 Instance Termination](screenshots/11-ec2-termination.png)

## Key Findings

- The honeypot received 43 SSH connections from 26 unique source IP addresses.
- Connections were associated with nine different countries.
- One successful honeypot authentication was recorded.
- No shell commands were recorded during our collection window.
- The majority of observed activity was limited to connection-level interactions.
- The available evidence did not establish a compromise of the underlying server.

## Skills Demonstrated

- AWS Cloud Security
- Linux System Administration
- Network Security
- Virtualization
- Honeypot Deployment
- Security Event Monitoring
- Log Analysis
- SSH Protocol Analysis
- Authentication Analysis
- Session Reconstruction
- Python Scripting
- JSON Parsing
- IP Geolocation
- Data Visualization
- Security Documentation
- Cloud Resource Management

## Lessons Learned

I have always wanted to build a honeypot, and through this project, I gained practical experience deploying real security measures in a cloud environment.

One of the most important lessons I learned during this lab was that not every investigation will produce significant results. I came into this lab thinking I was going to have over 1,000 connections and an extensive geographic activity map, but that was not the case.

Even though the results were not what I was expecting, it was still an enjoyable experience. I learned how to distinguish between connection attempts, authentication attempts, and confirmed malicious activity. Although the honeypot received multiple connections, only one of those sessions progressed to successful authentication, and no commands were recorded.

This was also my first experience with AWS, and it helped me develop a stronger understanding of cloud security configurations, network isolation, secure remote administration, and the importance of properly decommissioning cloud resources.

## Project Limitations

- The collection period was limited to only 72 hours.
- Only had one publicly exposed honeypot to monitor.
- The limited number of authentication events restricted my ability to analyze the post-authentication activity.

## Future Improvements

This is definitely not the last time I will be experimenting with a honeypot. This type of technology is very interesting to me, and I am curious to see how far I can take it in a simulated environment. After this lab, I plan to further develop my honeypot skills through larger and more intensive labs.

I did some additional research and found an open-source honeypot called OpenCanary. I think it would be really cool to integrate it with my Wazuh SIEM and deploy it in a VMware environment. If configured correctly, I could generate the larger volume of security events that I was originally expecting while simulating activity across multiple isolated virtual networks.

## References

- [Cowrie Documentation](https://docs.cowrie.org/)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)

## Author

**Nicholas Marshall**
