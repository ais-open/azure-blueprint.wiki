### Introduction
Azure is one of the leading platforms in the industry that provides a vast collection of integrated cloud services related to analytics, computing, networking, data storage, and much more. Azure also offers a user-friendly web interface called Azure Portal where you can manage individual cloud services. However, deploying a cloud infrastructure that contains several virtual machines, databases, and load balancers etc., is still a manual process that is prone to human error which can lead to inconsistent behavior and unexpected results.

To alleviate the burdens that come along with these potential inconsistencies, Azure offers a feature where you can deploy cloud resources with a JSON template that functions as a deployment configuration file. With nothing but a terminal or a PowerShell session, you can spin up an entire cloud infrastructure with a few commands. Even though you might spend some time creating the initial JSON template, subsequent deployments of that same infrastructure will be much faster and more consistent than deploying with Azure Portal alone.

Azure provides example templates for a variety of different cloud infrastructure patterns. You can check them out [here](https://github.com/Azure/azure-quickstart-templates). Each folder within this project contains two files:
1. azuredeploy.json - this is your main template or configuration file; this should expose a set of parameters that you can use to configure your deployment
2. azuredeploy.parameters.json - this is a parameter configuration file that you can deploy along with your main template; this file will contain the specific values for your configuration

There is a lot of material available online regarding how to properly create these templates. I've provided some links below to help guide you:
1. [Authoring Azure ARM Templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-authoring-templates)
2. [Best Practices for authoring Azure ARM Templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-template-best-practices)
3. [Azure ARM Template Functions](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-functions)

Let's Take a look at [this specific example](https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/101-vm-simple-linux/azuredeploy.json) of a template that can be used to create a simple linux virtual machine with a public IP Address inside a virtual network.

By looking at the example above, we can see that Azure ARM templates are divided into four main sections. Each section corresponds with a top level property on the JSON object represented in the file from the link above:
- **parameters** (Object) - this is where you want to expose any configuration values that can configured by the user who is deploying the template. You can also validate parameters by listing accepted values as well as providing the parameter type (string, boolean, array, integer etc.) and default values. If you do not provide a default value, the parameter will function as a mandatory parameter that must be passed into the template for the deployment to work. Here are some examples:
  ```
  "skuName": {
    "type": "string",
    "allowedValues": [
      "Standard_Small",
      "Standard_Medium",
      "Standard_Large"
    ],
    "defaultValue": "Standard_Medium",
    "metadata": {
      "description": "Sku Name"
    }
  },
  "capacity": {
    "type": "int",
    "minValue": 1,
    "maxValue": 10,
    "defaultValue": 2
  },
  "IPAddresses": {
    "type": "array",
    "defaultValue": [{"IpAddress":"10.200.0.6"}, {"IpAddress":"10.200.0.7"}]
  }

  ```
- **variables** (Object) - this is where you will put any constants that will be used for the deployment process
- **resources** (Array of objects)- here you will create a list of resources to be deployed. Each resource can be configured using references to the parameters and variables sections. A resource can be a variety of things including, but not limited to, a virtual machine, virtual network, storage account, virtual machine extension, public ip address, or a load balancer. You can even have a resource that acts as a sub template that provisions several other resources from another template file (I will touch more on this later)
- **outputs** (Array of Objects) - you can place references to parameters and variables here; when the deployment is complete, these parameters and variables will be available to use for subsequent deployments

Study the template in the link provided above and understand how it fits together. It's important to take note of the following things:
- Referencing items in the parameter and variable section within the resources and outputs section.
- Using built in template functions; some important ones to know that I use a lot are concat(), uniqueString(), resourceGroup.id(), and copyIndex(). Visit [this](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-functions) link for more information. copyIndex() is very useful when you want to dynamically deploy
- Understanding how to use the dependsOn parameter within the resources section; with this feature, you can run sub deployments in parallel or in series. This is extremely important because some resources need to be deployed before others in order for the deployment process to work.

Alternatively, you can create a cloud infrastructure in Azure Portal and export a template that you can use in the future. However, since there is not one specific way to organize a template for a specific environment, I tend to avoid this route, especially with more complicated infrastructure patterns. I like knowing how my template fits together and what parameters/variables my resources are being derived from. If you create the template yourself, you will have an easier time debugging down the road.

### A more complicated example: Nesting and linking templates together

The example in the previous section is a template for a relatively simple cloud infrastructure. As you can see, an ARM template can still get pretty long even when the respective infrastructure is relatively simple. I was recently assigned a task to create an ARM template for a cloud infrastructure environment that included:
1. 2 SQL Databases with Always On configured
2. An Active Directory with two domain controllers
3. 1 Application gateway or Layer 7 Load balancer that handles routing to two ***scalable*** application servers

If you don't know what some of the things are above, don't worry -- it's not important to understand this post. Still, you can imagine how large the template would be to create this model.

In order to make a template more readable and easy to reason about, you can create a main template that is made up smaller nested templates instead of cloud resources (virtual networks, virtual machines, public IP addresses etc.) -- you can then organize specific cloud resources together within these nested templates. As a result, your top level or main template will contain all the necessary parameters for each sub deployment template. Each sub deployment template will only contain parameters related to its own deployment.

If we use nesting for the example above, we could have one nested template to deploy base cloud resources like virtual networks and network security groups, one template to deploy and configure our Active directory, one template to deploy and configure the SQL Always on databases, one template to deploy our application resources, and one template to configure and deploy our application gateway. That is only one way to do it -- there are plenty of ways to configure your deployment to best fit your needs.

You will need to host your nested template files somewhere online -- this could either be on Github (publicly available), an azure storage account (publicly or privately available), or any other similar service. After you do that, you can link to each template within your main deployment template. I won't go into detail on how to do this, but definitely check out [this resource](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-linked-templates) on the topic. You can also use this method of linking to external resources when you want to use a script for a virtual machine extension or desired state configuration (DSC). I will touch more on this later. A lot of the more complicated infrastructure patterns in the [azure quick start Github project](https://github.com/Azure/azure-quickstart-templates) use nesting as a best practice.

### Shared Access Tokens

If you are privately storing your templates on an Azure Storage Blob, you will need to generate a shared access token that you can append onto the url of the your template files. Once you generate a shared access token, you can use it to deploy your main template hosted in your Azure Storage Blob. You also have to pass in the shared access token as a parameter to your main template so you can use it to construct your nested template urls. There are no built in ARM template functions to create these so you must generate them using PowerShell. See lines 50-53 of [this script](https://gist.github.com/davoodharun/1d0ef9b250dcac34aac6456145aa7d54) for an example on how to do this. I will go over this script in more detail in the section about Azure Automation and RunBooks.

## Deploying Azure ARM templates with PowerShell

After you've created your template, you can use PowerShell to actually to kick off the deployment process. PowerShell is a great tool with a ton of features to help automate Azure processes. In order to deploy Azure ARM Templates with PowerShell, you will need to install the Azure PowerShell cmdlets. You can do this simply run the following command inside a PowerShell session.

```
Install-Module AzureRM
```

Check out [this link](https://docs.microsoft.com/en-us/powershell/azureps-cmdlets-docs/) for more information on installing Azure PowerShell Cmdlets. PowerShell works best on a Windows platform, although there is a version now out for Mac that you can checkout [here](https://github.com/PowerShell/PowerShell/blob/master/docs/installation/linux.md#macos-1011). You can also use [Azure CLI](https://docs.microsoft.com/en-us/azure/xplat-cli-install) to do the same thing. PowerShell and Azure CLI are easy and quick ways to create resources without using the Portal.

Even though I primarily use a mac computer for development work, I still chose to stick with PowerShell. I will talk more about this in the next section.

To deploy your ARM template to azure, follow the instructions provided [here](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-deploy). Take note on the different ways you can deploy a template, specifically on how to pass in template parameters as a local or external parameter file. I'll summarize these below:
  1. Login to your Azure account / subscription - this will prompt you with an interactive login

    ```
    # Azure Gov
    Add-AzureRmAccount -EnvironmentName AzureUSGovernment
    ```

    ```
    # Azure Commercial
    Add-AzureRmAccount
    ```

  2. Create a resource group

    ```
    New-AzureRmResourceGroup -Name ExampleResourceGroup -Location "West US"
    ```

  3. Deploy template to resource group

    ```
    # Deploy using a local template and parameter file
    New-AzureRmResourceGroupDeployment -Name ExampleDeployment -ResourceGroupName ExampleResourceGroup -TemplateFile c:\MyTemplates\example.json -TemplateParameterFile c:\MyTemplates\example.params.json
    ```

    ```
    # Deploy with a local template file and inline parameters
    New-AzureRmResourceGroupDeployment -Name ExampleDeployment -ResourceGroupName ExampleResourceGroup -TemplateFile <PathToTemplate> -myParameterName "parameterValue"
    ```

    ```
    # Deploy with an external template and parameter file
    New-AzureRmResourceGroupDeployment -Name ExampleDeployment -ResourceGroupName ExampleResourceGroup -TemplateUri <LinkToTemplate> -TemplateParameterUri https://raw.githubusercontent.com/exampleuser/MyTemplates/master/example.params.json
    ```

The parameter file mentioned in the steps above is just be another JSON template file that contains the name and value of the parameter you want to deploy your template with. Check out Azure's Github page for [quickstart templates](https://github.com/Azure/azure-quickstart-templates) to see examples of these parameter files.

We want to focus on the last method described above where we deploy our infrastructure with an externally linked template and parameter template. This is important because this consolidates our deployment configuration to a single file of parameters. This gives us some flexibility if we want to deploy several environments of the same infrastructure with different configurations. The other alternative would be to use inline parameters. However, with more complex infrastructure patterns, using inline parameters would make your scripts less readable and harder to execute because of the large number of parameters involved.
