Now we're going to start the final provisioning step, the most time-consuming and CPU/memory intensive procedure.

- In order by pass the pre-requisite checking, some requirements are needed to be changed inside the Ant script:

> /oracle/prov/provisioning/provisioning-build/fs-build.xml

```
From
<validateFileSystem path="${provisioning.setup.common.core.default.home.top}" 
  spaceRequiredInMb="${provisioning.setup.common.core.disk.space.required.in.mb}" />
To
<validateFileSystem path="${provisioning.setup.common.core.default.home.top}" spaceRequiredInMb="0" />
```

> /oracle/prov/provisioning/provisioning-build/common-preverify-build.xml

```
From
<validateFileSystem path="${provisioning.setup.common.core.default.local.domain.home.top}"
  spacerequiredinmb="${provisioning.setup.common.core.local.domain.disk.space.required.in.mb}"/>
To
<validateFileSystem path="${provisioning.setup.common.core.default.local.domain.home.top}" spacerequiredinmb="0"/>
```
- Change the attribute value of `spacerequiredinmb`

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

- The entire provisioning have 7 stages, and for FAH configuration, this is the time breakdown in my environment:

| Stage | Time |
| -- | -- |
| Installation | 65 mins |
| Preconfigure | 41 mins |
| Configure | 145 mins |
| Configure Primary / Secondary | 8 mins |
| Postconfigure | 95 mins |
| Startup | 21 mins |
| Validation | 5 mins |
| **TOTAL** | **380 mins (~ 6 hrs)** |

- In the validation stage, you could see this error:
![image](https://github.com/user-attachments/assets/45b58939-a4dd-4072-b47f-cc8deb1ed0b0)

```
Tasks with failures/warnings for Functional Setup product family: [2015-03-13 14:02:45 EDT] Functional Setup: common-validate-idstore-policystore validatePolicyStore - BUILD_ERROR : Error 1: The stripe webcenter doesn't exist in policy store
```

- This is a known false alarm. So to ignore this validation errors, you can make this change and then the `Next` button will become enabled:
```
cd /oracle/fusion/provisioning/phaseguards/
rm validate-[hostname]-FAILED.grd
touch validate-[hostname]-ENDED.grd
touch validate-[hostname]-COMPLETED.grd
```

- Finally you can see the `Installation Complete` screen. Hurray ! You make it !

![image](https://github.com/user-attachments/assets/0b9500f4-2144-4357-bf1c-5e94ee2b046a)

- But, to ensure it's really working, we need to at least log on to the application and see whether it's running fine. The home page URL is
> https://[hostname]:10614/homePage/
- It will redirect to OAM single sign-on page.  The default administrator user is `FAADMIN`, password `Welcome1`.
- Goto Navigator -> Setup & Maintenance. In there, you can start your configuration now.

![image](https://github.com/user-attachments/assets/81b21dd8-1b98-48eb-bf51-37ff62546f5c)




