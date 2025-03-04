## Requirements for the balancing robot

Now, we will install the GRISP toolchain. Due to an issue when trying to build the toolchain with the docker image, we will use a prebuilt image of the toolchain, available [here](https://github.com/grisp/grisp/wiki/Building-the-VM-from-source#use).

In the rebar.config, you can then modify the toolchain path like so : ![toolchain](https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/toolchain.png)

Now, modify all the rebar.config file to suit your path and your OTP version. 

## Deploying the software to an SD card
go to the balancing_robot directory and run the following command :

```bash
rebar3 grisp build
rebar3 grisp deploy
```