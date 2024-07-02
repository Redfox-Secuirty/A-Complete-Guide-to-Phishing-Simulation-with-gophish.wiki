# **What is Phishing?**
 
Phishing is a social engineering attack used to obtain user information such as login credentials and credit card information. It happens when a malicious actor pretends to be someone or something trustworthy to trick a victim into opening an email, IM, or text message. 

## **Scenario**
 
Consider a small business with 30 employees that use Outlook or G-Suite for email, a leading email filtering technology to analyze the content of incoming emails, and a well-known EDR on each endpoint. 

Yes, it is possible and interesting to spend some time looking for a way to circumvent a specific email filtering solution, ensuring that your macro-infected Word document avoids modern EDRs and installs persistent malware on the target endpoint. 

But first, let us determine how thin the iceberg we are walking on is: 

The EDR/email filtering solution may continue to block the payload. 

The alerts for “Enable Content” may alarm the end user. 

Even if we can successfully install our persistence, it must choose the correct method to “phone home” to the C2 without being blocked by Proxy, Firewall, or raising suspicions. 

Word macros accessed in OneDrive via the browser are unlikely to execute. 

## **What is evilginx2?**
 
The evilginx2 framework is a complex Golang Reverse Proxy that allows victims to be proxied against legitimate services while recording credentials and authentication sessions. The sessions collected can then be used to authenticate victim accounts while avoiding 2FA safeguards fully. 

Furthermore, in “Cloud-oriented” enterprises like the one described above, a session with a key cloud provider can frequently result in access to sensitive shared folders, organizational data, and even VPN connection details, granting access to the internal corporate network. 

evilginx2 employs the reverse proxying concept to efficiently route traffic between phished users (e.g., targeted employees) and legitimate websites (e.g., authentication providers). 

It also includes TLS termination capabilities similar to those found in Burp Suite, which means that the user viewing the evilginx2 URL will see green-lock HTTPS browsing while the evilginx2 server decrypts that data and establishes its own new HTTPS connection with the target website. 

Because of this positioning, evilginx2 can act as a man-in-the-middle and obtain raw credential information without requiring the attacker to clone fake sites or perform heavy lifting. Aside from managing the server, the majority of the configuration is contained in the evilginx2 YAML files, which instruct it on how to behave on a per-domain basis. 

### **Tools to Install**
  
> * Route53 (Domain Registration) 

> * AWS EC2 Instance 

> * gophish 

> * evilginx2

> * Mailgun

### **Setting up Amazon EC2**
 
First, Login into AWS Console. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/b3946ffd-bd1a-4997-81ca-2224b9516a18)

Next, search for the EC2 service. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/53bfa1f4-e360-48b6-83e2-33aee7c5ebf1)

Click on “Launch Instance”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/fa5b5c10-ad83-4ac0-836c-3017ab94dcef)

Select Ubuntu Server (Free tier eligible) and continue as shown below. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/167a67ba-26d9-418e-9f1f-6b071d741031)

Next, for “Instance type” select “t2.micro”, which is available for free. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/9b6c63f9-117b-4e4e-bf98-1191855feeff)

**Note:** It prompts the user to generate or use an existing private key for SSH access to the Ubuntu system. 

Click on “Create a new key pair” and give it a suitable name.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/7272c160-5e21-449b-aa24-e515e75c0677)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/dd5c01db-fac5-4af1-afa5-c43035838e8d)

Note that the key pair will be downloaded automatically.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/934457c5-56dd-4e82-8136-b3accdebb7cf)

Launch the instance after downloading the private key file. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/da4a73b7-238a-4216-a4ca-5ad78ad527ae)

## **Configuring a Custom Security Group**
 
From EC2 Dashboard, select the Security Group under Network & Security tab. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/c1a56166-2fef-46f1-9d5a-65464fc40490)

Now click on “Create security group”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/9d7d5999-7399-435d-a247-617535cf513d)

Enter the “Basic Details”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/b56e6447-a9cf-4406-848c-e418d0e38192)

As can be seen below, add the following Inbound Rules for SSH, DNS, HTTP, HTTPS, and gophish. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/ecc5c228-c728-42e6-bd5b-c164d9461ea5)

