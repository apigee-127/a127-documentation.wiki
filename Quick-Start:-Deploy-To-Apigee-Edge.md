# Quick Start: Deploy Apigee-127 Project to Apigee Edge

To deploy your Apigee 127 project to Apigee Edge you'll need:

* An account on [Apigee.com](https://accounts.apigee.com/accounts/sign_up)
* An Apigee 127 account configured with your Apigee.com account information
   For example: `a127 account create <my_account>`

>Note that if you do not have an Apigee.com account, you'll be prompted to create one when your run this command. 

## Basic path

From the root directory of your Apigee 127 project, run:

    `a127 project deploy`

Apigee 127 bundles up your project and deploys it to Edge. 

## Test your API on Edge

TBD

## Detailed description

The `a127 project deploy` command uses `apigeetool` behind the scenes to deploy your Apigee 127 project to Apigee Edge. 

The command reads your Apigee 127 project account information. 

The `a127 project deploy` with these options:

* -h or --help
    >Prints usage information to standard output

* -a or --account [account]
    >Lets you specify which Apigee 127 account to use. By default, the command takes the currently active account. To see which account is active, do `a127 account list`. 

* -i or --import-only
    >Imports the project to Edge, but does not deploy it. 

* -n or --name [name]
    > Overrides the default name for the project. The default name is `a127-<project_root_folder_name>`. For example, `a127-example-project`.

* -main or --main [main] 
    > Overrides the main Node.js application file. In a new Apigee 127 project, the main file is `<project-folder>/app.js`.

* -b or --base [path]
    >Overrides the base path for the Apigee Edge API proxy deployment. By default, the base path is `/<project-name>`.

* -d or --docs [path]
    >Overrides the base path from where your API's documentation is accessed. The default is `/docs`.

##Examples

TBD





