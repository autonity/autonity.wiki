This guide covers steps to upload logs of the Autonity validator nodes running as Systemd unit service to the Centralised Logging Infrastructure

### Step 1: Confirm that `--debug` level logs are enabled and add log-file path
- Make sure that logging verbosity is set to 4 (=debug), do not forget to [pause](https://docs.autonity.org/reference/api/aut/#pausevalidator) the Validator node before doing any such configuration changes that requires node restart.

```
  --verbosity 4                  # Logging verbosity: 0=silent, 1=error, 2=warn, 3=info, 4=debug
```
- Add Autonity log-file path in the systemd unit file as below 
```
------
StandardOutput=append:/var/log/autonity/autonity.log
StandardError=append:/var/log/autonity/autonity.log

[Install]
------
```

### Step 2: Copy helper script to upload logs
- Follow below to create dir and save helper scripts
```
mkdir upload_logs
cd upload_logs && vim scripts.sh
```
- Update the `BUCKET_NAME` and `SERVICE_ACCOUNT_JSON` accordingly in the below script
```bash
#!/bin/bash
# This script install gcloud and uploads the compressed log file of previous day to the cloud storage

# Function to install Google Cloud SDK if not installed
install_gcloud() {
    echo "Google Cloud SDK not found. Installing..."
    # Check if the operating system is Ubuntu or Debian
    if [[ -f /etc/lsb-release ]]; then
        echo "Detected Ubuntu/Debian. Installing gcloud..."
        sudo apt-get update
        sudo apt-get install -y apt-transport-https ca-certificates gnupg
        # Add Google Cloud SDK distribution URI as a package source
        echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
        # Import the Google Cloud public key
        curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
        # Update and install the Google Cloud SDK
        sudo apt-get update
        sudo apt-get install -y google-cloud-sdk
    else
        echo "Unsupported OS. Please install the Google Cloud SDK manually."
        exit 1
    fi
}

# Check if gcloud is installed
if ! command -v gcloud &> /dev/null; then
    install_gcloud
else
    echo "Google Cloud SDK is already installed."
fi

BUCKET_NAME="<BUCKET_NAME>"  # Cloud storage bucket
LOG_PATH="/var/log/autonity/"  # Directory containing log files
LOG_PREFIX="autonity.log"  # Prefix of the log file
# Path to your service account key
SERVICE_ACCOUNT_JSON="/root/upload_logs/key/service-account-key.json" # Update with absolute path of your keyfil
YESTERDAY=$(date -d "yesterday" +"%Y%m%d")  # Date format as YYYYMMDD for yesterday's date

# Print the value of YESTERDAY
echo "Yesterday's date: $YESTERDAY"

# Compressed file from yesterday
log_file="${LOG_PATH}${LOG_PREFIX}-${YESTERDAY}.gz"
echo "log_file: $log_file"

# Set the GOOGLE_APPLICATION_CREDENTIALS environment variable to authenticate using the service account
export GOOGLE_APPLICATION_CREDENTIALS="$SERVICE_ACCOUNT_JSON"
# Authenticate the service account
gcloud auth activate-service-account --key-file="$GOOGLE_APPLICATION_CREDENTIALS"
# Check if the file exists and upload it
if [[ -f "$log_file" ]]; then
    echo "Uploading $log_file to Google Cloud Storage..."
    gsutil cp "$log_file" "gs://$BUCKET_NAME"
else
    echo "Log file $log_file not found. No file to upload for YESTERDAY."
fi
```
### Step 3: Save the Cloud storage service account key
- The GCP cloud storage service account key is shared separately, copy it as `upload_logs/key/service-account-key.json` folder

### Step 4: Configure `logrotate` for Autonity Logs
- Add logrotate config file for Autonity
```
sudo vim /etc/logrotate.d/autonity
```
- Add below logrotate config, update the script path accordingly in postrotate section
```bash
/var/log/autonity/autonity.log
{
        su root syslog
        rotate 7
        daily
        missingok
        notifempty
        compress
        dateext
        dateformat -%Y%m%d
        sharedscripts
        copytruncate
        delaycompress
        postrotate
            /<PATH>/upload_logs/scripts.sh
        endscript
}
```
- Run below command to test, it should create a file 
```
sudo logrotate -vf /etc/logrotate.d/autonity
```

