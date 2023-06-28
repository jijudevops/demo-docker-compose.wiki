Welcome to the demo-docker-compose wiki!

************************************************************************************************
************************************************************************************************
Ansible playbook for looking into disk partitions
Yes, you can use Ansible to automate the process of retrieving disk partitioning information on Ubuntu. Here's an example playbook that demonstrates how to accomplish this:

--- 
- name: Get disk partitioning information 
   hosts: your_target_host 
   gather_facts: true 
   become: true 
   tasks: 
     - name: Install required packages 
        apt: 
  	       name: util-linux, gdisk 
             state: present 
	- name: Display partition table using fdisk 
   	  command: fdisk -l 
        register: fdisk_output 
        changed_when: false 
        failed_when: false 
     - name: Display disk information using lsblk 
        command: lsblk 
        register: lsblk_output 
        changed_when: false 
       failed_when: false 
	- name: Debug fdisk output 
        debug: 
            var: fdisk_output.stdout_lines 
      - name: Debug lsblk output 
        debug: 
            var: lsblk_output.stdout_lines


************************************************************************************************
************************************************************************************************
Network setting in ubuntu LTS higher version
Certainly! Here's an updated version of the playbook that includes configuring /etc/hosts and /etc/resolv.conf and displays the hostname, DNS configuration, and IP addresses on the screen:

--- 
- name: Configure network settings 
   hosts: your_target_host 
   gather_facts: true 
   become: true 

   tasks: 
     - name: Set static IP address 
        copy: 
          dest: /etc/netplan/01-network-config.yaml 
          content: | 
          	network: 
			version: 2 
			renderer: networkd 
			ethernets: 
				eth0: 
					dhcp4: no 
					addresses: 
						- 192.168.1.10/24 
					gateway4: 192.168.1.1 
                  			nameservers: 
						addresses: 
							- 8.8.8.8 
							- 8.8.4.4 
		notify: Apply network configuration 
	- name: Set hostname 
	   hostname: 
			name: your_hostname 
	   notify: Apply hostname 
handlers: 
	- name: Apply network configuration 
	   shell: netplan apply 
	- name: Apply hostname 
	   shell: hostnamectl set-hostname {{ inventory_hostname }} 
	- name: Display hostname, DNS, and IP addresses 
	   command: | 
			echo "Hostname: $(hostname)" 
			echo "DNS configuration:" 
			cat /etc/resolv.conf 
			echo "IP addresses:" 
			ip addr
************************************************************************************************
************************************************************************************************
check when The absence of the renderer field in your Netplan configuration file and the unavailability of the systemd-resolve --status command indicate that there might be differences in the version or configuration of your Ubuntu system.
1. Check NetworkManager: systemctl status NetworkManager  Check systemd-networkd: systemctl status systemd-networkd  systemd-resolve --status


In Ubuntu, the /etc/resolv.conf file is usually generated dynamically by various network management services, such as NetworkManager or systemd-resolved, during system startup or network configuration changes. To prevent the /etc/resolv.conf file from being modified, you can take the following steps:
1. NetworkManager:
    * If you are using NetworkManager, create a new file called /etc/NetworkManager/conf.d/99-lock-resolv.conf: sudo nano /etc/NetworkManager/conf.d/99-lock-resolv.conf 
    * Add the following line to the file: [main] dns=none 
    * Save the file and exit the editor.
    * Restart the NetworkManager service: sudo systemctl restart NetworkManager 
2. systemd-resolved:
    * If you are using systemd-resolved, create a new file called /etc/systemd/resolved.conf.d/lock-resolv.conf: sudo nano /etc/systemd/resolved.conf.d/lock-resolv.conf 
    * Add the following line to the file: [Resolve] DNSStubListener=no 
    * Save the file and exit the editor.
    * Restart the systemd-resolved service: sudo systemctl restart systemd-resolved   Note that this solution assumes you are using either NetworkManager or systemd-resolved as the network management service. If you are using a different network management service or a custom setup, the steps may vary.
************************************************************************************************
************************************************************************************************
/etc/hostname:
/etc/network/interfaces:
/etc/netplan/
/etc/resolv.conf:
/etc/hosts:
/etc/sysctl.conf:
/etc/nsswitch.conf:

nslookup:
dig:
host:
whois:
************************************************************************************************
******************************************************************************
Certainly! Here's an example of an Ansible playbook to install GitLab 16.1 EE (Enterprise Edition) on Ubuntu 22.04:

--- 
- name: Install GitLab EE 
   hosts: all 
   become: true 
   tasks: 
  	- name: Create GitLab user
         user:
        	 name: git
        	 shell: /bin/bash
        	 comment: GitLab user
        	 system: yes
    - name: Update apt cache 
       apt: 
           update_cache: yes 
    - name: Install dependencies 
       apt: 
		name: ['curl', 'openssh-server', 'ca-certificates', 'postfix'] 
	- name: Download GitLab package 
	   get_url: 
            url: "https://packages.gitlab.com/gitlab/gitlab-ee/packages/ubuntu/focal/gitlab-ee_16.1.0-ee.0_amd64.deb" 
           dest: /tmp/gitlab-ee.deb 
      - name: Install GitLab package 
         apt: 
            deb: /tmp/gitlab-ee.deb 
            state: present

      - name: Install PostgreSQL
      	apt:
        		name: ['postgresql', 'postgresql-contrib']
        		state: present

 	- name: Configure GitLab to use PostgreSQL
     	   lineinfile:
        	path: /etc/gitlab/gitlab.rb
        	regexp: '^#?external_url'
        	line: "external_url 'http://your-gitlab-domain.com'"
        	state: present
  	- name: Reconfigure GitLab 
        command: gitlab-ctl reconfigure
ansible-playbook -i inventory_file gitlab-install.yml
************************************************************************************************
******************************************************************************


To set up the network using Ansible with systemd-resolved and configure files like /etc/hosts, /etc/resolv.conf, and apply the network plan, you can create an Ansible playbook with the following YAML structure:

--- 
	- name: Configure Network 
	   hosts: your_hosts # Specify the hosts where you want to apply the network configuration 
         tasks: 
		- name: Update /etc/hosts 
               lineinfile: 
			path: /etc/hosts
		       line: "{{ ansible_eth0.ipv4.address }} your_hostname" # Modify as per your requirements 
       	  become: true # Run the task with sudo/root privileges 
	- name: Configure systemd-resolved 
	   lineinfile:
		 path: /etc/systemd/resolved.conf 
		 line: | 
			DNS=your_dns_servers 
			DNSStubListener=yes 
	   become: true 
	- name: Update /etc/resolv.conf 
	   lineinfile: 
		path: /etc/resolv.conf 
		line: "nameserver your_dns_servers" # Modify as per your DNS server(s) 
	   become: true 
	- name: Apply network plan 
	   shell: netplan apply # Assuming you are using netplan for network configuration 
	   become: true

************************************************************************************************
************************************************************************************************
Certainly! Here's an example playbook that covers creating an SSH service, setting up its configuration, and starting and enabling the service:

--- 
 - name: Configure SSH Service 
    hosts: your_hosts # Specify the hosts where you want to configure SSH 
    tasks: 
	- name: Install OpenSSH server 
	   apt: 
		name: openssh-server # Adjust package name based on your OS (e.g., yum for CentOS) 
		state: present 
		become: true 
 - name: Copy SSH configuration file 
    copy: 
        src: /path/to/your/ssh_config 
        dest: /etc/ssh/sshd_config 
        owner: root 
        group: root 
        mode: '0644' 
    become: true 
 - name: Restart SSH service 
    service: 
       name: sshd 
       state: restarted 
    become: true 
  - name: Enable SSH service on boot 
     service: 
         name: sshd 
         enabled: yes 
         become: true
************************************************************************************************
************************************************************************************************

Sure! Here's a list of common configuration files and settings to check in both Ubuntu and CentOS:
Ubuntu:
1. Network Configuration:
    * Network interfaces: /etc/network/interfaces
    * Network manager: /etc/NetworkManager/NetworkManager.conf
2. SSH Configuration:
    * SSH server configuration: /etc/ssh/sshd_config