As can be seen below, a new Security Group (Testing) has been created successfully. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/b32ce37c-45f4-4cf0-a68f-e255c0983154)

This newly created Security Group must now be assigned to the Ubuntu EC2 instance. 

Next, Click on Navigate to Instances -> Right-click on an EC2 Instance -> Security –> Change security groups

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/f71ad847-d01e-4310-8d66-cf76f5950966)

Remove the default Security Group (launch-wizard-3). 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/fd6f2c1d-d314-45e2-afbd-ceec3a248247)

Select the newly created security group from the drop-down menu. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/af5a49d8-ae40-4014-8002-920705c5bf9a)

To save the changes, click on the “Save” button. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/ec527353-d09f-4948-b63a-ef1b64b74199)

Next, right-click on an EC2 instance and select “Connect”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/5e988d14-db12-4d3a-b679-069f93ce051a)

Now click on “Connect”. This will redirect you to a web terminal session on our EC2 instance.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/99b589e1-9def-466e-9fde-7e919bb60e80)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/acf6f72b-70ad-41b1-8c7d-e643f046f53c)

## **Installing gophish**
 
gophish is a free and open-source phishing toolkit for enterprises and penetration testers. It enables the rapid and easy setup and execution of phishing interactions and security awareness training. Simply run to build gophish from source. 

`git clone https://github.com/gophish/gophish.git`  

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/96ea9fa7-b6ae-416d-81bd-2305752092e4)

Navigate to the project’s source directory. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/2bfbc681-de6f-43aa-962b-71cfee10bdd5)

Then, execute go build. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/50ab141a-fe39-4ec5-8003-fcd95ff4f3c9)

Following that, you should have a binary named gophish in your current directory. 

Replace 127.0.0.1:3333 with 0.0.0.0:3333 in the configuration file. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/f64eb241-e71a-453c-856b-aa8c8994691e)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/df861bb8-94a4-4a37-9e4b-ce9b679545ee)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/f79245cd-4129-44b9-ad22-d7812b1cc8da)

Execute the gophish file by using this command

`sudo ./gophish` 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/a578a3df-511b-4f8e-aea4-516bd43a5a43)

Now enter the ec2 instant IP address with the port number 3333. To access the gophish dashboard, go to https://ipaddress:3333 (be sure to include the https://).

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/a9478c20-5bb4-4f4c-9adc-03d8043f2cda)

The password will be displayed in the terminal. 

Let us now login to the gophish server.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/0fa8ca17-d92c-4544-9e0a-a0480c3f867c)

### **Setting up Mail Server**
 
Create an account with MailGun. 

Note: Only If the credit card verification is successful, Mailgun will allow you to add domains.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/5dfcd6c2-bc9c-46b6-bd63-7b56b8b416e3)

Navigate to Sending -> Domains, as seen below. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/7e8c95de-9ab5-44ee-8143-3a17470180d7)

Add new domain in the “Domain name” field. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/6e070117-e91d-4fcb-823e-520c16146ca6)

For sending emails, we must add the DNS record. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/86bd4d42-0315-4cdf-a19f-892918ff964f)

Verify the server after adding this DNS record to the Domain DNS server. 

You will see a green tick after adding the DNS record in the domain config. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/5f6fbb72-484a-464a-9f07-63c95175218e)

Let us now configure gophish using Mailgun. 

## **Integrating Mailgun with gophish**
 
Creating SMTP Credentials 

Mailgun requires DNS verification for the domain. 

Select SMTP from the domain settings.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/2895b9af-fb24-4ada-9b59-b37b35f8d716)

Click on Reset Password and then the password will get copied to the clipboard. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/25e0b752-578d-4eb0-96bd-411915080eec)

Now go to the gophish application and navigate to “Sending Profiles”.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/1f13e47f-38da-48e2-ba6b-89700f7064a7)

Now, select “New Profile”, enter your SMTP login and password, and send a test email. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/3cf7a2bf-8e67-4cf1-8777-1932311be5a1)

The next step is to send a test email. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/adb50a4f-73a8-46e7-971f-c5650b5612f9)

This is how the test mail will look like. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/0ab5cebc-d6ff-446c-bdb2-c9636b3075e4)

### **Setting up evileginx2** 

