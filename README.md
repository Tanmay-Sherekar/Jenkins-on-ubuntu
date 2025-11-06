# Jenkins-on-ubuntu
Installation Steps Jenkins On Ubuntu AWS


Install Jenkins On Ubuntu________________________________________
🚀 Step-by-Step Jenkins Installation on Ubuntu
1. Update and upgrade system packages
sudo apt update && sudo apt upgrade -y
________________________________________
2. Install Java (required for Jenkins)
Jenkins runs on Java. The latest versions support Java 11 or Java 17.
sudo apt install fontconfig openjdk-17-jre -y
👉 Check if Java is installed:
java -version
You should see something like:
openjdk version "17.0.x" 202x-xx-xx
________________________________________
3. Add the Jenkins repository and key
Import the GPG key and add the Jenkins apt repository.
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
Then add the Jenkins repository:
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
________________________________________
4. Install Jenkins
Update your package index and install Jenkins:
sudo apt update
sudo apt install jenkins -y
________________________________________
5. Enable and start Jenkins service
sudo systemctl enable jenkins
sudo systemctl start jenkins
Check Jenkins service status:
sudo systemctl status jenkins
It should show active (running).
________________________________________
6. Open firewall for Jenkins (port 8080)
If you have UFW (Uncomplicated Firewall) enabled, open port 8080:
sudo ufw allow 8080
sudo ufw status
________________________________________
7. Access Jenkins from your browser
Open your browser and go to:
http://your_server_ip_or_domain:8080
For local setup:
http://localhost:8080
________________________________________
8. Get the initial admin password
Jenkins will ask for an unlock key during first setup. Run:
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
Copy the password and paste it into the browser prompt.
________________________________________
9. Finish setup
•	Click “Install suggested plugins” (recommended)
•	Create your Admin user
•	Set Jenkins URL and save
✅ Jenkins is now installed and ready!
________________________________________
Optional: Manage Jenkins with systemctl
•	Restart Jenkins:
•	sudo systemctl restart jenkins
•	Stop Jenkins:
•	sudo systemctl stop jenkins
•	Check logs:
•	sudo journalctl -u jenkins -f
________________________________________