3. Firewall Configuration:
    * Uncomplicated Firewall (UFW): /etc/ufw/ufw.conf
4. System Services:
    * Systemd service units: /etc/systemd/system
5. Package Repositories:
    * APT package sources: /etc/apt/sources.list and files in /etc/apt/sources.list.d/
6. Apache Web Server:
    * Apache configuration: /etc/apache2/apache2.conf and /etc/apache2/sites-available/
7. MySQL/MariaDB Database Server:
    * MySQL configuration: /etc/mysql/mysql.conf.d/mysqld.cnf
CentOS:
1. Network Configuration:
    * Network interfaces: /etc/sysconfig/network-scripts/ifcfg-*
2. SSH Configuration:
    * SSH server configuration: /etc/ssh/sshd_config
3. Firewall Configuration:
    * FirewallD: /etc/firewalld/firewalld.conf
4. System Services:
    * Systemd service units: /etc/systemd/system
5. Package Repositories:
    * YUM package repositories: /etc/yum.repos.d/
6. Apache Web Server:
    * Apache configuration: /etc/httpd/conf/httpd.conf and /etc/httpd/conf.d/
7. MySQL/MariaDB Database Server:
    * MySQL configuration: /etc/my.cnf or /etc/mysql/my.cnf

************************************************************************************************
************************************************************************************************
To configure PostgreSQL as the database for GitLab, you can follow these steps:
1. Install PostgreSQL:  sudo apt update && sudo apt install postgresql
2.  sudo -u postgres psql.
3. Create the Database:
  CREATE DATABASE gitlabhq_production;.
1. Create the User:
    * CREATE USER gitlabuser WITH ENCRYPTED PASSWORD 'password';. 
2. Grant Permissions:
    *  GRANT ALL PRIVILEGES ON DATABASE gitlabhq_production TO gitlabuser;.
3. Configure GitLab:
    *  /etc/gitlab/gitlab.rb, and on CentOS, it is typically at /etc/gitlab/gitlab.rb.
    * Find the gitlab_rails['db_adapter'] configuration line and set it to postgresql. Uncomment the line if necessary.
    * Locate the gitlab_rails['db_host'], gitlab_rails['db_port'], gitlab_rails['db_username'], and gitlab_rails['db_password'] lines, and update them with the appropriate values:
        * db_host: Set it to 127.0.0.1 or the IP address of your PostgreSQL server.
        * db_port: Set it to the port number on which PostgreSQL is listening (default is usually 5432).
        * db_username: Set it to the username you created (e.g., gitlabuser).
        * db_password: Set it to the password you specified for the user.
4. Save the configuration file and exit the editor.
5. Reconfigure GitLab:
    * Run the command sudo gitlab-ctl reconfigure to apply the configuration changes and reconfigure GitLab.
PostgreSQL should now be configured as the database for GitLab. Remember to adjust the configuration and file paths according to your specific system.
************************************************************************************************
******************************************************************************
sudo service postgresql status or sudo systemctl status postgresql 
sudo systemctl status postgresql-<version>
sudo service postgresql start or sudo systemctl start postgresql.
sudo -u postgres psql
psql -U <username> -d <database>
postgres=#
* CREATE TABLE test_table (id SERIAL, name VARCHAR(100));. This will create a table named test_table with two columns: id and name.
* Insert a record into the table using the command INSERT INTO test_table (name) VALUES ('Test Record');.
* Retrieve the inserted record by running SELECT * FROM test_table;. Verify that the record is returned correctly.
* 
how to uninstall gitlab from ubuntu server complete means including everything that gitlab have install 
sudo gitlab-ctl stop
sudo apt-get remove --purge gitlab*
sudo rm -rf /etc/gitlab
sudo rm -rf /var/opt/gitlab
sudo rm -rf /var/log/gitlab
sudo deluser gitlab
sudo delgroup gitlab
sudo -u postgres psql -c "DROP DATABASE IF EXISTS gitlabhq_production;"
sudo -u postgres psql -c "DROP USER IF EXISTS gitlab;"
sudo apt-get autoremove --purge

/etc/gitlab, /var/opt/gitlab, and /var/log/gitlab are no longer present. Additionally, ensure that the GitLab services are no longer running by running sudo gitlab-ctl status. It should show that the services are not found.

sudo gitlab-ctl stop
sudo dpkg -P gitlab
sudo apt remove gitlab-ce
sudo rm -rf /etc/gitlab
sudo rm -rf /var/opt/gitlab
sudo rm -rf /var/log/gitlab
sudo deluser --remove-home git
sudo delgroup git
sudo -u postgres psql -c "DROP DATABASE IF EXISTS gitlabhq_production;"
sudo -u postgres psql -c "DROP USER IF EXISTS gitlab;"
sudo rm -rf /etc/nginx/conf.d/gitlab.conf
sudo service nginx restart
sudo apt autoremove
************************************************************************************************
******************************************************************************
To install GitLab with PostgreSQL as the database and customize the installation, you can follow these steps:
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo -u postgres createuser --interactive
sudo -u postgres createdb gitlabhq_production
sudo -u postgres psql
postgres=# ALTER USER <username> WITH ENCRYPTED PASSWORD '<password>';
postgres=# \q
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo apt install gitlab-ce
external_url 'http://your-domain.com'
Configure PostgreSQL as the database:
gitlab_rails['db_adapter'] = 'postgresql' 
gitlab_rails['db_host'] = '/var/run/postgresql' 
gitlab_rails['db_port'] = 5432 
gitlab_rails['db_username'] = 'username' 
gitlab_rails['db_password'] = 'password'
sudo gitlab-ctl reconfigure
************************************************************************************************
******************************************************************************

To configure LDAP (Lightweight Directory Access Protocol) on Ubuntu 22.04, you can follow these steps:
1. Install LDAP Utilities and Libraries:
    * Open a terminal.
    * Run the following command to install the necessary LDAP utilities and libraries:sql sudo apt update sudo apt install ldap-utils libnss-ldap libpam-ldap 
2. Configure LDAP Client:
    * During the installation, you will be prompted to configure the LDAP client. Provide the necessary information, such as the LDAP server URI, Base DN (Distinguished Name), and LDAP version. The exact prompts and information required may vary depending on the package versions and your LDAP server configuration.
3. Configure NSSwitch:
    * Edit the /etc/nsswitch.conf file using a text editor: sudo nano /etc/nsswitch.conf 
    * Locate the lines starting with passwd, group, shadow, and netgroup.
    * Append ldap at the end of each line. For example, change passwd: files systemd to passwd: files systemd ldap.
    * Save the changes and exit the editor.
4. Configure PAM (Pluggable Authentication Modules):
    * Edit the /etc/pam.d/common-password file: sudo nano /etc/pam.d/common-password 
    * Add the following line at the top of the file to include LDAP password authentication: password sufficient pam_ldap.so try_first_pass 
    * Save the changes and exit the editor.
5. Restart Services:
    * Restart the necessary services to apply the configuration changes. Run the following commands: sudo systemctl restart nscd sudo systemctl restart nslcd 
6. Test LDAP Configuration:
    * Run the following command to test the LDAP configuration by retrieving LDAP entries: getent passwd 
    * This command should list the LDAP user entries if the configuration is correct.
LDAP should now be configured on your Ubuntu 22.04 system. You can use LDAP for user authentication and directory services as required. Make sure to adjust the configuration settings according to your LDAP server setup and requirements.
************************************************************************************************
************************************************************************************************

git —version
git init test-project
git config —global init.defaultBranch main
cd test-project/
git branch -m main

ls -al
git status
nano hello.text      enter here something
ls
git status
if something red is there then working directory
git add hello.txt            now it is in staging area
git commit -m “adding hello”
git config —global user.name
git config —global user.email

git log
git status

git branch my-feature
git branch

git log
git checkout my-feature

git status     git log

nano hello.txt     add something
git status

nano test,txt
git add hello.txt
git commit -m “hello modifty”

git add test.txt
git commit -m “test modifyf”

ls         cat hello.txt
git checkout main    git status
ls    cat hello.txt


now when we are staff that my-feature branch is wo
working fine the check
git status

git log -all —oneline

