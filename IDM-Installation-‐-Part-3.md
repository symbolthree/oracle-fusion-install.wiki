## Provision (Install & Config) IDM

- After creating the response file, we can **finally** able to do the installation and configuration.  All actions will be taken care by the same Wizard program.

- Start the wizard again
```
JAVA_HOME=/oracle/jdk6
export JAVA_HOME
cd /oracle/idm/Oracle_IDMLCM1/provisioning/bin 
./idmProvisioningWizard.sh &
```
- Select `provisioning an identity management environment`.  Choose the file `/oracle/idm/Oracle_IDMLCM1/provisioning/bin/provisioning.rsp`

![image](https://github.com/user-attachments/assets/e78e1fca-4e25-4f7b-b1f7-cd2b4cec1469)

- Take all default and reach `Pre-requsiste Checks` screen

![image](https://github.com/user-attachments/assets/2dcfbfae-aa4f-4327-9f44-18c77ca6fb9a)

- Click "Next" then the process start. It have 7 stages, and each stage has it's own log files. You can check the status of ecah stage by
> tail -f /oracle/idm/config/provisioning/logs/[hostname]/runIDMProvisioning-<stage>.out

![image](https://github.com/user-attachments/assets/e62a775b-6424-4748-8dbe-fe2417aac6d5)

- You need to click `Next` when a stage is done.  So you probably need to check progress periodically. Here is the breakdown of running time for each stage:

| **Stage** | **Time** |
| -- | -- |
| Installation | 35 mins |
| Preconfigure | 30 mins |
| Configure | 12 mins |
| Configure Secondary | 2 mins |
| Post Configure | 16 mins |
| Startup | 12 mins |
| Validation | 1 min |
| **Total** | **108 mins** |

![image](https://github.com/user-attachments/assets/b1865d80-32a0-441c-9c42-0115621e7488)


- Copy the `idmsetup.properties` to STAGE folder.  This file is needed in FA installation.
> `cp /oracle/idm/config/fa/idmsetup.properties <stage>`