Install evilginx2 using the following command. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/7ff58412-7700-403d-a371-519df2483f41)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/c48da7d0-2363-4d32-b7d7-5f7446694dc6)

You can now launch evilginx2 from the local directory as follows: 

`sudo ./bin/evilginx -p ./phishlets/`  

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/1fa8c49f-bf49-4c56-b5a0-3bc48a486046)

Configure the domain name and IP address.  

`config domain testdomain.com #the domain you bought for phishing  `
`config ip <IP> #ec2 public Ip address `

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/5c4a76fe-94ee-4c7a-af5e-1626784d4269)

Navigate to Route53 and create a few ”A records” as shown below. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/e902e8e2-1c97-4170-8944-5646829c243e)

Next, we need to configure the Office365 phishlet to match our domain: 

To add the phishlets. 

`phishlets hostname o365 microsoft.testdomain.com`
 
To enable the o365 phishlets. 

`phishlets enable o365` 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/54f770df-dda8-4599-94f2-bf3b4883e6d9)

We can verify if the phishlet has been enabled by typing phishlets again: 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/c8cbb0a6-72d2-49a8-b01d-24283a4b5ca3)

We now need a link that the victim clicks on, in evilginx2, the term for the link is “Lures”. 

Create lures and generate URLs using the following command. 

`lures create o365 # You will receive a lures ID after running this command: `
`lures get-url 0` 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/91d4e3a8-a89f-459a-b1e0-687334828c88)

Our phishlet is now active and can be accessed by the URL https://login.microsoft.testdomain.com/nvsgkSRr. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/1f251da5-7428-4c85-a849-cb6667eabb1e)

When a victim inputs valid credentials, those credentials are recorded in the logs. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/38227821-cd83-4a6f-ad6e-c439ddbd917f)

Next, type “sessions”. This lists all captured sessions.

`sessions # list all captured sessions`

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/8c2628c6-3c0d-4ed6-8ec6-046fbb63e20b)

### **Running a gophish campaign** 

Log in to your gophish application. 

Go to “Users & Groups” and click on “New Group”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/a62a40c0-ea71-4727-898f-2e02d15d7e90)

Enter the details of the targeted audience along with the email address. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/6ed45273-94df-4dba-adcc-f067f4f2613b)

Next step is to create an email template. 

Click on Email Templates -> New Template. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/f28c024e-7f8e-4e89-9854-f7a8c5b12099)

Give the template a suitable name and create a custom page as shown below.

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/d60abadf-83a9-4402-a03d-6789287e6158)

Click on “Save Template”. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/b37455b6-ee80-4700-8c98-8dd082af84c0)

Navigate to Campaigns -> New Campaign. 

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/654fd81f-c85c-408e-9c79-cfab8eae02fa)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/f09f2b68-8c00-42e1-9e06-7c136c802ab2)

![image](https://github.com/Redfox-Secuirty/A-Complete-Guide-to-Phishing-Simulation-with-gophish/assets/173128884/edb6bbde-3a7d-47ca-9c4d-1501901c0c55)

Once the target users submit their credentials, the evilginx2 sessions can be watched and used to replay the cookie sessions through the browser. It may take a few minutes for the victim to notice the malicious email in their inbox. When the phishing campaign begins, you should be transferred to a page that displays the campaign’s outcomes. You have completed all of your tasks, and all you can do now is wait and hope that one of your emails gets opened by a victim. If the email was sent successfully, the victim should be able to receive it. Remember that spam filters and other email defences may attempt to block your emails or tell a system administrator that your email appears suspect. If this happens, experiment with less suspicious email templates, payloads, landing pages, and sending profiles. 

Before delivering their best payloads, most penetration testers will try to investigate their target’s phishing mitigations by sending simple payloads to see if they are blocked. For example, they may send a few test emails to see if macro-enabled Word or Excel files, malicious links, or custom binaries are banned. Whether particular payloads are being prohibited by your target’s email server, you can see if there is any way to get around these defences. If you want to adopt this method, you should create numerous email templates for each sort of test. 

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. With a combination of data-driven, research-based, and manual testing methodologies, we proudly deliver robust security solutions.

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/), if you want to excel in the field of cybersecurity.”