git merge my-feature
ls
cat hello.txt
git log -all —oneline

we can remove the branch my-feature
git branch -d my-feature

nano hello.txt     git status
git stash push

git status   cat hello.txt
git stash list

git stash apply    or   pop or push   or clear


gitlab   — groups   project   member    merge request   issue


ssh-keygen -t ed25519 -C “Gitlab Key Pair”
cat ~/.ssh/id_ed25519.pub
copy and ssh keys paste 

ssh -T [git@10.23.166.241](mailto:git@10.23.166.241)

************************************************************************************************
************************************************************************************************

To install GitLab with PostgreSQL as the database and customize the installation, you can follow these steps:
1. Prepare the System:
    * Ensure that your system meets the GitLab hardware requirements and that you have a supported Linux distribution installed. Refer to the GitLab documentation for the specific requirements.
2. Install and Configure PostgreSQL:
    * Install PostgreSQL by running the following command: >sudo apt update 
    * >sudo apt install postgresql postgresql-contrib 
    * Start the PostgreSQL service: >sudo systemctl start postgresql 
    * Create a new PostgreSQL user and database for GitLab: >sudo -u postgres createuser --interactive 
    * >sudo -u postgres createdb gitlabhq_production 
    * Set a password for the PostgreSQL user: >sudo -u postgres psql 
    * >postgres=# ALTER USER <username> WITH ENCRYPTED PASSWORD '<password>'; >postgres=# \q  Replace <username> with the username you created and <password> with the desired password. 
3. Install GitLab:
    * Add the GitLab package repository and install GitLab:ruby >curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash 
    * >sudo apt install gitlab-ce 
4. Configure GitLab:
    * Open the GitLab configuration file using a text editor: >sudo nano /etc/gitlab/gitlab.rb 
    * Customize the GitLab configuration according to your needs. Here are a few examples:
        * Set the external URL for GitLab: >external_url 'http://your-domain.com' 
        * 
        * Configure PostgreSQL as the database: >gitlab_rails['db_adapter'] = 'postgresql' 
        * >gitlab_rails['db_host'] = '/var/run/postgresql' 
        * >gitlab_rails['db_port'] = 5432 
        * >gitlab_rails['db_username'] = 'username' 
        * >gitlab_rails['db_password'] = 'password' 
    * Save the changes and exit the editor. 
5. Reconfigure GitLab:
    * Run the following command to apply the configuration changes: >sudo gitlab-ctl reconfigure 
    * Wait for the reconfiguration process to complete.
6. Access GitLab:
    * After the reconfiguration process is finished, you can access GitLab using the external URL you specified in the configuration file.
    * Open a web browser and navigate to the GitLab URL.
    * Follow the on-screen instructions to set up the administrator account and complete the initial GitLab setup.





************************************************************************************************
************************************************************************************************
1. /etc/hostname:
2. /etc/netplan/ (Netplan configuration directory):
3. /etc/resolv.conf:
4. /etc/hosts:
5. /etc/sysctl.conf:
6. /etc/nsswitch.conf:

************************************************************************************************
************************************************************************************************
dir *script*.sh /s        find the script on windows

**************************************************************************************************************************************

Use apt-get to fix missing and broken packages

>sudo apt-get update —fix-missing   or sudo apt —fix-missing update

>sudo apt get install -f

to solving the broken package issue via apt-get is to edit the “/etc/apt/sources/list” file and adding sites with newer versions of packages available.



Other methods

In this method, we will use the “apt-get autoremove” and the “dpkg” in order to fix missing dependencies and broken packages.

>sudo apt-get update

>sudo apt-get clean

>sudo apt-get autoremove

>sudo dpkg --remove -force --force-remove-reinstreq Package_Name

Method 2:

In the following method, we will use the “dpkg—configure” command in order to fix missing dependencies and broken packages.

>sudo dpkg —configure -a

>apt-get remove <package_name>

>sudo apt-get clean

>sudo apt-get update

https://www.makeuseof.com/how-to-find-and-fix-broken-packages-on-linux/

***********************************************************************************************************************

https://phoenixnap.com/kb/ubuntu-list-installed-packages

How to List Installed Packages on Ubuntu



List All Installed and Available Packages

>apt list

List Only Installed Packages

apt list --installed

List Specific Packages

apt list <package name> --installed

apt list elasticsearch —installed

>apt list —installed | grep -i  elasticsearch 

 Another way to get package information is to use the apt show command:

apt show <package name>

apt show elasticsearch 

List Upgradable Packages

apt list --upgradable

Count the Number of Installed Packages

apt -qq list --installed | wc -l

List Ubuntu Packages Using dpkg

dpkg --get-selections | grep -w "install"

Alternatively, use the dpkg-query tool:

dpkg-query -l | grep ii



************Create a List of all Installed Packages

dpkg --get-selections | grep -w "install" | cut -f1 > packages_list.txt



Count the Number of Installed Packages

dpkg --get-selections | grep -w "install" | wc -l



List Installed Packages Sorted by Date and Time

zgrep “ installed ” /var/log/dpkg.log*

List Installed Snap Packages

snap list



************************************************************************************************************************************************************************

can i switch mode from ubuntu cli to ubuntu UI

Start the graphical desktop manually: If you are currently logged in to the CLI, you can start the GUI by running the following command:

>startx

For GNOME:
sudo apt update sudo apt install ubuntu-desktop 
For KDE Plasma:
sudo apt update sudo apt install kubuntu-desktop 
For Xfce:
sudo apt update sudo apt install xubuntu-desktop 
For MATE:
sudo apt update sudo apt install ubuntu-mate-desktop
************************************************************************************************************************************

https://phoenixnap.com/kb/reinstall-ubuntu

How to Reinstall Ubuntu

https://phoenixnap.com/kb/install-deb-files-ubuntu

How to Install Deb Files (Packages) on Ubuntu



************************************************************************************************************************************

Installing a Package with apt

sudo apt-get install software-properties-common



************************************************************************************************************************

how to make golden image of ubuntu 20.4 lts show me step by step process

want to run gitlab on this ubuntu --Configure the system settings according to this requirements. includes network settings, user accounts, security configurations, and any other preferences specific to your use case.

To configure the system settings on Ubuntu for running GitLab, you can follow these steps:

Network Settings:
Set a static IP address: Configure a static IP address for your Ubuntu server. Open the network configuration file using a text editor:arduino
>sudo nano /etc/netplan/00-installer-config.yaml

Update the file to specify the static IP address, gateway, and DNS servers. Save the file and apply the changes:
>sudo netplan apply 
Open necessary ports: GitLab requires specific ports to be open for communication. Ensure that ports 22 (SSH), 80 (HTTP), and 443 (HTTPS) are open in your firewall or network settings.
User Accounts:
Create a new user: It is recommended to create a separate user account for running GitLab. You can create a new user with the following command:
>sudo adduser gitlab_user 
Grant administrative privileges: Add the user to the sudo group to give them administrative privileges:
>sudo usermod -aG sudo gitlab_user 
Security Configurations:
Firewall: Enable the firewall to protect your system. You can use ufw (Uncomplicated Firewall) to set up the firewall and allow necessary ports:bash
>sudo apt install ufw sudo ufw allow OpenSSH sudo ufw allow 'Nginx Full' sudo ufw enable 
Secure SSH: Modify the SSH configuration file to enhance security. Edit the SSH configuration file:bash
>sudo nano /etc/ssh/sshd_config
Update the following settings:
Set PermitRootLogin to no to disable root login.
Change the default SSH port if desired.
Restart the SSH service for the changes to take effect:
>sudo systemctl restart sshd 
Preferences:
Timezone: Set the correct timezone for your server using the timedatectl command. For example, to set the timezone to UTC:arduino
>sudo timedatectl set-timezone UTC 
Language and Locale: Adjust the system's language and locale settings if necessary.
After configuring these settings, you can proceed with the installation and configuration of GitLab on your Ubuntu server. Refer to the official GitLab documentation for detailed instructions on installing and setting up GitLab on Ubuntu: https://docs.gitlab.com/

************************************************************************************

how to the installation and configuration of GitLab on your Ubuntu server

To install and configure GitLab on your Ubuntu server, follow these steps:

