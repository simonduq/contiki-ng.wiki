To make an application with LWM2M and IPSO Objects functionality you can start from the example: `examples/lwm2m-ipso-objects/example-ipso-objects.c`.
Build this example for instance on the TI Sensortag, as follows:
```bash
$ make TARGET=srf06-cc26xx BOARD=sensortag/cc2650 example-ipso-objects
```

Then, program your device with the firmware (see documentation of the platform you are using).
After that your node will register with the default LWM2M server address: `fd00::1`.
To set a different address, define `LWM2M_SERVER_ADDRESS` in the `project-conf.h` file:
```c
#define LWM2M_SERVER_ADDRESS "coap://[fd00::1]"
```

If you want to enable bootstrapping you can set the following flag:
```c
#define REGISTER_WITH_LWM2M_BOOTSTRAP_SERVER 1
```

The node will then bootstrap via hardcoded server, and from there, obtain the server to actually register with.

In order to get anything registered you will need to setup a 6LoWPAN network with a border-router on an prefix and interface address such as `fd00::1/64` (see [tutorial:rpl-br]).
Then also make sure that your LWM2M server is started and is listening on this interface (the tun interface corresponding to the 6LoWPAN network).
Another option is to set up a globally routable IPv6 network so that you can register with any IPv6 enabled LWM2M server.

Assuming that you have set up a border router with the `fd00::1/64` address you should do the following:

```bash
$ wget https://hudson.eclipse.org/leshan/job/leshan/lastSuccessfulBuild/artifact/leshan-server-demo.jar
$ java -jar ./leshan-server-demo.jar
```

This will setup the Leshan LWM2M server which makes it possible for your device to register (will work with the default registration address `fd00::1`).
On OS-X you will need to add `-lh fd00::1` to make it bind to the correct interface.

To access the demo server go to http://localhost:8080 and you should see the registration page of the Leshan server.

## Registering with global LWM2M server via NAT64
If you like to register with the demo server at Eclipse you can change the registration address in the code to the NAT64 format. Note: this requires your 6LoWPAN border router to have a NAT64 running on the same network (so that the IPv6 address is converted into an IPv4 address). You can use the Jool NAT64 for that (see [doc:ip64]).

```c
#define LWM2M_SERVER_ADDRESS "coap://[64:ff9b::527:53ce]"
```

When you run a successful registration here you should see your device at the URL:
http://leshan.eclipse.org

# LWM2M with DTLS - Pre-shared keys
DTLS is used to secure the communication with the registration server in LWM2M. Contiki-NG's LWM2M implementation supports using DTLS.

First some small changes in the configuration is needed, add the following to the project-conf.h:

```c
#define LWM2M_SERVER_ADDRESS "coaps://[fd00::1]"

#define COAP_DTLS_PSK_DEFAULT_IDENTITY "Client_identity"
#define COAP_DTLS_PSK_DEFAULT_KEY      "secretPSK"
```

This will change the registration to secure mode as it is CoAPs in the URI and identity and pre-shared key for DTLS is defined.

Then do a distclean:
```bash
$ make distclean
```

Followed by:

```bash
$ make TARGET=zoul BOARD=firefly-reva MAKE_WITH_DTLS=1 MAKE_COAP_DTLS_KEYSTORE=MAKE_COAP_DTLS_KEYSTORE_SIMPLE example-ipso-objects.upload
```

If you did not already setup a Leshan server and a 6LoWPAN border-router, do that (description above) and
configure the same security Identity and keys in the Leshan server. Remember to take note of the registration endpoint so that you can get the correct name on that in the security configuration in Leshan. If you are using a Zolertia firefly it might look like the following:

<img src="images/leshan-security.png" alt="Security configuration.">

Note: if you do not know the endpoint name you can run in non-secure mode first to see the name of the endpoint.

## References
Here are some references to used standards and LWM2M servers.

* [OMA LWM2M](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0)
* [IPSO Smart Object Guidelines](http://www.ipso-alliance.org/smart-object-guidelines)
* [Wakaama LWM2M Server](https://github.com/eclipse/wakaama)
* [Leshan LWM2M Server](https://github.com/eclipse/leshan)

[tutorial:rpl-br]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RPL-border-router
[doc:ip64]: https://github.com/contiki-ng/contiki-ng/wiki/NAT64-for-Contiki%E2%80%90NG