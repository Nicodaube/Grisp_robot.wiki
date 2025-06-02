## Requirements for the balancing robot

Now, we will install the GRISP toolchain. Due to an issue when trying to build the toolchain with the docker image, we will use a prebuilt image of the toolchain, available [here](https://github.com/grisp/grisp/wiki/Building-the-VM-from-source#use).

In the rebar.config, you can then modify the toolchain path like so : ![toolchain](https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/toolchain.png)

Now, modify all the rebar.config file to suit your path and your OTP version. 

## Deploying the software to an SD card
To deploy the corresponding software to an SD card, you must first navigate to the balancing_robot or sensor folder. Then use the following command.

```bash
rebar3 grisp build
rebar3 grisp deploy
```

Once you exported the softare once, it is possible to deploy only the current software without needing to wipe the complete SD card at each modification. Use the _deploy_software.sh_ script available in each folder to deploy only the current software. Note that it will use static versions of the dependencies. If there are changes with those, use the commands above.

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/balancing_robot/wiki/Basic-Requirements) | [:house:](https://github.com/Nicodaube/Grisp_robot/wiki/Home/_edit) | [:arrow_forward: Next Page](https://github.com/Nicodaube/balancing_robot/wiki/LilyGo-SetUp-and-code-Upload)
| --- | --- | ---