Update System Packages:
>sudo apt update sudo apt upgrade 
Install Dependencies:
>sudo apt install curl openssh-server ca-certificates tzdata perl 
Install GitLab:
Add the GitLab repository and install GitLab:ruby
>curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash sudo apt install gitlab-ce 
Configure GitLab:
Open the GitLab configuration file using a text editor:bash
>sudo nano /etc/gitlab/gitlab.rb 
Configure the external_url parameter with your server's URL or IP address:rust
>external_url 'http://your_server_ip/' 
Save the file and reconfigure GitLab:
>sudo gitlab-ctl reconfigure 
Access GitLab:
Once the reconfiguration process completes, you can access GitLab by navigating to the URL or IP address you specified in the external_url parameter.
Set the Admin Password:
Visit the GitLab URL in your web browser and follow the on-screen instructions to set the password for the default root user.
Optional Configuration:
To configure email notifications, SMTP settings, or other advanced configurations, refer to the GitLab documentation: https://docs.gitlab.com/
Secure GitLab:
Configure HTTPS: To enable secure HTTPS connections, you can obtain an SSL certificate and configure your server to use it. This typically involves obtaining a certificate from a trusted certificate authority (CA) or using a free certificate from Let's Encrypt.
That's it! You have successfully installed and configured GitLab on your Ubuntu server. You can now use GitLab for version control, collaboration, and project management.

Note: Make sure to follow best practices for server security, such as regularly updating GitLab, applying security patches, and implementing proper access controls. Refer to the GitLab documentation for additional security recommendations.

************************************************************************************





**********************************************************************************************************

>sudoers file

>sudo visudo        >sudo vi  /etc/sudoers

%sudo or %admin

>%sudo ALL=(ALL:ALL) ALL 

if vi editor wont work to edit what can be done
>sudo pkexec nano /etc/sudoers

Password prompt issue: Check the sudoers file to ensure that the NOPASSWD option is not set for the sudo group or your specific user. The line should look like this: %sudo ALL=(ALL:ALL) ALL

Check the package manager installation: Run the following command to check if the apt package manager is installed:      >dpkg -l apt 



Verify package repositories: Ensure that the package repositories are properly configured. You can check the repository configuration by examining the contents of the /etc/apt/sources.list file and any additional files in the /etc/apt/sources.list.d/ directory. These files should contain valid repository URLs.
You can view the contents of the /etc/apt/sources.list file using the following command:
bash
>cat /etc/apt/sources.list
Review the output and ensure that it lists valid and active repository URLs for your Ubuntu distribution.
Update package lists: Run the following command to update the package lists from the configured repositories:
sudo apt update
This command will refresh the package lists, allowing apt to fetch the latest information about available packages and their versions. If there are any errors or warnings during the update process, it may indicate an issue with the repository configuration or network connectivity.
Test package installation: Try installing a package using apt to verify if it functions correctly. For example, you can attempt to install a well-known package like nano:
sudo apt install nano
If the package installation proceeds without errors, it indicates that apt is working correctly




************************************************************************************************************************************

i can ping [packages.gitlab.com](http://packages.gitlab.com/) on my ubuntu virtual machine

>sudo apt update

Check the repository configuration: Open the /etc/apt/sources.list file and any additional files in the /etc/apt/sources.list.d/ directory using a text editor, such as nano or vi. Ensure that the repository URLs are correct and active. You can compare them with the official Ubuntu repository URLs for your distribution to confirm their validity.



To ensure that the repository URLs in your /etc/apt/sources.list file or any additional files in the /etc/apt/sources.list.d/  repository URLs are correct and active. You can compare them with the official Ubuntu repository URLs for your distribution to confirm their validity.   -- show how to do it

>lsb_release -a          we get the codename here

You can access the page using the following URL format:

Replace <codename> with the codename of your Ubuntu version. For example, if your Ubuntu version is 20.04 LTS (Focal Fossa), the URL would be:
[https://packages.ubuntu.com/<codename>/](https://packages.ubuntu.com/%3Ccodename%3E/)   change codename with focal



CHECK THIS LINES FOR THE CHANGING THE SOURCES.LIST

Compare the repository URLs mentioned on the page with the URLs in your /etc/apt/sources.list file or additional files in the        

 /etc/apt/sources.list.d/ directory.

For example, if you have a line in your sources file like:

deb http://archive.ubuntu.com/ubuntu focal main

Compare it with the repository URLs listed on the Ubuntu repositories page for your Ubuntu version. In this case, the URL http://archive.ubuntu.com/ubuntu should match.

Check all the repository lines in your sources file to ensure that the base URLs and components (e.g., main, universe, restricted, multiverse) match with the official Ubuntu repositories.

Make necessary adjustments: If you find any discrepancies between the URLs in your sources file and the official Ubuntu repositories, you will need to edit the sources file to correct them.

Open the sources file using a text editor with root privileges. For example:

sudo nano /etc/apt/sources.list

Update the repository URLs in the file based on the information you gathered from the Ubuntu repositories page. Save the file and exit the text editor.
Update package lists: After modifying the repository URLs, run the following command to update the package lists:

sudo apt update



************************************************************************************************************************************

how to fix Could not resolve host:

Verify DNS settings: Double-check your DNS settings to ensure they are configured properly. You can do this by following these steps:

a. Open the /etc/resolv.conf file in a text editor with root privileges:

sudo nano /etc/resolv.conf

b. Check if there are one or more lines starting with "nameserver" followed by IP addresses. These IP addresses represent your DNS servers. Ensure that they are correct and functioning.

c. If the file is empty or doesn't contain valid DNS servers, you can add the following public DNS servers:

nameserver 8.8.8.8

nameserver 8.8.4.4

These are the IP addresses for Google's public DNS servers. Save the file and exit the text editor.

Restart networking services: Restart the networking services to apply the changes made to the DNS settings. You can do this with the following command:

sudo systemctl restart systemd-networkd

After the restart, try running the apt command again to see if the "Could not resolve host" error is resolved.

Temporarily switch to a different DNS server: If the DNS server you are using is experiencing issues, you can try switching to a different DNS server temporarily. Open the /etc/resolv.conf file again and change the nameserver line to use a different DNS server IP address. For example, you can use Cloudflare's DNS servers:

nameserver 1.1.1.1

nameserver 1.0.0.1

Save the file and restart networking services as mentioned in step 3.



************************************************************************************************************************************

how to check Check firewall or proxy settings:

Proxy Settings:
Open the Network settings: Click on the network icon in the top-right corner of the screen, then select "Settings" or "Network Settings".
Navigate to the Proxy settings: Look for a section related to proxies or network connections. The exact location and name of this section may vary depending on your Ubuntu version and desktop environment.
Verify proxy settings: Check if there is a proxy configured and ensure that the settings are correct. You might need to consult your network administrator or refer to your organization's proxy configuration documentation for the appropriate settings.
Firewall Settings:
Check if a firewall is active: Open a terminal and run the following command to check if the ufw (Uncomplicated Firewall) utility is installed and running:
sudo ufw status

If ufw is active, it will display the current firewall status and rules. If it's inactive, you will see a message indicating that the firewall is not running.
Review firewall rules: If ufw is active, you can check the configured rules using the following command:
sudo ufw show added

This command will display a list of added firewall rules, including any rules related to outgoing connections or specific ports. Look for rules that might be affecting your network traffic or proxy connections.
Allow necessary connections: If you identify that the firewall is blocking the necessary connections, you can add rules to allow specific traffic. For example, if you are using a proxy server on port 8080, you can allow outbound traffic to that port using the following command:
sudo ufw allow out 8080

Adjust the command based on the specific port and protocol you need to allow.
Reload firewall rules: After adding or modifying firewall rules, you can reload the firewall to apply the changes using the following command:
sudo ufw reload

This will ensure that the new rules are active and take effect immediately.
It's important to note that checking and modifying firewall or proxy settings may require administrative privileges (sudo). If you are working within an organizational network, it's recommended to consult with your network administrator or IT department for guidance on proper firewall and proxy configurations.



************************************************************************************************************************************

what are the error codes, network-related errors, or repository-related errors occurs during the apt update or apt install commands



************************************************************************************************************************************

Consider using a mirror repository: show step bu step how to do it

To use a mirror repository in Ubuntu, you can follow these step-by-step instructions:

Identify mirror repositories: Identify mirror repositories that are geographically closer to your location. You can find a list of Ubuntu mirror repositories at the following URL: https://launchpad.net/ubuntu/+archivemirrors.
Choose a mirror: Browse the list of mirror repositories and select one that is suitable for your location. Look for a mirror that is geographically closer to you to potentially improve download speeds.
Backup existing repository configuration: Before making any changes, it's a good practice to create a backup of your existing repository configuration files. Open a terminal and run the following command to create a backup of the /etc/apt/sources.list file:
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup

Edit the repository configuration file: Open the /etc/apt/sources.list file using a text editor with root privileges. For example:

sudo nano /etc/apt/sources.list

Alternatively, if you have additional repository configuration files in the /etc/apt/sources.list.d/ directory, you can edit those files instead.



Comment out existing repository lines: In the repository configuration file, find the lines that start with deb or deb-src followed by a URL. Comment out these lines by adding a # character at the beginning of each line. This step ensures that the existing repositories are temporarily disabled.
Add mirror repository lines: Below the commented-out lines, add new repository lines pointing to your chosen mirror repository. The format of the lines should be similar to the original repository lines, but with the mirror URL. For example, if your chosen mirror is http://mirror.example.com/ubuntu/, you can add the following lines:
deb http://mirror.example.com/ubuntu/ focal main restricted

deb-src http://mirror.example.com/ubuntu/ focal main restricted

Make sure to replace [mirror.example.com](http://mirror.example.com/) with the actual mirror URL. Additionally, adjust the repository components (main, restricted, etc.) as per your requirements.
Save the file: After making the necessary changes, save the file and exit the text editor.
Update package lists: Run the following command to update the package lists using the new mirror repository:
sudo apt update

This will refresh the package lists using the mirror repository you added.
Install or update packages: You can now proceed with package installations or updates using apt or apt-get commands. The packages will be fetched from the mirror repository you configured.
By following these steps, you can switch to a mirror repository in Ubuntu. Keep in mind that mirror repositories may not always have the latest updates immediately. It's recommended to periodically check for updates and consider switching to another mirror if you encounter issues or delays with the selected mirror.


***************************************************************************************

To set up GitLab on an Ubuntu server, you can follow these steps:



1)Update System Packages:
		sudo apt update

		sudo apt upgrade

2)Install the required dependencies:
		sudo apt install curl openssh-server ca-certificates postfix

During the Postfix installation, you will be prompted to select the mail configuration. Choose "Internet Site" and enter the server's hostname when prompted.

3)Add the GitLab repository and install GitLab:
		curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/		[script.deb.sh](http://script.deb.sh/) | sudo bash

		sudo apt install gitlab-ee

		curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash

		sudo apt install gitlab-ce

4)Configure GitLab:

