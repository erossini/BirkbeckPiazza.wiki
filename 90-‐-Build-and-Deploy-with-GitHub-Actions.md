## Build the project

To get started quickly, add a workflow template to the `.github/workflows` directory of the repository.

GitHub provides a workflow template for Node.js that should work for most Node.js projects. The subsequent sections of this guide give examples of how you can customize this workflow template.

1. On GitHub, navigate to the main page of the repository.
2. Under your repository name, click *Actions*.

![image](https://github.com/user-attachments/assets/77315249-a536-46a5-a950-d9fbf0da5644)

3. The "Choose a workflow" page shows a selection of recommended workflow templates. Search for "Node.js".
4. Filter the selection of workflows by clicking *Continuous Integration*.
5. On the "Node.js" workflow, click Configure.
6. Edit the workflow as required. For example, change the Node versions you want to use.
7. Click Commit changes.

The `node.js.yml` workflow file is added to the `.github/workflows` directory of your repository.

## Deploy on Google Cloud from GitHub

1. In the Google Cloud console, on the project selector page, select or create a Google [Cloud project](https://console.cloud.google.com/projectselector2/home/dashboard).
2. [Make sure that billing is enabled for your Google Cloud project](https://cloud.google.com/billing/docs/how-to/verify-billing-enabled#confirm_billing_is_enabled_on_a_project).
3. Enable the Cloud Build and Artifact Registry APIs using this [link](https://console.cloud.google.com/apis/enableflow?apiid=cloudbuild.googleapis.com,%20artifactregistry.googleapis.com&redirect=https:%2F%2Fcloud.google.com%2Fcloud-build%2Fdocs%2Fquickstart-automate&project=bnetwork-342711)
- Open SSH from your Virtual Machine in the Google Cloud
- Run the following command (copy the project id from the list of projects; it is different from the name you choose)

```bash
gcloud init
```

From the Cloud Console, click Activate Cloud Shell.

![image](https://github.com/user-attachments/assets/2a8fe1c1-dd35-42eb-882a-194c2237e9af)

If this is your first time starting Cloud Shell, you're presented with an intermediate screen describing what it is. If you were presented with an intermediate screen, click *Continue*.

![image](https://github.com/user-attachments/assets/a3b721fb-52af-48f1-8b9a-3c124e86e7b2)

It should only take a few moments to provision and connect to Cloud Shell.

Then, run this command

```bash
gcloud auth list
```

and the output should be similar to this screenshot

![image](https://github.com/user-attachments/assets/d9ed16a5-4033-42ba-a483-9ba4a181a50a)

Now, I have to activate my project. For that, run this command

```bash
gcloud config list project
```

![image](https://github.com/user-attachments/assets/585208e1-24de-4cf1-9bd2-7f5cfae76ce5)

Now, from the list of the project, select one of the names and then run the following command (replace `project Id` with your id, in my case the case is `active-century-439609-p7`)

```bash
gcloud config set project <project Id>
```

![image](https://github.com/user-attachments/assets/7ba35e6b-1f76-4dfe-b35c-5027f3fdd60c)

Enable APIs

```bash
gcloud services enable run.googleapis.com \
    cloudbuild.googleapis.com \
    firestore.googleapis.com \
    iamcredentials.googleapis.com
```

![image](https://github.com/user-attachments/assets/0ee1968b-bec0-4d20-8f7b-1bab70cafc88)



```
REGION=<YOUR-REGION>
PROJECT_ID=<YOUR-PROJECT-ID>
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
SERVICE_ACCOUNT="firestore-accessor"
SERVICE_ACCOUNT_ADDRESS=$SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com
```

### Create Google accounts

```bash
gcloud iam service-accounts create $SERVICE_ACCOUNT \
  --display-name="Cloud Run access to Piazza"
```

```bash
gcloud iam service-accounts create serviceAccount --display-name="Cloud Run access to Piazza"
```

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member serviceAccount:$SERVICE_ACCOUNT_ADDRESS \
  --role=roles/datastore.user
```
 

```bash
gcloud projects add-iam-policy-binding active-century-439609-p7 \
  --member serviceAccount:$SERVICE_ACCOUNT_ADDRESS\
  --role=roles/datastore.user
```