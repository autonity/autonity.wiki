This guide covers steps to upload logs of the Autonity validator nodes running in Docker to the Centralised Logging Infrastructure

### Step 1: Confirm that `--debug` level logs are enabled and add log-file path
- Make sure that logging verbosity is set to 4 (=debug), do not forget to [pause](https://docs.autonity.org/reference/api/aut/#pausevalidator) the Validator node before doing any such configuration changes that requires node restart.

```
  --verbosity 4                  # Logging verbosity: 0=silent, 1=error, 2=warn, 3=info, 4=debug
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
        # Update package lists
        sudo apt-get update
        # Install required packages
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

# Variables
BUCKET_NAME="<BUCKET_NAME>"  # Replace with your GCP bucket name
LOG_PATH="/var/lib/docker/containers/"  # Directory containing log files
LOG_PREFIX="-json.log"  # Prefix of the log file
YESTERDAY=$(date -d "yesterday" +"%Y%m%d")  # Date format as YYYYMMDD for yesterday's date

# Print the value of YESTERDAY
echo "Yesterday's date: $YESTERDAY"

CONTAINER_NAME="autonity"             # Replace with your container name

# Get the full container ID
CONTAINER_ID=$(docker ps -q --filter "name=${CONTAINER_NAME}")

# Check if the container ID is found
if [ -z "$CONTAINER_ID" ]; then
    echo "No running container found matching the specified criteria."
    exit 1
fi

# Get the full container ID from the filesystem
FULL_CONTAINER_ID=$(docker inspect --format '{{.Id}}' "$CONTAINER_ID" | cut -d'/' -f3)

echo "FULL_CONTAINER_ID: $FULL_CONTAINER_ID"

LOG_FILE="${LOG_PATH}${FULL_CONTAINER_ID}/${FULL_CONTAINER_ID}-json.log-${YESTERDAY}.gz"
#LOG_FILE="/var/lib/docker/containers/${FULL_CONTAINER_ID}/${FULL_CONTAINER_ID}-json.log-${DATE_SUFFIX}.gz"

# Check if the log file exists
if [ ! -f "$LOG_FILE" ]; then
    echo "Log file $LOG_FILE does not exist."
    exit 1
fi

# Path to your service account JSON key
SERVICE_ACCOUNT_JSON="<PATH>/upload-logs/key/service-account-key.json"  # Update with the actual path

# Set the GOOGLE_APPLICATION_CREDENTIALS environment variable to authenticate using the service account
export GOOGLE_APPLICATION_CREDENTIALS="$SERVICE_ACCOUNT_JSON"

# Authenticate the service account
sudo gcloud auth activate-service-account --key-file="$GOOGLE_APPLICATION_CREDENTIALS"

# Check if the file exists and upload it
if [[ -f "$LOG_FILE" ]]; then
    echo "Uploading $LOG_FILE to Google Cloud Storage..."
    sudo gsutil cp "$LOG_FILE" "gs://$BUCKET_NAME"
else
    echo "Log file $LOG_FILE not found. No file to upload for yesterday."
fi

```
### Step 3: Save the Cloud storage service account key
- The GCP cloud storage service account key and bucket name is shared separately, copy it as `upload_logs/key/service-account-key.json` folder

### Step 4: Configure `logrotate` for Autonity Logs
- Add logrotate config file for Autonity
```
sudo vim /etc/logrotate.d/autonity-docker
```
- Add below logrotate config, update the script path accordingly in postrotate section
```bash
/var/lib/docker/containers/*/*.log {
        rotate 4
        daily
        missingok
        notifempty
        compress
        delaycompress
        dateext
        dateformat -%Y%m%d
        sharedscripts
        copytruncate
        postrotate
                <PATH>/upload-logs/scripts.sh
        endscript
}
```
- Run below command to test, it should create rotated log file in `/var/lib/docker/containers/${FULL_CONTAINER_ID}`
```
 logrotate -vf /etc/logrotate.d/autonity
```