Open the GitLab configuration file using a text editor:
		sudo nano /etc/gitlab/gitlab.rb

Set the external_url to your server's IP or domain name:
		external_url 'http://your-server-ip-or-domain/'

Save the changes and exit the editor.

5)Reconfigure GitLab:
		sudo gitlab-ctl reconfigure
This command will apply the configuration changes and start GitLab.

6)Access GitLab:

Open a web browser and navigate to the IP or domain you set in the 		external_url configuration. You should see the GitLab login page.

7)Set the root password:

On the server, run the following command:
sudo gitlab-rake "gitlab:password:reset"
Follow the instructions and set a new password for the GitLab root user.
 
or
On the server, run the following command:
sudo gitlab-rails console -e production
In the console, enter the following command to set a new password for the GitLab root user:
user = User.where(id: 1).first
user.password = 'your-new-password'
user.password_confirmation = 'your-new-password'
user.save!
Exit the console by typing exit.
and  Log in to GitLab:
Use the root username and the password you set in the previous step to log in to GitLab.

8)Log in to GitLab:

Use the root username and the password you set in the previous step to log in to GitLab.

That's it! You have successfully set up GitLab on your Ubuntu server. You can now create projects, repositories, and start collaborating with others using GitLab's features.



To install and configure GitLab Runner with your existing GitLab setup, you can follow these steps:1)

1)Install GitLab Runner:
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash sudo apt-get install gitlab-runner

2)Register GitLab Runner:

Obtain the registration token from your GitLab instance by navigating to your project's Settings > CI/CD > Runners section.
Run the following command on the machine where you installed GitLab Runner:
sudo gitlab-runner register
Provide the following information when prompted:
GitLab instance URL: Enter the URL of your GitLab instance (e.g., http://your-gitlab-instance/).
Registration token: Paste the registration token you obtained from GitLab.
Runner description: Provide a description for the runner.
Tags: Add any relevant tags for the runner (optional).
Executor: Choose the executor you want to use (e.g., shell, docker, kubernetes).
Specific runner tags: Enter any specific tags for this runner (optional).
Configure GitLab Runner:
Open the GitLab Runner configuration file for editing:
          sudo nano /etc/gitlab-runner/config.toml
Adjust the configuration according to your needs. For example, you may want to configure the concurrent parameter to control the number of concurrent jobs the runner can handle.
Save the changes and exit the editor.
Restart GitLab Runner:
                sudo gitlab-runner restart
This command will apply the new configuration and restart the GitLab Runner service.
Verify GitLab Runner status:
                 sudo gitlab-runner status or verify 
Optional: Customize Runner Configuration:

	•	If you need to customize the runner configuration for specific projects or jobs, you can create a .gitlab-ci.yml file in your project's repository. Refer to the GitLab documentation for details on configuring the CI/CD pipeline.
This command will check if the GitLab Runner is configured correctly and communicating with your GitLab instance.

That's it! You have now installed and configured GitLab Runner with your GitLab setup. It will be ready to execute CI/CD jobs for your projects.





1)Create a new playbook file, e.g., gitlab_setup.yml, and open it in a text editor.

2)Define the hosts and connection details:

---

- name: Install and configure GitLab and GitLab Runner

   hosts: your_server

   become: true

   gather_facts: true



3)Define the tasks to install and configure GitLab:
tasks:

   - name: Install dependencies

      apt:

         name: ['curl', 'openssh-server', 'ca-certificates', 'postfix']

         state: present

    - name: Add GitLab repository

       apt_repository:

          repo: 'deb https://packages.gitlab.com/gitlab/gitlab-ee/ubuntu/ focal main'

          state: present

          filename: 'gitlab_gitlab-ee'

   - name: Install GitLab

      apt:

        name: gitlab-ee

        state: present

   - name: Configure GitLab

      lineinfile:

         path: /etc/gitlab/gitlab.rb

         regexp: '^external_url'

          line: 'external_url "http://your-server-ip-or-domain/"'

          state: present

   - name: Reconfigure GitLab

      command: gitlab-ctl reconfigure
4)Define the tasks to install and configure GitLab Runner:
 - name: Install GitLab Runner

      apt:

        name: gitlab-runner

        state: present



  - name: Register GitLab Runner

     command: gitlab-runner register \

                              --non-interactive \

                              --url "http://your-gitlab-instance/" \

                              --registration-token "your-registration-token" \

                              --executor "shell" \

                              --description "GitLab Runner"

- name: Configure GitLab Runner

   copy:

        src: files/config.toml

        dest: /etc/gitlab-runner/config.toml

        owner: gitlab-runner

        group: gitlab-runner

        mode: 0644

or

   - name: Configure GitLab Runner

      copy:

         src: /etc/gitlab-runner/config.toml

        dest: /etc/gitlab-runner/config.toml



    - name: Restart GitLab Runner

       command: gitlab-runner restart



Create a files directory in the same location as your playbook, and inside it, create a config.toml file. This file should contain the desired configuration for GitLab Runner. You can copy an existing configuration or create a new one as needed.

Save the playbook file.

Create an inventory file, e.g., inventory.ini, and define the target server(s):
[your_server]

your_server_ip_or_hostname



Run the playbook using the ansible-playbook command:
ansible-playbook -i inventory.ini gitlab_setup.yml


