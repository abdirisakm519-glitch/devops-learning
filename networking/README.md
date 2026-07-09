# Networking Assignment

In this task, I bought a domain on Cloudflare and connected it to an EC2 instance running NGINX on port 80.

## Step 1: Buying a Domain

I went to Cloudflare and registered `abdirisakdevops.uk`.

![Cloudflare domain purchase](./screenshots/cloudflare%20purchase.png)

## Step 2: Launching the EC2 Instance

I launched an Ubuntu instance on AWS, using a t3.micro instance type.

![Launching EC2 instance](./screenshots/Launching%20EC2%20.png)

## Step 3: Configuring the Security Group

I opened port 80 for HTTP and port 22 for SSH (restricted to my IP).

![Security group rules](./screenshots/03-security-group.png)

## Step 4: Installing NGINX

sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx

I connected via SSH and installed NGINX... ![Proof of SSH connection to EC2](./screenshots/proof-of-ssh.png)



## Result

The site loads successfully at nginx.abdirisakdevops.uk

![Final result - site loading via custom domain](./screenshots/result.png)
