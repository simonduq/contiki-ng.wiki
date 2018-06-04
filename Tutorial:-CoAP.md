This tutorial will show you how to set up a Contiki-NG node that runs a CoAP server (see [doc:coap]).

We will need a CoAP client on the Unix side.
This tutorial uses `coap-cli`.
It is readily available in the Docker image (see [doc:docker]).
For a native install, see [doc:install-linux] or [doc:install-osx].

Let us use the example under `examples/coap/coap-examples-server`.
We will try it on a native server here, but the same thing can be done on a device, as described in [tutorial:ping].
```bash
$ make && sudo ./coap-example-server.native
```

You should get:
```
[INFO: Main      ] Starting Contiki-NG-develop/v4.1-34-g5b2b005
[INFO: Main      ]  Net: tun6
[INFO: Main      ]  MAC: nullmac
opened tun device ``/dev/tun0''
tun0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          inet addr:172.17.0.2  P-t-P:172.17.0.2  Mask:255.255.255.255
          inet6 addr: fd00::1/64 Scope:Global
          inet6 addr: fe80::c3ef:6137:4380:b205/64 Scope:Link
          UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:500 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

[INFO: Main      ] Link-layer address 0102.0304.0506.0708
[INFO: Main      ] Tentative link-local IPv6 address fe80::302:304:506:708
[INFO: Native    ] Added global IPv6 address fd00::302:304:506:708
[INFO: App       ] Starting Erbium Example Server
```

From another terminal, let's query the resource `.well-known/core`:
```
$ coap get coap://[fd00::302:304:506:708]/.well-known/core
(2.05)  </.well-known/core>;ct=40,</test/hello>;title="Hello world: ?len=0..";rt="Text",</debug/mirror>;title="Returns your decoded message";rt="Debug",</test/chunks>;title="Blockwise demo";rt="Data",</test/separate>;title="Separate demo",</test/push>;title="Periodic demo";obs,</test/sub>;title="Sub-resource demo",</test/b1sepb2>;title="Block1 + Separate + Block2 demo"
```

The client outputs the resource content to `stdin` and the CoAP status code (here `(2.05)`) to `stderr`.
You can then try and query other resources listed in `.well-known/core`.

## Build your own CoAP application

To build your own CoAP application, add the following to your `Makefile`:
```
# Include the CoAP implementation
MODULES += os/net/app-layer/coap
```

Then, provide an implementation for your CoAP resources, as exemplified in `examples/coap/coap-example-server/resources`.
From your main process, activate your resources with `coap_activate_resource`.

## CoAP client

We have no tutorial for a Contiki-NG CoAP client yet, but we do provide an example firmware under `examples/coap/coap-example-client`.

[tutorial:ping]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-IPv6-ping
[doc:coap]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-CoAP
[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker
[doc:install-linux]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-Linux
[doc:install-osx]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-OS-X