Make sure to replace your_server_ip_or_hostname with the actual IP or hostname of your target server.

The Ansible playbook will execute the defined tasks to install and configure GitLab and GitLab Runner on the specified server. Adjust the playbook as needed to match your specific requirements and environment.


















**************************************************************************************************************************************

**************************************************************************************************************************************





Edit the sudoers file: Open the sudoers file using a text editor like nano or vim with root privileges:
>sudo visudo
Locate and modify the relevant line: In the sudoers file, find the line that begins with %sudo or %admin. This line grants sudo privileges to members of the respective group. Remove the line that disables root access or modify it to restore the default settings. The default line should look like this:

>%sudo ALL=(ALL:ALL) ALL

In nano, you can do this by pressing Ctrl + O to save and then Ctrl + X to exit.
Edit the sudoers file with vi: Open the sudoers file using the vi text editor with root privileges:
sudo vi /etc/sudoers
Modify the line: Remove the line that disables root access or modify it to restore the default settings. The default line should look like this:

%sudo ALL=(ALL:ALL) ALL

Save and exit the file: After making the necessary changes, save the file and exit the vi editor. To do this, follow these steps:

Press the Esc key to enter command mode.
Type :wq to save the changes and exit the editor.


if vi editor wont work to edit what can be done

Open a terminal as the sudo user "arvind".
sudo pkexec nano /etc/sudoers



You can check the sudoers file by running the following command:

sudo visudo 

Ensure that the line %sudo ALL=(ALL:ALL) ALL is present in the sudoers file. If it's missing or modified, you may need to restore it.

Password prompt issue: If you're not being prompted for the sudo password when attempting to install packages, it could be due to a configuration issue. Check the sudoers file to ensure that the NOPASSWD option is not set for the sudo group or your specific user.
The line should look like this: %sudo ALL=(ALL:ALL) ALL
If you find a line with the NOPASSWD option, modify or remove it to require a password when using sudo.





************************************************************************************************
************************************************************************************************
How to secure the servers create a server and get the ipaddress eg: [root@173.255.244.179](mailto:root@173.255.244.179)



Then from any machine login thru ssh like get into any machine then 

>ssh  [root@173.255.244.179](mailto:root@173.255.244.179)              this is ubuntu 20.04 server



Manually updating like 

> apt update && dist-upgrade



step1: need to automatic updates 

As we are human need to automatic updates we need a utilities to automate it

> apt install unattended-upgrades

we need to set this up

>dpkg-reconfigure —priority=low unattended-upgrades



Step2) we don’t want to be root user so what to do create a new user

adding new user as   

 > adduser jijuthankachan

then it will prompt for password 2 times set it and remember

now need to add this user to the sudo group by the command

> usermod  -aG sudo jijuthankachan     here sudo is a group and jiju is user added to this group

want to login to jijuthancja account first >>logout and then

>ssh jijuthankachan@sameipaddressofserver

then if we want to add any user like > adduser fionajiju  we can able to add y???

we need to do > sudo adduser fionajiju        then you can but password will prompt that you need to enter



Step3)password secure it but authentication key pair store public keys

>mkdir ~/.ssh && chmod 700 ~/.ssh



we need to logout of the server and which ever system linux mac or windows we create public/private keys

>ssh-ketgen -b 4096

> cd .ssh 

>ls

this command is only for windows

>scp $env:USERPROFILE/.ssh/id_rsa.pub jijuthankachan@ipaddress:~/.ssh/authorized_keys                             

 it will ask for password once again now try to login to the server

for mac we can do it with 

>scp ~/.ssh/id_rsa.pub jijuthankachan@ipaddress:~/.ssh/authorized_keys 

for linux we can do 

>ssh-copy-id jijuthankachan@ipaddress

>ssh jijuthankachan@ipaddress                        it will directly login without asking password



step4) lockdown logging or logins

in the server account: 

>sudo nano /etc/ssh/sshd_config                  first time it will ask password



by default port 22 by ssh    so change like port 717

change AddressFamily inet             we can use ipv4 and ipv6 here we are using ipv4

permitRootLogin yes to no               we don’t have to give anyone to login as root



passwordAuthentication yes   to no     we don’t need password we have key pairs



Note: to exit from nano control+x then y and enter

when ever we do such manuplication we need to restart our deamon ssh

> sudo systemctl restart sshd



then we can open another terminal and try to login

> ssh jijuthankachan@ipaddress      we can’t login why we change ssh from port 22 to 717 so do this

>ssh jijuthankachan@ipaddress -p 717                    this will login wow we did it



Step4) to make a firewall lets check which ports are open and to the server

from my above server login and see

>sudo ss -tupln              enter the root password then good to go we can see what the port accessible here



we are going to install ufw - uncomplicated firewall 

>sudo apt install ufw                   by default it will not be enable we can check

>sudo ufw status                         it will be inactive

so allowing ssh port 717 to access we need

>sudo ufw allow 717

check again the status it won’t enabled why we need to enable it by

>sudo ufw enable                  it could break but still it will works proceed…y

>sudo ufw status                   you will see it is enabled



we need to check everything worked fire from any system login again to the server

> ssh jijuthankachan@ipaddress -p 717



check by install apache2 and check

>sudo apt install apache2

>sudo systemctl start apache2                 after installing we need to start the service like this

>sudo ss -tupln            it will show what ports I’m listening on it will show the ports.. apache2 is http: web server at open port 80  but we can check thru browser it will be not excess   to make it allow do again

>sudo ufw allow 80/tcp                then check in the browse we can open the site here now



sometime from the outside world hackers can ping just check like this server can be found

>ping serveripaddress -t                     -t is for continues pinging



if we want to stop the ping we can do that…. goto the file

>sudo nano /etc/ufw/before.rules

here in the section look for ok imp codes for input paste this line

\ ufo-before-input -p imp —icmp-type echo-request -j DROP

then exit out from nano control+x y then enter

then we need to restart the firewall as

>sudo ufw reload                then we need to reboot the system as

>sudo reboot



again login like > sudo jijuthankachan@ipaddress -p 717



***************************************************************************************



************************************************************************************************
************************************************************************************************


# ssh keypair
sudo apt install openssh_server
sudo systemctl status ssh
sudo ss -ltup    #this cmd will tell about the systems ipaddress
sudo ufw allow ssh     #this will show firewall which open port for ssh
sudo ufw status
ip addr   #this cmd will show the ip address of the system working
#***************************************************************************
#copy from one system that the source to the other system destination
scp -r ./ssh-text serveradmin@ipaddress:~/ssh-text     
#***************************************************************************
# generate key-pair
ssh-keygen        #login for the path/.ssh/id.rsa
scp .ssh/id.rsa.pub serveradmin@ipaddress:~/server212_rsa.pub 
# connect to the system linux  >ssh serveradmin@ipaddress   >ls
cat server212_rsa.pub >> .ssh/authorized_keys
cat .ssh/authorized_keys            >exit         if we exit and try to login again it 
won't ask for the password
ssh serveradmin@ipaddress        
#***************************************************************************
# ANSIBLE  -  install   Automate    repeat
# Let suppose its a ubuntu machine
update the ubuntu server            >sudo apt update 
check all the dependencies         >sudo apt install software-properties-common
check for the repository            >
install ansible                     > sudo apt install ansible
check for the ansible version       > ansible --version
this will help in the passwd        >sudo apt install sshpass
# check for the python installed must be above 3.5 version
# Inventory file is where ip address or the host address will be created
#we can list with os server or DNS name file name is like that inventory/hosts
[ubuntu]
ipaddress-1
ipaddress-2
canbeDNSname
# we can run this like this group->ubuntu machinename->servername
ansible -i ./inventory/hosts ubuntu -m ping --user serveradmin --ask-pass 

# in the we can create playbook folder and under we can write differennt yaml files
# first yaml is apt.yaml
- hosts: "*"
  become: yes
  tasks:
    - name: apt
      apt:
        update_cache: yes
        upgrade: "yes"
# run the above apt.yaml as
ansible-playbook ./playbooks/apt.yaml --user serveradmin --ask-pass --ask-become-pass -i ./inventory/hosts
# we can write different yaml files under this playbooks for different virtual machine to updaye


