# Network Element installation state diagram

The network element is removed from its package and racked. The MAC address of the management interface is scanned from a QR code displayed in the chassis of the network element. Via this action, this MAC address is associated with the identifier for this network element in the system that provisions and operates it.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/google/gnxi/blob/master/images/Network%20Element%20installation%20state%20diagram.png?raw=true" height="300px">

# Network Element provisioning state diagram

The network element is at factory default when removed from its package. Once the gNxI bootstrapping process takes place, the network element is in the provisioned state.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/google/gnxi/blob/master/images/Network%20Element%20provisioning%20state%20diagram.png?raw=true" height="400px">

**The network element at factory default state:**

* Management interface with DHCP client
* Running any OS that supports the gNxI bootstrapping process

**The network element in provisioned state:**

* Desired OS running
* Desired certificates installed
* gNOI & gNMI services enabled
* Desired configuration in place

# Network Element gNxI bootstrapping flowchart
The gNxI bootstrapping process is a sequence of 3 other processes.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/google/gnxi/master/images/Network%20Element%20gNxI%20bootstrapping%20flowchart.png" height="500px">

# gNOI/gNMI simplified bootstrapping flowchart

This process enables the gNOI and gNMI services with valid certificates. The management interface uses the MAC address that is stamped in the chassis. This MAC address is scanned during the racking process. The provisioning system IDs the network element via this MAC address.

The network element has its certificates installed using the [Simplified Bootstrapping process for gNOI and gNMI](https://github.com/openconfig/gnoi/blob/master/docs/simplified_bootstrapping.md). A certificate is installed by using the gNOI cert service Install RPC. Only case 1 is required: Target generates the CSR.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/google/gnxi/blob/master/images/gNOIgNMI%20simplified%20bootstrapping%20flowchart.png?raw=true" height="500px">

# OS installation

The OS installation process uses the [gNOI os service](https://github.com/openconfig/gnoi/blob/master/os/os.proto). It progresses through the installation, activation and verification stages as described in the proto service documentation.

# Configuration

The Configuration process uses the gNMI service to configure the network element. The network element must support the read write paths defined in [this list of OpenConfig YANG models](https://github.com/google/gnxi/wiki/OFSW-required-OpenConfig-YANG-models).

# Certificate installation/rotation/revocation

The network element uses the [Simplified security model for the gNOI Certificate service](https://github.com/openconfig/gnoi/blob/master/docs/simplified_security_model.md).

A certificate is installed by using the gNOI cert service Install RPC. Only case 1 is required: Target generates the CSR. The certificate ID is used to assign the certificate to a particular service using gNMI paths ([example](https://github.com/openconfig/public/blob/aab7a5ccb91791a40a75fd113fbd798e9060f013/release/models/openflow/openconfig-openflow.yang#L155)).

A certificate is rotated by using the gNOI cert service Rotate RPC. Only case 1 is required: Target generates the CSR.

A certificate is revoked (deleted) by using the gNOI cert service RevokeCertificates RPC. All services using the revoked certificate must fail further authentications for that certificate.

# Factory Reset

The factory reset is performed using the [gNOI Factory Reset service](https://github.com/openconfig/gnoi/blob/master/factory_reset/reset.proto). The optional zero_fill and factory_os features are not required.

