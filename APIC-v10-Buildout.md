# APICv10 Buildout Commands

The purpose of the follow details are to simplify the instructions to build out the apiconnect-up-v10.yml file and ISO files for APIC v10 installation. 
  
More details to each command may be found in their perspective documentations:  
[Configuring the Management subsystem](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=subsystem-deploying-management-ova-file)  
[Configuring the Analytics subsystem](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=subsystem-configuring-analytics)  
[Configuring the Developer Portal subsystem](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=portal-configuring-developer-subsystem)  

Prerequisites:
- If on Windows, ensure cygwin/openssl, putty/puttygen, and cdrtools are installed:
	- cygwin/openssl will be used to created a [hashed password](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=connect-requirements-initial-deployment-vmware#overview_vmware_reqs__hashed_pwd)  
	- putty/puttygen will be used to create ssh key pairs to secure and log into the vms.
	- cdrtools will be used to create the isos files.
- Create a hashed password to be used later in the *default-password* section: `openssl passwd -1 input_password`
- Create the ssh key pair to be assigned to the *ssh-keyfiles* section and input the file location. Here's [how to create ssh key pairs using puttyGen](https://www.ssh.com/academy/ssh/putty/windows/puttygen)

## Start by creating the project:  
```
apicup init myProject
cd myProject
```  
![image](https://user-images.githubusercontent.com/66093865/146126484-76efc3f7-42d6-412b-9a81-c11a7c282779.png)


### 1. Creating the ISOs (APIC configurations)
Update the inputs from the commands below for your environment and run the commands inside the myProject directory.

### 1a. Management subsystem:  
```  
apicup subsys create mgmt management
apicup subsys set mgmt deployment-profile=[n1xc4.m16 or n3xc4.16]
apicup subsys set analyt license-use=[nonproduction or production]
apicup subsys set mgmt search-domain=input_search_domain
apicup subsys set mgmt dns-servers=input_dns
apicup subsys set mgmt platform-api=platform_url
apicup subsys set mgmt consumer-api=consumer_url
apicup subsys set mgmt cloud-admin-ui=input_cm_url
apicup subsys set mgmt api-manager-ui=input_apim_url
apicup subsys set mgmt hub input_hub_url
apicup subsys set mgmt turnstile input_turnstile_url
apicup subsys set mgmt ssh-keyfiles="input_public_key_directory"
apicup subsys set mgmt default-password="input_default_password"
apicup hosts create mgmt input_vm_hostname input_password
apicup iface create mgmt input_vm_hostname eth0 input_vm_ip/input_subnet input_default_gateway
apicup subsys get mgmt --validate
```  
A successful validation of all the inputs should look like the following:  
![image](https://user-images.githubusercontent.com/66093865/146126458-3c0b9368-c176-41da-9e14-cfa33c0311a0.png)

  
After validating everything is successful, create all the artifacts (ISO will be created within the mgmtplan-out directory) with the following command:
```  
set PATH="c:\Program Files (x86)\cdrtools";%PATH%
apicup subsys install mgmt --out mgmtplan-out
```  

### 1b. Analytics subsys:
```  
apicup subsys create analyt analytics
apicup subsys set analyt deployment-profile={n1xc4.m16 or n3xc4.16]
apicup subsys set analyt license-use=[nonproduction or production]
apicup subsys set analyt analytics-client=input_analytics_client_url
apicup subsys set analyt analytics-ingestion=input_analytics_ingestion_url
apicup subsys set analyt search-domain=input_search_domain
apicup subsys set analyt dns-servers=input_dns
apicup subsys set analyt ssh-keyfiles="input_public_key_directory"
apicup subsys set analyt default-password="input_default_password"
apicup hosts create analyt input_vm_hostname input_password
apicup iface create analyt input_vm_hostname eth0 input_vm_ip/input_subnet input_default_gateway
apicup subsys get analyt --validate
```  
A successful validation of all the inputs should look like the following:  
![image](https://user-images.githubusercontent.com/66093865/146126396-e6e892f7-9778-4d56-98bf-2b08b0d41a68.png)
  

After validating everything is successful, create all the artifacts (ISO will be created within the mgmtplan-out directory) with the following command:  
```  
set PATH="c:\Program Files (x86)\cdrtools";%PATH%
apicup subsys install analyt --out analytplan-out
```  

### 1c. Portal subsys:
```  
apicup subsys create port portal
apicup subsys set port deployment-profile={n1xc4.m16 or n3xc4.16]
apicup subsys set port license-use=[nonproduction or production]
apicup subsys set port portal-admin=input_portal_admin_url
apicup subsys set port portal-www=input_portal_www_url
apicup subsys set port search-domain=input_search_domain
apicup subsys set port dns-servers=input_dns
apicup subsys set port ssh-keyfiles="input_public_key_directory"
apicup hosts create port input_vm_hostname password
apicup iface create port input_vm_hostname eth0 input_vm_ip/input_subnet input_default_gateway
apicup subsys get port --validate
```  
After validating everything is successful, create all the artifacts (ISO will be created within the mgmtplan-out directory) with the following command:  
![image](https://user-images.githubusercontent.com/66093865/146126649-b9ab9ed1-e581-4ded-93c6-680b6ce3891d.png)
  
```  
set PATH="c:\Program Files (x86)\cdrtools";%PATH%
apicup subsys install port --out portplan-out
```  
  
  
You may continue in part [2. Deploying APIC OVAs with ISOs](https://github.com/liamlynk/apicup_apic_v10_buildout/blob/main/2.Deploying_APIC_OVAs_with_ISOs.md)