qemu_guest_agent.yaml
- name: install latest qemu_guest_agent
  hosts: "*"
  tasks:
    - name: install qemu_guest_agent
      apt:
        name: qemu_guest_agent
        state: present
        update_cache: yes
      become: true
# run the above qemu_guest_agent.yaml as
ansible-playbook ./playbooks/qemu_guest_agent.yaml --user serveradmin --ask-pass --ask-become-pass -i ./inventory/hosts  


# another playbook zsh.yaml file
- name: install latest zsh on ubuntu
  hosts: "*"
  tasks:
    - name: install zsh
      apt: 
        name: zsh
        state: present
        update_cache: true
      become: true


#***************************************************************************
# This is for setting with the password we do host_key_checking=False
mkdir ansible_test        cd ansible_test   #make a dir and get into it
nano ansible.cfg           #create a config file like this and write like this
[defaults]
inventory=inventory
host_key_checking=False
nano inventory      #create a inventory file to store the group and ipaddress or DNS
[master]
ipaddress-1
[nodes]
ipaddress-2
ipaddress-3
DNSnamewillworktoo
[master:vars]
ansible_ssh_user=master
ansible_ssh_pass=master
ansible_become_pass=master
[nodes:vars]
ansible_ssh_user=salvo
ansible_ssh_pass=salvo
ansible_become_pass=salvo

ansible all -m ping     #it will ping all the ipaddress
ansible nodes -m shell -a "lsb_release -a"   it will only run in the nodes to check releases

# if we run and ansible cmd with sudo we can write cmd ending with -K
ansible-playbook install_nettools.yaml -K


#***************************************************************************
# Generating key-pair is the more secure way to do than username password
# goto ansible docs and type authorized_keys in the search bar
# copy the above yaml and change to the other yaml as 
cp install_nettools.yaml add_public_keys.yaml  #open and we can change as we like
---
hosts: master
become: yes
tasks:
  - name: install public keys
    ansible.posix.authorized_key:  # this we get from the ansible docs check
      user: master
      state: present
      key: "{{ lookup('file', '~/.ssh/ansible_id_rsa.pub')}}"
#NOTE: if we want to remove password from the sudo privileges
# connect to server by connecttomaster  as >>ssh master@ipaddress  >nano sudo /etc/sudoers
# we can write playbook tasks to do this as we have lineinfile module search in ansible docs 
  - name: change sudoers file
    lineinfile:
      path: /etc/sudoers
      state: present 
      regexp: '^%sudo'
      line: '%sudo ALL=(ALL) NOPASSWD:ALL'
      validate: /usr/sbin/visudo -cf %s

# if we are using private-public key we need to modify ansible.cfg file as 
nano ansible.cfg           #create a config file like this and write like this
[defaults]
inventory=inventory

nano inventory      #create a inventory file to store the group and ipaddress or DNS
[master]
ipaddress-1
[nodes]
ipaddress-2
ipaddress-3
DNSnamewillworktoo
[master:vars]
ansible_ssh_user=master
ansible_ssh_private_key=~/.ssh/ansible_id_rsa
[nodes:vars]
ansible_ssh_user=salvo

# Now try to run the ping cmd and we can set the key-pairs now




#***************************************************************************
# suppose we need to ssh in the new ubuntu like this
ssh  [root@173.255.244.179](mailto:root@173.255.244.179)              this is ubuntu 20.04 server
manually doing like this
apt update && dist-upgrade

# how to automatic update it
apt install unattented-upgrades
dpkg-reconfigure --priority=low unattended-upgrades   #if we do like this it will automatic updates

# adding a user to the group
adduser jijuthankachan    #it will ask for password 2times
usermod -aG sudo jijuthankachan   #sudo is group and jijuthanakchan is user added to the group sudo
# then logout of root account and ssh to the jijuthankachan by ssh
ssh [jijuthanakchan@173.255.244.179](mailto:jijuthanakchan@173.255.244.179)
# we can add any user but need sudo in the first like
sudo adduser fionajiju  #and same prompt for password 2times

# we can secure the password but authentication key pair store pulic keys
mkdir ~/.ssh && chmod 700 ~/.ssh

#login to the any machine linux or windows to generate key pair
ssh-keygen -b 4098
cd .ssh        
ls
# this is for only windows
scp $env:USERPROFILE/.ssh/id_rsa.pub jijuthankachan@173.255.244.179:~/.ssh/authorized_keys
# it will ask for the password once agian/
# for mac machine
scp ~/.ssh/id_rsa.pub  jijuthankachan@173.255.244.179:~/.ssh/authorized_keys

# for linux machine
ssh-copy-id [jijuthankachan@173.255.244.179](mailto:jijuthankachan@173.255.244.179)
ssh [jijuthankachan@173.255.244.179](mailto:jijuthankachan@173.255.244.179)


# lockdown logging or logins in the root account
sudo nano /etc/ssh/sshd_config
# by default port 22 by ssh so we can change to port 717
changeAddressFamily inet        #it is inside the file choose ipv4 or ipv6 also is there
permitRootLogin yes to no   # here change yes to no
passwordAuthentication yes to no  # here also change to no we dont need passwd we have keypairs

# to exit from nano control+x then y and enter
# we change sshd so need to restart the deomon
sudo systemctl restart sshd

# open another terminal and try to login we cannot login as we change port 22 to 717
ssh [jijuthankachan@173.255.244.179](mailto:jijuthankachan@173.255.244.179)  #cant login
ssh [jijuthankachan@173.255.244.179](mailto:jijuthankachan@173.255.244.179) -p 717   #it will login

# How to setup the firewall to the server
sudo ss -ltup   #root password and we can see the ipaddress to login
sudo apt install ufw   #install the uncomplicated firewall
sudo ufw status   #by default it wont be enable we need to do it
sudo ufw allow 717  #allowing ssh port 717 to access
sudo ufw enable   #it is enabled now
sudo ufw status 

# check we can login to the other machine
ssh jijuthankachan@ipaddress -p 717

# we can check by installing apache2 
sudo apt install apache2
sudo systemctl start apache2
sudo ss -ltup  #apache2 is http web server at port 80 to open inthe browse do next one
sudo ufw allow 80/tcp

# ping from external public is prot to hacking check 
ping serveripaddress -t   #where -t is for continues pinking
# to stop the ping we need to do/
sudo nano /etc/ufw/before.rules      # open this file and paste this in here
\ ufo-before-input -p imp --icmp-type echo-request -j DROP
# exit by control+X then y and enter
then need to restrat the firewall 
sudo ufw reload  # then reboot the system
sudo reboot
login to sudo jijuthankachan@ipaddress -p 717

#***************************************************************************
#setting up a new virtual machine server in any linux favor(install pos-os)
curl deploy/bootstrap | sudo bash
# curl will fetch the deploy server and get bootstarp file and it will pipe the sudo bash

example of ansible-pull -U http://gitserver.com/  it will connect to the central repo-
make dir dev and inside git make ansible_test dir where all this yaml file is there

Ansible syntax  :   pre-tasks:   run roles:  end of run cleaning and reporting:

