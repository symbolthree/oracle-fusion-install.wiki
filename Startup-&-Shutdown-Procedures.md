# Overall Procedures
## Start Sequence
- `FADB` Start the Fusion Applications transaction database.
- `FAIDM` Start the Oracle Identity Management environment.
- `FUSION` Start Node Manager.
- `FUSION` Start the Administration Servers in all the domains.
- `FUSION` Start the Managed Servers.
- `FUSION` Start the Oracle Business Intelligence components.
- `FUSION` Start the Oracle HTTP Server

## Stop Sequence
- `FUSION` Stop the Managed Servers.
- `FUSION` Stop the Oracle HTTP Server.
- `FUSION` Stop the Oracle Business Intelligence components.
- `FUSION` Stop the Administration Servers.
- `FUSION` Stop the Managed Servers.
- `FAIDM` Stop the Oracle Identity Management Environment.
- `FADB` Stop the Oracle Database.

## IDM
- After provisioning, a set of standard control scripts is created and it can be used to start/stop the envrionment in one action.
```
su - oracle
cd /oracle/idm/config/scripts
./startall.sh Welcome1 Welcome1
or
./stopall.sh Welcome1 Welcome1
```
- The 1st argument is the node manager password, and 2nd argument is the Weblogic admin password.

## FUSION






