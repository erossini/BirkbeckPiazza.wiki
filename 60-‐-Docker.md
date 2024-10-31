## What is Docker?
[Docker](https://www.docker.com/) is:

- an [open-source project](https://github.com/docker/docker) for automating the deployment of [ applications](https://puresourcecode.com/tools/start-with-docker/?_gl=1*1l6d9l*_gcl_au*MTEzOTEzOTcwMy4xNzI2NTMwNzI1#) as portable, self-sufficient containers that can run on the cloud or on-premises
- is also a [company](https://www.docker.com/) that promotes and evolves this technology, working in collaboration with cloud (like [Azure](https://puresourcecode.com/dotnet/azure/azure-treasures-in-the-cloud/)), [Linux](https://puresourcecode.com/category/tools/linux/), and [Windows](https://puresourcecode.com/tag/windows10/) vendors, including [Microsoft](https://puresourcecode.com/category/news/microsoft/).

![image](https://github.com/user-attachments/assets/a8790a2c-8507-423b-88ad-2a38d6d6d933)

So, Docker containers can run anywhere, on-premises in the customer datacenter, in an external service provider or in the cloud, on Azure. Docker image containers can run natively on Linux and Windows. However, Windows images can run only on Windows hosts and Linux images can run on Linux hosts and Windows hosts (using a Hyper-V Linux VM, so far), where host means a server or a VM.

Then, developers can use development environments on Windows, Linux, or macOS. On the development computer, the developer runs a Docker host where Docker images are deployed, including the app and its dependencies. Developers who work on Linux or on macOS use a Docker host that is Linux based, and they can create images only for Linux containers. Developers who work on Windows can create images for either Linux or Windows Containers.

For more information about Docker, you can read those posts:
- [Start with Docker](https://www.puresourcecode.com/tools/start-with-docker/)
- [Useful Docker commands](https://www.puresourcecode.com/tools/docker/useful-docker-commands/)
- [Pull Docker image from ACR in pipelines](https://www.puresourcecode.com/tools/azure-tools/pull-docker-image-from-acr-in-pipelines/)
- [Deploy ShinyApps with Azure and Docker](https://www.puresourcecode.com/tools/azure-tools/deploy-shinyapps-with-azure-and-docker/)

## Create a Dockerfile

To create a container, I use `Docker` and it has to know how to make the container and what to add to it. For this reason, I have to create in the root of the project, a file called `Dockerfile` with the following content:

```docker
FROM node:latest

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

This script tells Docker that it has to use a common image with the name `node:latest` available in the Docker Public Registry. The application will be saved in the `WORKDIR` `app`. In order to run the application, it has to copy all the packages in the `package.json` or `package-lock.json` folder. Then, copy all the files in the current folder in the `/app` folder. The application will respond on port `3000` from the internal Docker container. To run the application, the command `CMD` to use is via `node` and the file `app.ja` is the main file passed as a parameter.

## Create a container

Now, from the root of the project, open a `Terminal` or `Command Prompt` and run this command.

```bash
docker image build -t piazza-container .
```

With this command, Docker makes the image of the application and creates a container called `piazza-container`. If you have installed Docker application on your local machine, you will see the image there.

## Run a container on your local machine

Next step is to run the container from the local machine. Easily, it is possible to run the container from the Docker application. If you want to use the command, this is the one to use:

```bash
docker container run -d --name piazza --publish 3000:3000 piazza-container
```

![image](https://github.com/user-attachments/assets/6b30e9a6-7a2a-4bbc-b928-acd69969b3f8)

## Deploy using Docker Hub

### Using Docker website

First, I have to create an account in [Docker](https://www.docker.com/). After that, I have access to my profile and I can create a new repository where to upload my container.

![image](https://github.com/user-attachments/assets/3f7ca9ec-2324-44ea-bcd9-81fe7832b0be)

My repository is called `piazza` and it is `public`. A `public` repository means that any Docker user can see it and install it. After the creation of the repository, I see it in the **Repositories** tab.

![image](https://github.com/user-attachments/assets/23e7f976-8be1-4dcc-87aa-8bd00bcacd46)

If I click on this repository, I see all the details. At the moment, the repository is empty.

![image](https://github.com/user-attachments/assets/0e36969d-84cf-4c8c-bd84-c8fb9db24722)

Now, my focus is on my local machine. In order to publish an image, I have to build the container with the same name I have in the Docker Hub. 

### Build the container locally

In my case, the name is `piazza` and I have also to indicate the username. So, the final name is `username\container`. For example, in this case, the container has the name `erossiniuk/piazza`. 

In the `Terminal` in the Visual Studio Code, I can run the following command

```powershell
docker build -t erossiniuk/piazza .
```

and the container will be built locally. I can see in my Docker Desktop that another container has been created.

![image](https://github.com/user-attachments/assets/33f33434-6bae-4ac7-8c30-b0931ed1911a)

Then, to push the container in the Docker Hub, I have 2 options:

- from the Docker Desktop I can click on the 3 dots for the container `erossiniuk/piazza` and then click the option `Push to Docker Hub`.

![image](https://github.com/user-attachments/assets/936f69ef-fbc9-40a6-877d-aac3d5264157)

- push the container from the Terminal using the following command:

```powershell
docker push erossiniuk/piazza
```

Automatically, the tag `latest` in Docker is created. Whenever I push a new container for this repository, the latest image gets the tag `latest`.

### Prepare the virtual machine

Now, open a SSH connection with your virtual machine or go to the Terminal of the virtual machine. First, check if the list of packages are update using this command:

```bash
sudo apt update
```

Allow the operation to complete. To install Docker on Ubuntu, in the terminal window enter the command:

```bash
sudo apt install docker.io
```

The Docker service needs to be set up to run at startup. To do so, type in each command followed by enter:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Start the container

So, the container for the `piazza` project is now availbale on the Docker Hub. From the console of the virtual machine, I download the image using this command:

```bash
sudo docker pull erossiniuk/piazza:latest
```

Now that I have the container in my virtual machine, I tell Docker to start the virtual machine and restart it if the machine will be restarted.

```bash
sudo docker run -d -v /var/run/docker.sock:/var/run/docker.sock -p 8080:3000 erossiniuk/piazza
```

The port `8080` is related to the virtual machine and I have to be sure that this port is open for the public. `3000` is the port of the project, configured in the `app.js`.

If you want to see the API definition from Swagger of my project, you can open this link 

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

This link will be deactivated after November 30, 2024.

#### Note

Because the port 80 (HTTP) on my virtual machine is used, I have to add a `Firewall rule` in the `Firewall policies`. This rule is to open the port 8080 to the public network.
 
![Firewall policies in Google Cloud](https://github.com/user-attachments/assets/38b68154-4c96-4560-ad6e-19e974415499)


### Test on the virtual machine

I like to test on the virtual machine if the port mapping between Docker and the machine is correct and working. Because I'm in the SSH connection and I don't have any UI, I use *command line browsers*.

#### W3M

`w3m` is a popular open-source text-based web browser for the terminal. Even though the original project is no longer active, an active version of it is being maintained by a different developer Tatsuya Kinoshita.

w3m is quite simple and supports SSL connections, colours, and in-line images as well. Of course, depending on what resource you are trying to access, things might look different on your end. As per my quick test, it didn’t seem to load up [DuckDuckGo](https://duckduckgo.com/?ref=puresourcecode.com) but I could use Google in terminal just fine.

You can simply type w3m in the terminal to get help after installation. If you’re curious, you can also check out the repository at [GitHub](https://github.com/tats/w3m?ref=puresourcecode.com).

##### How to install and use w3m?

W3M is available on most of the default repositories for any Debian-based Linux distribution. If you have an Arch-based distro, you might want to check [AUR](https://itsfoss.com/aur-arch-linux/) if it’s not available directly.

For Ubuntu, you can install it by typing in:

```bash
sudo apt install w3m w3m-img
```

Here, we are installing the w3m package along with image extension for in-line image support. Next, to get started, you have to simply follow the command below:

```bash
w3m puresourcecode.com
```

#### Linx

`Lynx` is yet another open-source command line browser which you can try. Fortunately, more websites tend to work when using Lynx, so I’d say it is definitely better in that aspect. I was able to load up DuckDuckGo and make it work.

In addition to that, I also noticed that it lets you accept/deny cookies when visiting various web resources. You can set it to always accept or deny as well. So, that’s a good thing.

On the other hand, the window does not re-size well while using it from the terminal. I haven’t looked for any solutions to that, so if you’re trying this out, you might want to do that. In either case, it works great, and you get all the instructions for the keyboard shortcuts right when you launch it in the terminal.

##### How to install Lynx?

Unlike w3m, you do get some Win32 installers if you’re interested in trying. But, on Linux, it is available on most of the default repositories.

For Ubuntu, you just need to type in:

```bash
sudo apt install lynx
```

To get started, you just have to follow the command below:

```bash
lynx puresourcecode.com
```

Here, you just need to replace the example website with the resource you want to visit.

If you want to explore the packages for other Linux distros, you can check out their [official website resources](https://lynx.invisible-island.net/lynx-resources.html?ref=puresourcecode.com).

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