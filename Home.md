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






************************************************************************************************
************************************************************************************************




************************************************************************************************
************************************************************************************************




************************************************************************************************
************************************************************************************************





************************************************************************************************
************************************************************************************************





