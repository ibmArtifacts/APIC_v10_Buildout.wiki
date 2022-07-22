NOTE: Please use the [Network Assignment Template](https://github.com/ibmArtifacts/APIC_v10_Buildout/wiki/Network-Assignment-template) to establish all APIC subsystem endpoints before starting this section.

# 1. APICv10 Buildout Commands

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
- Create a hashed password to be used later in the *default-password* section: `openssl passwd -1 input_default_password`
- Create the ssh key pair to be assigned to the *ssh-keyfiles* section and input the file location. Here's [how to create ssh key pairs using puttyGen](https://www.ssh.com/academy/ssh/putty/windows/puttygen)

## Start by creating the project:  
```
apicup init myProject
cd myProject
```  
![image](https://user-images.githubusercontent.com/66093865/146126484-76efc3f7-42d6-412b-9a81-c11a7c282779.png)


### Creating the ISOs (APIC configurations)
Update the inputs from the commands below for your environment and run the commands inside the myProject directory.

### 1a. Management subsystem:  
```  
apicup subsys create mgmt management
apicup subsys set mgmt deployment-profile=[n1xc4.m16 or n3xc4.16]
apicup subsys set mgmt license-use=[nonproduction or production]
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
apicup hosts create mgmt input_vm_hostname input_hd_password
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
apicup subsys set analyt deployment-profile=[n1xc4.m16 or n3xc4.16]
apicup subsys set analyt license-use=[nonproduction or production]
apicup subsys set analyt analytics-client=input_analytics_client_url
apicup subsys set analyt analytics-ingestion=input_analytics_ingestion_url
apicup subsys set analyt search-domain=input_search_domain
apicup subsys set analyt dns-servers=input_dns
apicup subsys set analyt ssh-keyfiles="input_public_key_directory"
apicup subsys set analyt default-password="input_default_password"
apicup hosts create analyt input_vm_hostname input_hd_password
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
apicup subsys set port deployment-profile=[n1xc4.m16 or n3xc4.16]
apicup subsys set port license-use=[nonproduction or production]
apicup subsys set port portal-admin=input_portal_admin_url
apicup subsys set port portal-www=input_portal_www_url
apicup subsys set port search-domain=input_search_domain
apicup subsys set port dns-servers=input_dns
apicup subsys set port ssh-keyfiles="input_public_key_directory"
apicup hosts create port input_vm_hostname input_hd_password
apicup iface create port input_vm_hostname eth0 input_vm_ip/input_subnet input_default_gateway
apicup subsys get port --validate
```  
After validating everything is successful, create all the artifacts (ISO will be created within the mgmtplan-out directory) with the following command:  
![image](https://user-images.githubusercontent.com/66093865/146126649-b9ab9ed1-e581-4ded-93c6-680b6ce3891d.png)
  
```  
set PATH="c:\Program Files (x86)\cdrtools";%PATH%
apicup subsys install port --out portplan-out
```  
  
# 2. Deploying APIC OVAs with ISOs
This section will showcase deploying the APIC OVAs and adding the ISOs to the cdrom of each APIC subsystem.  

### 2a. Management OVA Deployment
1. Log into vCenter/vSphere and navigate to the VMs and Templates section.  
![image](https://user-images.githubusercontent.com/66093865/146127345-5e640cab-15aa-479e-b469-e6c681b8cfd8.png)  

2. Click Action and select "Deploy OVA Template".  
![image](https://user-images.githubusercontent.com/66093865/146127463-2ff55d87-6c02-423c-86ad-0552a07ff15e.png)  

3. Click on the "Local file" radio button and selec tthe OVA file (note: you may have a zip, and within the zip will contain the .ova file).  
![image](https://user-images.githubusercontent.com/66093865/146127756-2a6d3ab1-36ed-4ff0-9700-7a35da2cc779.png)  

4. Name the Virtual machine name, and click Next.  
5. In the Select a name and folder, create a folder for yourself and select that for the next steps.  
6. In the Select a computer resource, select the resource which APIC should use with your ESX layer.  
![image](https://user-images.githubusercontent.com/66093865/146128057-750d5550-de9e-4554-a8b1-0ad3b1d899c3.png)  

7. Click Next to review the details from the template.  
![image](https://user-images.githubusercontent.com/66093865/146128137-79c314ec-8d71-43dd-b45d-d82d6fbfd6c3.png)  

8. Click Next again to select configuration and select the t-shirt size required for your environment.  
![image](https://user-images.githubusercontent.com/66093865/146128218-fce97e28-81a1-4856-9de4-124d8787a6ca.png)  

9. Click Next to select the storage. The recommended storage is Thick provisioning despite the diagram.  
![image](https://user-images.githubusercontent.com/66093865/146128394-785dd877-297e-48c3-88f8-b7233c7caf1b.png)  

10. Click Next to select the VM network for APIC networking zone.  
![image](https://user-images.githubusercontent.com/66093865/146128504-57c78ee6-668d-475e-a515-cc2169ab9d99.png)  

11. Click Next and change the customize template if needed. The Management subsystem requires at least 200 GB of disk space.  
![image](https://user-images.githubusercontent.com/66093865/146128737-63353a6a-81ed-44dd-9db8-e66db048b5d6.png)  

12. Once completed, review the "Ready to complete" section and click finish to deploy the VM.

13. While waiting for the VM to uplaod and deploy, upload the the mgmtplan-out ISO created from the instructions in the previous section of this document into the vSphere storage.  
![image](https://user-images.githubusercontent.com/66093865/146129190-10fe855b-c3ea-4b4b-b838-00e23b0545c4.png)  

14. Once uploaded, use the ISO in the cdrom by going back to the VMs and Templates section.  
![image](https://user-images.githubusercontent.com/66093865/146129373-53919a27-c5dc-49a3-a9a9-587624305341.png)  

15. Locate the management OVA that has been uploaded and deployed. Drop down the Actions and click on the Edit Settings...  
![image](https://user-images.githubusercontent.com/66093865/146129581-5b5920f0-72db-4fa7-af47-c002bd6790f6.png)  

16. In the CD/DVD section, open, and drop down the properties to select Datastore ISO File, and click Browse... to select the ISO file that was just uploaded to the datastore. Enable the "**Connect At Power On**". Click Ok to commit the settings and Power On the VM.
![image](https://user-images.githubusercontent.com/66093865/146129825-1bc8968e-961d-477d-ae90-22d2d3f28ce0.png)  

Follow the same directions for the analytics and portal OVAs.
  
  
# 3. Validating APIC post deployment and Initial Configurations  
Once each subsystem has completed deploying and have been powered on, you can log into them to check the status.  

### 3a. Validate Management Subsystem and Initial Configurations 
1. Open putty and set the private key of your management server as shown in the diagram below. This is the SSH key pair created in the prerequisites section. Then log in with user: **apicadm**. Then the system will prompt you to enter the password used in the *apicup subsys set mgmt default-password*.  
![image](https://user-images.githubusercontent.com/66093865/146130370-b47a80ee-de8c-451e-9301-97c768146642.png)  

2. Once logged in validate that all the services are up and running for the management with ```sudo apic status``` similar to what is shown in the diagram below.  
![image](https://user-images.githubusercontent.com/66093865/146130728-d6f1a94f-3940-4b7f-b892-170a721d9ae3.png)  

3. Log into the Cloud Manager (CM) UI at *https://<span></span>your-cloud-admin-ui-url/admin* with the initial credentials **admin / 7iron-hide**. You'll be asked to input an email and change the password after logging in.   
![image](https://user-images.githubusercontent.com/66093865/146131062-5c93c80b-eaa5-4a71-943e-67e921e390f3.png)  

4. Once the email and password is changed, you will be redirected to the main CM home page.  
![image](https://user-images.githubusercontent.com/66093865/146131245-d129ef5b-fec6-4d88-a712-46d38e01452a.png)  

5. Ensure you add the SMTP so you could start adding users and creating provider organizations. Navigate to the Resources > Notifications section and Create a SMTP connection.
![image](https://user-images.githubusercontent.com/66093865/146131530-a0afe6c2-6913-4d1f-a6cc-5530a1721ae9.png)  

6. Once the SMTP is completed, assign the smtp object to be used in the notification section of the settings. Navigate to Settings > Notifications and add the SMTP to the Email Server section.  
![image](https://user-images.githubusercontent.com/66093865/146131828-a593aac0-c8f7-4739-90b9-64b8bf324bd8.png)  

### 3b. Validate Analytics Subsystem
1. Similarly to validating the management subsystem, open putty, set the SSH private key, and log into the analytics server with **apicadm**.  
![image](https://user-images.githubusercontent.com/66093865/146132798-2af5d384-28eb-49ba-a9b9-55cb699f9c38.png)  

2. Then run the ```sudo apic status``` and if you get something like the following, the subsystem has been installed successfully.
![image](https://user-images.githubusercontent.com/66093865/146133148-f014a3e0-ed12-48de-a4c6-f1b8e89a5132.png)  

To use the analytics subsystem, it must be onboarded to the APIC CM topology, which will be documented later.  

### 3c. Validate Portal Subsystem and Initial Configurations  
1. Similarly to validating the management subsystem, open putty, set the SSH private key, and log into the portal server with **apicadm**.
![image](https://user-images.githubusercontent.com/66093865/146134058-c7c829d3-1de5-46c7-a82f-031a125e4043.png)  

2. Once logged in, issue the ```sudo apic status``` command to validate you have something like the following.  
![image](https://user-images.githubusercontent.com/66093865/146134305-4e8fc626-a187-4582-93e7-13a433183b01.png)



