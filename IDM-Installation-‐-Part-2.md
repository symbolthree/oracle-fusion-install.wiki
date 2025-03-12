## Create IDM Provisioning File

- After IDM LCM is installed, we can start the provisioning wizard to create a response file, in which it specifies all parameters for all IDM components to use.

```
su - oracle
JAVA_HOME=/oracle/jdk6
export JAVA_HOME
cd /oracle/idm/Oracle_IDMLCM1/provisioning/bin 
./idmProvisioningWizard.sh &
```
- In `Create Response File` screen, select `create a new identity management environment provisioning response file`

- In `Product List` screen, select everything in the product list (default)

- In `Install Location` screen, put the folder as below.  
  - The `Software Repository Location` field is the `<STAGE>` folder; it must contain `installers` folder under it.

![image](https://github.com/user-attachments/assets/bf304099-0570-4cb2-9e43-61af09ae2e6d)

- In `Node Topology` screen, select `Single Host`, and put the FQDM of the `FAIDM` node as Host Name

![image](https://github.com/user-attachments/assets/4c54c4ad-cefc-44e2-9e0c-c17c0dd6acec)

- In `Common Passwards` screen, set `Welcome1` for all IDM users

![image](https://github.com/user-attachments/assets/17bc3ed7-0b1f-4c11-a365-f29582573c43)

- In `OID Configuration` screen, put the ID Store Realm DN as `dc=[hostname], dc=[domain], dc=[top-level domain]`

![image](https://github.com/user-attachments/assets/145742c5-dde0-4d4f-800b-abc8557480f9)

- Use default setting in `ODSM` and `OHS` screens

- In `OIM Configuration` screen, take the default settings. Cookie Domain is `.[hostname].[domain].[top-level domain]`.

![image](https://github.com/user-attachments/assets/899c426b-1a14-40b3-8f05-1cda2e23cbbe)

- In `OID ID Store DB Configuration` screen, enter the `FADB` database info. The SYS password is `Welcome1`.

![image](https://github.com/user-attachments/assets/9d18e992-c53c-4e12-a0aa-a68d856b31bc)

- Use default settings for the rest of the screens. Finally the response file is generated:
```
/oracle/idm/Oracle_IDMLCM1/provisioning/bin/provisioning.rsp
/oracle/idm/Oracle_IDMLCM1/provisioning/bin/provisioning_data/cwallet.sso
```

### Change IDSTORE values in provisioning.rsp
- These 3 parameters are at the end of the file. Replace those values:
```
IDSTORE_OAMADMINUSER=oamadmin
IDSTORE_OAMSOFTWAREUSER=oamLDAP
IDSTORE_OIMADMINUSER=oimLDAP
```


