All steps below are tailored to your current project (qwiklabs-gcp-04-a52141787596) and the requested location (us-east1 / us-east1-c).

Step 1: Set Up Environment Variables and Configure Defaults
Before starting, open your Cloud Shell and run the following commands to initialize your configuration:

gcloud config set project qwiklabs-gcp-04-a52141787596
gcloud config set compute/region us-east1
gcloud config set compute/zone us-east1-c
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 2: Configure a Service Account Using the gcloud CLI
Create the required devops service account:

gcloud iam service-accounts create devops --display-name="devops"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 3: Grant IAM Permissions to the Service Account
Assign the required roles (Compute Instance Admin and Service Account User) to the devops service account at the project level:

# Grant Compute Instance Admin
gcloud projects add-iam-policy-binding qwiklabs-gcp-04-a52141787596 \
    --member="serviceAccount:devops@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --role="roles/compute.instanceAdmin"

# Grant Service Account User
gcloud projects add-iam-policy-binding qwiklabs-gcp-04-a52141787596 \
    --member="serviceAccount:devops@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --role="roles/iam.serviceAccountUser"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 4: Create a Compute Instance with the Service Account Attached
Create a new VM instance named vm-2 using the devops service account:

gcloud compute instances create vm-2 \
    --zone=us-east1-c \
    --machine-type=e2-medium \
    --service-account="devops@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --scopes="cloud-platform"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 5: Create a Custom Role Using a YAML File
In Cloud Shell, create a YAML definition file named role-definition.yaml to include the cloudsql.instances.connect and cloudsql.instances.get permissions:

cat <<EOF > role-definition.yaml
title: "Custom Role"
description: "Custom role with Cloud SQL permissions"
stage: "GA"
includedPermissions:
- cloudsql.instances.connect
- cloudsql.instances.get
EOF
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Execute the gcloud command to create the role at the project level:

gcloud iam roles create customRole \
    --project=qwiklabs-gcp-04-a52141787596 \
    --file=role-definition.yaml
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 6: Use Client Libraries to Access BigQuery from a Service Account
Create a service account named bigquery-qwiklab:

gcloud iam service-accounts create bigquery-qwiklab --display-name="bigquery-qwiklab"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Assign the BigQuery Data Viewer and BigQuery User roles to this new service account:

gcloud projects add-iam-policy-binding qwiklabs-gcp-04-a52141787596 \
    --member="serviceAccount:bigquery-qwiklab@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --role="roles/bigquery.dataViewer"

gcloud projects add-iam-policy-binding qwiklabs-gcp-04-a52141787596 \
    --member="serviceAccount:bigquery-qwiklab@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --role="roles/bigquery.user"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Create a Compute Engine instance named bigquery-instance with the bigquery-qwiklab service account attached:

gcloud compute instances create bigquery-instance \
    --zone=us-east1-c \
    --machine-type=e2-medium \
    --service-account="bigquery-qwiklab@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com" \
    --scopes="cloud-platform"
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

SSH into the bigquery-instance VM:

gcloud compute ssh bigquery-instance --zone=us-east1-c
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Once connected inside the VM, configure Python and install the required BigQuery client libraries:

# Update package lists and install python3 pip
sudo apt-get update && sudo apt-get install -y python3-pip python3-venv

# Set up a virtual environment and activate it
python3 -m venv bq_env
source bq_env/bin/activate

# Install the client libraries
pip3 install google-cloud-bigquery pandas pyarrow db-dtypes
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Create the Python script query.py to query the public dataset:

cat <<EOF > query.py
from google.cloud import bigquery

# The client automatically discovers credentials from the attached VM service account
client = bigquery.Client()

query = """
SELECT name, SUM(number) as total_people
FROM \`bigquery-public-data.usa_names.usa_1910_2013\`
WHERE state = 'TX'



Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Run the Python script to verify access and view the dataset query results:

python3 query.py
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Type exit to close the SSH session and return to your Cloud Shell environment.



------------------------------------------------------------------------------------------------


Qwiklabs scoring script is looking for a specific syntax and query format inside query.py on your bigquery-instance VM.

Specifically, the grading engine checks if you are using compute_engine.Credentials with the exact service account email, if your SQL query includes GROUP BY name, state, and if you output the result using to_dataframe().

To resolve this, SSH back into bigquery-instance and update the file with the exact structure required by the Qwiklabs grading system.

Step 1: SSH back into bigquery-instance
Run this command in your Cloud Shell:

gcloud compute ssh bigquery-instance --zone=us-east1-c
Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 2: Install the Required Pandas and Dataframe Libraries
Ensure all dependencies required for the dataframe output are installed inside the VM:
pip3 install pandas pyarrow db-dtypes google-cloud-bigquery --break-system-packages


# If using a virtual environment, activate it first:
# source bq_env/bin/activate

pip3 install pandas pyarrow db-dtypes google-cloud-bigquery --break-system-packages

Step 3: Recreate query.py with the Exact Script Structure
Run the following command in the SSH terminal to overwrite query.py with the exact canonical code:

cat << 'EOF' > query.py
from google.auth import compute_engine
from google.cloud import bigquery

# Initialize credentials for the specific service account
credentials = compute_engine.Credentials(
    service_account_email='bigquery-qwiklab@qwiklabs-gcp-04-a52141787596.iam.gserviceaccount.com'
)

# SQL Query must include both name and state in the GROUP BY clause

Generated code may be subject to license restrictions not shown here. Use code with care. Learn more 

Step 4: Run the Script
Execute the script:

python3 query.py

It should output a clean tabular list of names and totals.
