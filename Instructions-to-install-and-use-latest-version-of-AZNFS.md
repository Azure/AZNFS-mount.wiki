# Step 1: Install AZNFS 

These first add the Microsoft official repository and then install the AZNFS package. 

## SUSE: 

1. curl -sSL -O https://packages.microsoft.com/config/$(source /etc/os-release && echo "$ID/${VERSION_ID%%.*}")/packages-microsoft-prod.rpm 

2. sudo rpm -i packages-microsoft-prod.rpm 

3. rm packages-microsoft-prod.rpm 

4. sudo zypper refresh 

5. sudo zypper install -y aznfs 

  

## Debian/Ubuntu: 

1. curl -sSL -O https://packages.microsoft.com/config/$(source /etc/os-release && echo "$ID/$VERSION_ID")/packages-microsoft-prod.deb 

2. sudo dpkg -i packages-microsoft-prod.deb 

3. rm packages-microsoft-prod.deb 

4. sudo apt -y update 

5. sudo apt install -y aznfs 


## RHEL 8 and above/CentOS: 

1. curl -sSL -O https://packages.microsoft.com/config/$(source /etc/os-release && echo "$ID/${VERSION_ID%%.*}")/packages-microsoft-prod.rpm 

2. sudo rpm -i packages-microsoft-prod.rpm 

3. rm packages-microsoft-prod.rpm 

4. sudo yum -y check-update --refresh 

5. sudo yum install -y aznfs 

 

## AlmaLinux: 

1. curl -sSL -O https://packages.microsoft.com/config/$(source /etc/os-release && echo "alma/${VERSION_ID%%.*}")/packages-microsoft-prod.rpm 

2. sudo rpm -i packages-microsoft-prod.rpm 

3. rm packages-microsoft-prod.rpm 

4. sudo yum -y check-update --refresh 

5. sudo yum install -y aznfs  

  

# Step 2: Setup initial configuration 

Make a copy of the sample config file. For now you don't need to make any changes to the config (the default should be fine for most users), but if you need to change any config, that's where you will be changing.
 
  cp /opt/microsoft/aznfs/data/sample-turbo-config.yaml /opt/microsoft/AZNFS/data/turbo-config.yaml 


# Step 3: Mount Blob NFS share using the Updated AZNFS client 
  Replace yourstorageaccount and yourcontainer with your actual Blob NFS account and container names and also the mountpoint directory name

  mount -t aznfs -o vers=3,turbo yourstorageaccount.blob.core.windows.net:/yourstorageaccount/yourcontainer /mnt/folder1 

 
