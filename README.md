*This project has been created as part of the 42 curriculum by qdecross.*

## Description
This project is my introduction to the basics of computer networking. Through this activity, I configured small-scale networks to solve networking problems and make the simulated networks function properly. I learned how to configure IP addresses, connect devices through a router, and understand the role of a gateway within a network. To complete this project, I successfully solved 10 levels of exercises through a dedicated web interface.

## Instructions
* First, download the file attached to the project's page.
* Extract the files into any folder of your choice.
* In this folder, run the `run.sh` script.
* This shell script will launch a web server and open your preferred web browser to the dedicated interface.
* If the `run.sh` script does not function properly, you can manually run `python3 -m http.server 49242`. 
* Then, navigate to the URL `http://localhost:49242` in your web browser.
* You must enter your intranet login in the training interface to use your personal configuration.
* Export your successful configuration for each level by clicking the "Get my config" button.
* For your final submission, exactly 10 exported configuration files (one for each level) must be placed at the root of your Git repository.

## Resources
To successfully complete this project, I needed to deeply understand how addressing works in a network. Key concepts I studied and their respective reference documentation include:
* **TCP/IP addressing**: [RFC 791 - Internet Protocol Specification](https://datatracker.ietf.org/doc/html/rfc791) and the [Cisco IP Routing Introduction Guide](https://www.cisco.com/c/en/us/support/docs/ip/general-systems-issues/13769-5.html).
* **Subnet masks**: [RFC 4632 - Classless Inter-Domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632) and [Cisco's Guide on IP Addressing and Subnetting](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html).
* **Default gateways**: [RFC 1122 - Requirements for Internet Hosts](https://datatracker.ietf.org/doc/html/rfc1122) and [Cloudflare's Network Layer: What is a Default Gateway?](https://www.cloudflare.com/learning/network-layer/what-is-a-default-gateway/).
* **Routers and switches**: [Cisco Network Switch vs. Router Documentation](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/network-switch-vs-router.html) and [Cloudflare's Guide on Network Routing](https://www.cloudflare.com/learning/network-layer/what-is-a-router/).
* **OSI layers**: [ISO/IEC 7498-1 Information Technology - Open Systems Interconnection Open Model](https://www.iso.org/standard/20269.html) and [Cloudflare's Detailed OSI Model Explanation](https://www.cloudflare.com/learning/network-layer/what-is-the-osi-model/)

**AI Usage**
* Used to understand some special cases where documentation was hard to find
* All AI-generated content was systematically checked, reviewed, and fully understood prior to use.