# Setting up of git repository  make key-pair
ssh key-gen -t ed25519 -C ansible_server
# we can control c to break out if we have keys already 
> ls ~/.ssh        >cat ~/.ssh/id_ed25519.pub  private key has no .pub extendsion
sudo apt update     >sudo apt install git
git config --global user.email "[example@dns.com](mailto:example@dns.com)"
git config --global [user.name](http://user.name/) "jijuthankachan"
git config --global --list
cat ~/.gitconfig         we can see the above config here in the file
$git init
goto gitlab and look for ssh key and copy key new ssh/keys 
goto code and copy link under ssh
> mkdir dev && cd dev
git clone gitlab repo link
cd ansible_test
nano README.md          make somechanges in this file  control o enter control x to exit
git status    to see few files is altered
git diff README.md      it will show the thw changes made former and latest file`
>git add README.md   > git commit -m "update the readme file"
>git status   >git push origin main  in github 
>git push -u "gitlaburl" master

Creating playbook first install anisble:
sudo apt update  >sudo apt install ansible 
check like this >which ansible-playbook  >which ansible-pull
>nano local.yaml
---
- hosts: localhost
  connection: local
  become: true
  tasks:
    - name: install htop
      package:
        name:
          - htop
          - tmux
          - vim-nox
>git status >git add local.yaml >git status
>git commit -m "added local yaml file"
>git push -u "gitlaburl" master

which htop it will not show as we didnt run the ansible manifest
>sudo ansible-pull -U "gitlab url" local.yaml
we can type the playbook name at the end of the file url:
    - name: set up the wallpaper
      become_user: jjiju
      dconf:                #getup 
        key:
        value:  
      copy:
        src:
        desc:

we need to install dconf so goto the home directory
>cd ~  >sudo apt install dconf-cli
>dconf dump / > settings.txt                 #this is the way we can redirect the imp file to othee and use them
>nano settings.txt  and we canset any parameter needed
goto the directory >cd dev/ansible_test   > nano local.yaml
command: to see the file in home >ls ~   
         movinf file as >mv /filename .

>mkdir files && cd files >git status >git add files >git commit -m "added a files folder"
>git status >git diff
to add and commit in the same line:
>git commit -am "added missing options"  push thhe changes>git push origin main

we need python3-psutil to work with dconf model
>sudo apt install pythom3-psutil

>sudo ansible-pull -U https://github./... .git local.yaml

adding new to the above code nano local.yaml
- name: copy .bashrc file
  copy:
    src: files/bashrc 
    dest: /home/jay/.bashrc
    owner: jay
    group: jay
move to the files directory >cd files >ls >cp ~/.bashrc bashrc
>nano bashrc         -->change or add edit ehe ansible
>head ~/.bashrc    #it will not show the changes why we need to run the ansible playbook
new code added to the above ansible playbook
- name: add ansible user
  user:
    name: ansibleadminuser
    system: yes
- name: setup sudo for ansible user
  copy:
    src: files/sudoer-ansibleadminuser
    dest: /etc/sudoers.d/ansibleadminuser
    owner: root
    group: root
    mode: 0440
- name: add ansible-pull cronjob
  cron:
    name: ansible auto-provision
    user: ansibleadminuser
    minute: "*/10"     #every 10 minustes it run the cron job
    job: ansible-pull -o -U https://github./... #here -o only run whencommited -U-url
    
as we made cd files and >nano sudoer_ansibleadminuser and type this
ansibleadminuser ALL=(ALL) NOPASSWD: ALL
save this file and cd to ansible_test and >git add . >git commit -m "add auto-provision for ansible"
>git push origin main
check the path >cat /etc/passwd we cannot see the new user added here ansibleadminuser
run the local.yaml file >sudo ansible-pull -U repourlhere
again cat /etc/passwd  >sudo crontab -u ansibleadminuser -l
we can see the cron job manager


#***************************************************************************
sites to check
chrustain lempa,  learnlinuxtv,  raid owl,  TechnoTim,  networkchuck
anais urlichs, pratical networking---

************************************************************************************************
************************************************************************************************


def add(num1, num2):
    return num1 + num2

def subtract(num1, num2):
    return num1 - num2

# Prompt the user to enter the numbers
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))

# Perform addition and subtraction
result_add = add(num1, num2)
result_subtract = subtract(num1, num2)

# Print the results
print("Addition:", result_add)
print("Subtraction:", result_subtract)


Copy and paste the Python calculator program code into the calculator.py file.


Create the .gitlab-ci.yml File:
* In your project's repository, create a .gitlab-ci.yml file. 
* Add the following content to the .gitlab-ci.yml file: 
stages:
  - test

test_job:
  stage: test
  script:
    - python calculator.py

Customize GitLab Runner Executor:
* Set up and configure GitLab Runner on a machine or server that meets the system requirements.
* Register the GitLab Runner with your GitLab instance using the registration token provided in your GitLab project settings.
* Customize the GitLab Runner's configuration file (config.toml) to set specific runner properties, such as the number of concurrent jobs, tags, caches, etc.
* Restart the GitLab Runner service after making any changes to the configuration file.

Push the Code to GitLab:
* Open a terminal or command prompt.
* Navigate to the root directory of your Python project.
* Initialize a Git repository if you haven't done so already: git init.
* Add the files to the Git repository: git add .
* Commit the files: git commit -m "Initial commit"
* Add the GitLab repository as the remote origin: git remote add origin <repository-url>
* (Replace <repository-url> with the SSH or HTTPS URL of your GitLab repository.)
* Push the code to GitLab: git push -u origin master

Create a New Branch:
git checkout -b feature/multiplication

Implement the Multiplication Module:
* Create a new file in your project directory called multiplication.py.
* Implement the multiplication logic in the multiplication.py file. Here's an example implementation: def multiply(num1, num2): 
*          return num1 * num2
* 
Update the Calculator Program:
* Open the calculator.py file in your project directory.
* Add an import statement at the top of the file to import the multiplication module: from multiplication import multiply
Modify the program to include the multiplication operation. For example, you can add the following line after the subtraction operation:
result_multiply = multiply(num1, num2)

Optionally, print the result of the multiplication operation:
print("Multiplication:", result_multiply)
Save the changes to the calculator.py file.

* Commit the Changes:
    * Stage the modified calculator.py and new multiplication.py files: git add calculator.py multiplication.py 
    * Commit the changes with a descriptive message:sql git commit -m "Add multiplication module"
    * Switch to the Main Branch: git checkout main 
* Merge the Branch: git merge feature/multiplication 
* Push the Changes to GitLab: git push origin main  
* Verify the Merge:
    * Go to your GitLab repository page in your web browser.
    * Navigate to the "Merge Requests" section.
    * You should see the merge request that was automatically created.
    * Review the changes and, if everything looks good, approve and merge the request.
Now the multiplication module will be merged into the main branch of your GitLab project, and the calculator program will include the multiplication functionality.

git checkout -b feature/division
Create a new file in your project directory called division.py
def divide(num1, num2):
    if num2 != 0:
        return num1 / num2
    else:
        print("Error: Division by zero")
        return None

* Update the Calculator Program:
    * Open the calculator.py file in your project directory.
    * Add an import statement at the top of the file to import the division module:from division import divide 
    * Modify the program to include the division operation. For example, you can add the following line after the multiplication operation:
    * result_divide = divide(num1, num2) 
    * Optionally, print the result of the division operation:
    * print("Division:", result_divide) 
    * Save the changes to the calculator.py file.
* Commit the Changes:
    * Stage the modified calculator.py and new division.py files: git add calculator.py division.py 
    * Commit the changes with a descriptive message: git commit -m "Add division module" 
* Switch to the Main Branch: git checkout main 
* Merge the Branch: git merge feature/division 
* Push the Changes to GitLab: git push origin main 
* Verify the Merge:
    * Go to your GitLab repository page in your web browser.
    * Navigate to the "Merge Requests" section.
    * You should see the merge request that was automatically created.
    * Review the changes and, if everything looks good, approve and merge the request.
Now the division module will be merged into the main branch of your GitLab project, and the calculator program will include the division functionality.

* Open your .gitlab-ci.yml file.
* Add new stages and jobs for the multiplication and division branches. For example:
* 
* stages:
       - test

    test_job:
      stage: test
      script:
         - python calculator.py

multiplication_job:
  stage: test
  script:
    - python calculator.py  # Or modify the command as needed
    # Add any additional commands or setup required for the multiplication job

division_job:
  stage: test
  script:
    - python calculator.py  # Or modify the command as needed
*     # Add any additional comman   
* Here, we have added two new jobs, multiplication_job and division_job, which will execute the calculator program with the respective modules. 
* Customize the script commands in the new jobs according to your requirements. For example, if you have additional setup or dependencies needed for the multiplication or division module, you can add those commands before or after running the calculator program. 
* Save the changes to the .gitlab-ci.yml file. 
Once you've made the necessary changes to the .gitlab-ci.yml file and committed it to the repository, the GitLab CI/CD pipeline will automatically pick up the updated configuration. The pipeline will now include the new stages and jobs for the multiplication and division branches, executing the calculator program with the respective modules.




************************************************************************************************
************************************************************************************************





