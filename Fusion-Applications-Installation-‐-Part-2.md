Now we're in the final provisioning step, the most time-consuming and CPU/memory intensive procedure. 

- In order by pass the pre-req checking, some requirements are needed to be changed inside the Ant script:

> /oracle/prov/provisioning/provisioning-build/fs-build.xml

```
From
<validateFileSystem path="${provisioning.setup.common.core.default.home.top}" 
  spaceRequiredInMb="${provisioning.setup.common.core.disk.space.required.in.mb}" />
To
<validateFileSystem path="${provisioning.setup.common.core.default.home.top}" spaceRequiredInMb="0" />
```

> /oracle/prov/provisioning/provisioning-build/common-preverify-build.xml
- Change the attribute value of `spacerequiredinmb` to "0"
e.g. 
```
From
<validateFileSystem path="${provisioning.setup.common.core.default.local.domain.home.top}"
  spacerequiredinmb="${provisioning.setup.common.core.local.domain.disk.space.required.in.mb}"/>
To
<validateFileSystem path="${provisioning.setup.common.core.default.local.domain.home.top}" spacerequiredinmb="0"/>
```

- Start the provisioning wizard again, and select the provisioning response file just created:
```
cd /oracle/prov/provisioning/bin
./provisioningWizard.sh -ignoreSysPrereqs true &
```

![image](https://github.com/user-attachments/assets/5dd21d66-632e-495d-9dca-1505a17b39a0)

- Keep going to the `Prerequisite Check` screen, click "Next" to start the installation process.

![image](https://github.com/user-attachments/assets/d8ccd72e-e462-44d2-8a56-7556e5081410)

- For any stage, the progress can be found in the output file:
> tail -f /oracle/fusion/logs/provisioning/planXXXXXX/[hostname]/runProvisioning-[stage].out

- The entire provisioning have 7 stages, and for FAH configuration, this is the time breakdown:

| Stage | Time |
| -- | -- |
| Installation | 65 mins |
| Preconfigure | 41 mins |
| Configure | 145 mins |
| Configure Primary / Secondary | 8 mins |
| Postconfigure | 95 mins |
| Startup | 21 mins |
| Validation | 5 mins |