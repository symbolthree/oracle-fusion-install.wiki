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

- Start the provisioning wizard again, and 

![image](https://github.com/user-attachments/assets/5dd21d66-632e-495d-9dca-1505a17b39a0)

- Keep going to the `Prerequisite Check` screen


