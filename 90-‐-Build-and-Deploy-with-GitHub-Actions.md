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