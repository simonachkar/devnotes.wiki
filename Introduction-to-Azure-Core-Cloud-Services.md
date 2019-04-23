## Creating a VM `az vm create`
A VM is defined by:
- Size
- Region
- Network
- Resource Group

```shell
az vm create \
  --name myVM \
  --resource-group MyResourceGroup \
  --image UbuntuLTS \
  --location eastus \
  --size Standard_DS2_v2 \
  --admin-username azureuser \
  --generate-ssh-keys
```

### Verifying that VM is running `az vm get-instance-view`

```shell
az vm get-instance-view \
  --name myVM \
  --resource-group MyResourceGroup
  --output table # table, tsv 
```

## Add a web server (nginx)

### Custom Script Extension `az vm extension set`
The Custom Script Extension is an easy way to download and run scripts on your Azure VMs. It's just one of the many ways you can configure the system once your VM is up and running.

```shell
az vm extension set \
  --resource-group MyResourceGroup\
  --vm-name myVM \
  --name customScript \
  --publisher Microsoft.Azure.Extensions \
  --settings "{'fileUris':['https://raw.githubusercontent.com/MicrosoftDocs/mslearn-welcome-to-azure/master/configure-nginx.sh']}" # link to script \
  --protected-settings "{'commandToExecute': './configure-nginx.sh'}"
```

#### Open VM Ports `az vm open-port`

```shell
az vm open-port \
  --name myVM \
  --resource-group MyResourceGroup \
  --port 80
```

### Verify the configuration `az vm show`

```shell
az vm show \
  --name myVM \
  --resource-group MyResourceGroup \
  --show-details \
  --query [publicIps] \
  --output tsv
```

## Scale up `az vm resize`

```shell
az vm resize \
  --resource-group MyResourceGroup \
  --name myVM \
  --size Standard_DS3_v2
```

```shell
az vm show \
  --resource-group MyResourceGroup \
  --name myVM \
  # query output which is a json file
  --query "hardwareProfile"  \
  --output tsv
```
