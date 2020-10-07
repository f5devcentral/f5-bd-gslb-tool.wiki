Welcome to the **GSLB tool** wiki!

Pre-requisites:

* Option A - [**F5 CloudServices**](https://portal.cloudservices.f5.com). Get an F5 CloudServices account with DNS LB SaaS enabled (GSLB).
* Option B - **BIG-IP DNS** (preferred). Configure a GSLB sync group as usual and create the Data Centres. Install AS3 on the BIG-IPs.

Use GSLB Tool's documentation following the next steps to get a functional setup:

1. [**Tool setup**](https://github.com/f5devcentral/f5-bd-gslb-tool/wiki/Tool-setup). The tool just requires to gather some details from your existing infrastructure.
2. [**Tool usage**](https://github.com/f5devcentral/f5-bd-cloudservices-gslb-tool/wiki/Tool-usage). Overall operation, sample usage and description of the commands.

At this point you can test the tool, without changing your DNS infrastructure, you can do this later on at any time when you are happy with GSLB Tool.

3. [**DNS infrastucture setup**](https://github.com/f5devcentral/f5-bd-cloudservices-gslb-tool/wiki/DNS-Infrastucture-setup). Once you have tested the tool you will need to setup your existing DNS to take advantage of F5 CloudServices' GSLB feature.

For additional customizations, please check out the pages with the name **Additional Info** of the sidebar on the right.
